## STEP 2.2.1 Load model forecasts
First we load the forecasts from a global, and LAM model:
```
    lam_data, _, _ = var_bld_err_processing.obtain_griddata(args.lam_fcst, cur_model_var)
    glb_data, _, _ = var_bld_err_processing.obtain_griddata(args.glb_fcst, cur_model_var)
```
The following figures show the forecasts from WRF and GFS at the level of 0:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_bld_lam.png" alt="alt text" class="center" width="350" height="350">
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_bld_glb.png" alt="alt text" class="center" width="350" height="350">

## STEP 2.2.2 Compare the current and historical power differences between LAM and global models
Here we compare the current difference between LAM and global models to the one obtained from the process of estimating the model errors.

If the current difference is smaller than the historical one (the smallest one, at each level, in all used historical cases), the blending would not be continued.

### STEP 2.2.2.1 Load historical power difference between LAM and global models
```
hist_power_diff = var_bld_process.obtain_hist_power_diff(args.work_dir, cur_model_var)
```
For example, in the above example, we can have `hist_power_diff` as:

`[3.891983   7.9804535  3.0878906 ..... 0.03034592 0.67630005 0.23221588 6.340851 ]`

with the length of total model levels. 

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_bld_hist_power_diff.png" alt="alt text" class="center" width="400" height="400">

### STEP 2.2.2.2 Load current power difference between LAM and global models
We also load the powers of the current LAM and global models, and obtain the difference `cur_power_diff`:

```
def obtain_cur_power_diff(lam_data, glb_data, max_wavenumber, total_model_levels):
    cur_gdata_dict = {}
    cur_gdata_dict['lam'] = {}
    cur_gdata_dict['glb'] = {}
    cur_gdata_dict['lam'][12] = lam_data
    cur_gdata_dict['glb'][12] = glb_data
    power_spectrum_welch_lam = fft_process.obtain_power_spectrum_using_welch(
        cur_gdata_dict, 12, MODELTYPES,
        total_model_levels, max_wavenumber)
    cur_power_diff = abs(power_spectrum_welch_lam['lam'][12] - 
                         power_spectrum_welch_lam['glb'][12])
    return cur_power_diff
```
As the above section, we can have `cur_power_diff` as:

```
[2.4575073e+01 2.2306580e+01 1.3234039e+01 ...... 5.0335388e+00 1.3680725e+00]
```
with the length of total model levels

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_bld_cur_power_diff.png" alt="alt text" class="center" width="400" height="400">

### STEP 2.2.2.3 Compare the historical and current power differences
If the current power difference is larger than the historical smallest one, the blending will be continued at such particular level 

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_bld_power_diff.png" alt="alt text" class="center" width="400" height="400">

## STEP 2.2.2 Load model errors
Then we load the model errors estimated from historical cases
```
    if not args.use_fix_wavenumber:
        cur_err_path = os.path.join(
            args.work_dir, 'model_errs_{}.tar.gz'.format(cur_model_var))
        cur_err = var_bld_process.load_error(cur_err_path)
    else:
        cur_err = None
```
The structure of `cur_err` is 
```
cur_err[VALID_TIME] => cur_err[VALID_TIME]['lam'/'glb'] => cur_err[VALID_TIME]['lam'/'glb'][forecast_lead_hour]
```
The data shape is consistent with the shape of grid data, e.g., we would have:
```
cur_err['2018100512']['lam'][12].shape = (50, 519, 423)
```

## STEP 2.2.3 Load user defined error ratio profile and update model errors
When we use the prior estimated model errors, we also have a user defined error ratio vertical profile. For example, 

**1. we have the original errors of:**

(1) For a WRF model:
> LAM: at level 15, 
> * wavenumber1: 0.8
> * wavenumber15: 0.3

(2) For a GFS model:
> GFS: at level 15, 
> * wavenumber1: 0.2
> * wavenumber15: 0.75

**2. The user defined error ratio vertical profile:**
> at level 15:
> * LAM err profile: 0.7; 
> * GFS err profile: 0.1

**3. So the final model error is:**

(1) For WRF final error:
> **LAM: at level 15, **
> * wavenumber1: 0.8 * 0.7 = 0.56
> * wavenumber15: 0.3 * 0.7 = 0.21

(2) For GFS final error:
> **GFS: at level 15, **
> * wavenumber1: 0.2 * 0.1 = 0.02
> * wavenumber15: 0.75 * 0.1 = 0.075

The codes to do this are:
```
    def _update_model_error(
            cur_glb_error, cur_lam_error,
            glb_model_err_ratio, lam_model_err_ratio):
        cur_glb_error = cur_glb_error * glb_model_err_ratio
        cur_lam_error = cur_lam_error * lam_model_err_ratio
        
        return cur_glb_error, cur_lam_error
```
The output shape of the model errors (e.g., either `cur_glb_error` or `cur_lam_error`) is the shape of grid data (e.g., `cur_glb_error.shape = (519, 423)`)

## STEP 2.2.4 convert model errors from an array to a matrix
Then we need to convert the errors from above to a matrix:
```
    vector_out = []
    for i in range(0, matrix_in.shape[0]):
        for j in range(0, matrix_in.shape[1]):
            vector_out.append(matrix_in[i, j])
    
    return vector_out
```
For example, if the original shape of model error is `matrix_in.shape = (519, 423)` will become `vector_out.shape = (219537,)`

## STEP 2.2.5 create the final error matrix:
The final error matrix is calculated at this step:
```
    cur_lvl_glb_fcst_err = cur_inv_fft_err_glb*cur_inv_fft_err_glb
    cur_lvl_lam_fcst_err = cur_inv_fft_err_lam*cur_inv_fft_err_lam
        
    lvl_glb_fcst_err_list.append(cur_lvl_glb_fcst_err)
    lvl_lam_fcst_err_list.append(cur_lvl_lam_fcst_err)
```
We go through the final error matrix for each valid time, and store the data first in either `lvl_glb_fcst_err_list` or `lvl_lam_fcst_err_list`, and then we average the errors as:
```
    lvl_glb_fcst_err = numpy.nanmean(
                numpy.asarray(lvl_glb_fcst_err_list), 0)
    lvl_lam_fcst_err = numpy.nanmean(
                numpy.asarray(lvl_lam_fcst_err_list), 0)
```
For example, the shapes of `lvl_glb_fcst_err` and `lvl_lam_fcst_err` are `(219537, 1)`
