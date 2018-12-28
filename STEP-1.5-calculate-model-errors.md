# STEP 1.5 calculate model errors
Global model forecasts and LAM forecasts errors are calculated using the global model analysis as the "truth":
## STEP 1.5.1 Running inverse FFT for global/LAM forecasts and global analysis for all required wavenumbers:

The `maximum wave numbers` is determined by the distance between different radiosondes, and then the inverse FFT is carried out at each required frequencies:
```
    for istep, cur_thres in enumerate(range(1, max_wavenumber_threshold)):
        if cur_thres > max_wavenumber_threshold:
            break
        cur_lam =  _run_ifft(numpy.asarray(fft_coef_useful['lam'][fcst_length]), cur_thres)
        cur_glb =  _run_ifft(numpy.asarray(fft_coef_useful['glb'][fcst_length]), cur_thres)
        cur_ana =  _run_ifft(numpy.asarray(fft_coef_useful['ana'][0]), cur_thres)
```
The following figure shows `cur_lam`, `cur_glb` and `cur_ana` at level 0 with the wavenumber 0:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/wavenumner0.png" alt="alt text" class="center" width="850" height="350">

## STEP 1.5.2 Obtain the user defined error ratio
One can tune the calculated model errors, e.g., the user can reduce the calculated global model temperature forecast error by 25% by setting `BLD_VAR_ERR_RATIO['T']['glb'] = 0.75`.
```
# user can set a ratio to time the calculated the errors
# default: for both global and LAM are both 1.0
(bld_var_err_lam_ratio, bld_var_err_glb_ratio) = \
    _obtain_user_external_err_ratio(model_variable)
```

## STEP 1.5.3 Obtain the model mean values over levels
We also need to obtain the vertical profile of model mean values of global and LAM forecasts and global analysis:
```
    def _create_mean_profile(cur_lam, cur_glb, cur_ana):
        cur_lam_mean_profile = numpy.mean(numpy.mean(cur_lam.real, 1), 1)
        cur_glb_mean_profile = numpy.mean(numpy.mean(cur_glb.real, 1), 1)
        cur_ana_mean_profile = numpy.mean(numpy.mean(cur_ana.real, 1), 1)
        
        return (cur_lam_mean_profile, cur_glb_mean_profile, cur_ana_mean_profile)
```
The following figures show the mean model values over different levels (e.g., L0-L5, L15-L20 and L40-L45):

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/l0_l5.png" alt="alt text" class="center" width="250" height="250">

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/l15-20.png" alt="alt text" class="center" width="250" height="250">

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/l40-45.png" alt="alt text" class="center" width="250" height="250">

## STEP 1.5.4 Obtain the model errors
### STEP 1.5.4.1 calculate the errors of global forecasts and LAM forecasts
We assume that the truth is the global analysis:
```
    lam_err = numpy.sqrt((cur_lam.real - cur_ana.real)**2)
    glb_err = numpy.sqrt((cur_glb.real - cur_ana.real)**2)
```
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/model_err_0.png" alt="alt text" class="center" width="650" height="350">

From the 3D `lam_err` and `glb_err`, we would have the mean error over levels for global and LAM models:
```
lam_err_profile_mean = numpy.mean(numpy.mean(lam_err, 1), 1)
glb_err_profile_mean = numpy.mean(numpy.mean(glb_err, 1), 1)
```
The following figures show the mean model errors over levels:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/mean_err_levels.png" alt="alt text" class="center" width="350" height="375">

### STEP 1.5.4.2 update model errors if the analysis data is not in the middle of global and LAM forecasts
According to BLUE, in theory the truth is expected to sit in the middle of two forecasts (global and LAM), however the fact is that the global analysis can be either on the left or right side of the two forecasts, so:
> If the analysis data is not in the middle of global and LAM forecasts:
>  * global model error < LAM model error:
>    * global error == 0.0
>  * global model error > LAM model error:
>    * LAM error == 0.0

The above updates are calculated level by level over all levels. The codes are presented as:

```
for cur_lvl in range(0, total_model_levels):
    cur_lam_mean = cur_lam_mean_profile[cur_lvl]
    cur_glb_mean = cur_glb_mean_profile[cur_lvl]
    cur_ana_mean = cur_ana_mean_profile[cur_lvl]
    
    # step 2.1: if analysis is not in the middle of LAM and global model
    if not ((cur_lam_mean < cur_ana_mean < cur_glb_mean) or 
        (cur_glb_mean < cur_ana_mean < cur_ana_mean)):
        # step 2.2: if LAM has smaller error than the global model
        if (abs(cur_lam_mean - cur_ana_mean) < 
                abs(cur_glb_mean - cur_ana_mean)):
            lam_err_profile_mean[cur_lvl] = 0.0
            
        # step 2.2: if LAM has bigger error than the global model
        if (abs(cur_lam_mean - cur_ana_mean) > 
                abs(cur_glb_mean - cur_ana_mean)):
            glb_err_profile_mean[cur_lvl] = 0.0
```
### STEP 1.5.4.3 convert mean model error profile to a shifted power equivalent matrix:
We need to convert model error profile (e.g., a list or 2D array) to a 3D array. For the error matrix, the x and y axes are the FFT frequencies/wavenumbers (the central wavenumber sits in the middle of the matrix)
```
    def _create_err_array(err_dist1, cur_coef_thres, pre_coef_thres, cur_rms):
        data_shape = err_dist1[0,:,:].shape
        # err_dist1 = numpy.zeros(err_dist.shape)
        err_dist2 = deepcopy(err_dist1)
        for i in range(0, err_dist1.shape[0]):
            err_dist1[i, data_shape[0]/2-cur_coef_thres: data_shape[0]/2-pre_coef_thres, :] = cur_rms[i]
            err_dist1[i, data_shape[0]/2+pre_coef_thres: data_shape[0]/2+cur_coef_thres, :] = cur_rms[i]
            err_dist1[i, :, data_shape[1]/2-cur_coef_thres: data_shape[1]/2-pre_coef_thres] = cur_rms[i]
            err_dist1[i, :, data_shape[1]/2+pre_coef_thres: data_shape[1]/2+cur_coef_thres] = cur_rms[i]
        x = err_dist2 > 0.0
        err_dist1[x] = err_dist2[x]
        
        return err_dist1
```
The following figures give the error matrix for the global and LAM forecasts:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/model_err_matrix.png" alt="alt text" class="center" width="700" height="375">

### STEP 1.5.4.4 smooth the model error matrix:
We usually need to smooth the model error matrix for both global and LAM forecasts:
```
    lam_err, glb_err = _smooth_model_error_over_frequencies(
        lam_err, glb_err, total_model_levels,
        smooth_number=3)
```
The following figures give the smoothed error matrix for the global and LAM forecasts:
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/model_err_matrix2.png" alt="alt text" class="center" width="700" height="375">

### STEP 1.5.4.5 store the model error matrix:
After the above steps, we store the model error matrix in `inv_fft_err`:
```
    inv_fft_err['lam'][fcst_length] = lam_err
    inv_fft_err['glb'][fcst_length] = glb_err
```
The shapes of `lam_err` and `glb_err` are the same as the shape of gridded data, where x and y axes indicate the FFT wavenumber/frequencies from 2D FFT transform (e.g., if the grid data has the shape of `(50, 519, 423)`, the `lam_err` and `glb_err` have the shape of `(50, 519, 423)` as well)
