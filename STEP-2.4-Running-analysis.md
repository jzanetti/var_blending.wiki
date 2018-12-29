After we obtained the model error coefficient (BLUE), we can run analysis using the current LAM and global model forecasts:

## STEP 2.4.1 obtain the current FFT of LAM and global forecasts level by level:
```
for lvl in range(0, int(args.total_model_levels)):
    cur_lvl_lam_data = lam_data[lvl, :, :]
    cur_lvl_glb_data = glb_data[lvl, :, :]
    (cur_lam_fft_coef, power_spectrum_lam, _, _) = fft_process.run_fft(cur_lvl_lam_data)
    (cur_glb_fft_coef, power_spectrum_glb, _, _) = fft_process.run_fft(cur_lvl_glb_data)
```
The following figures show `cur_lvl_lam_data` and `cur_lvl_glb_data` at the level 0:
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_ana_lam.png" alt="alt text" class="center" width="350" height="300">
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_ana_glb.png" alt="alt text" class="center" width="350" height="300">
 
## STEP 2.4.2 running analysis:
If all the criteria of blending (e.g., the power difference is big enough, and the background is not that wet) are met, we run the analysis as:
```
    cur_analysis_fft_coef = cur_model_weight*(
        cur_glb_fft_coef_vector - cur_lam_fft_coef_vector) + \
        cur_lam_fft_coef_vector

    # convert fft coef back to grid data
    cur_analysis = var_bld_process.freq2grid(
        cur_analysis_fft_coef, cur_lvl_lam_data.shape)
```
Where `cur_model_weight` has the shape of `(219537, 219537)`, and `cur_glb_fft_coef_vector/cur_lam_fft_coef_vector` has the shape of `(219537, 1)`, Note that the grid data shape is `(519, 423)`. 

Then we can have the `cur_analysis` as:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/var_ana_ana.png" alt="alt text" class="center" width="450" height="350">

## STEP 2.4.3 Difference between WRF, GFS and the blended analysis
Finally we can see the difference between WRF, GFS and the blended analysis:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/all_results_L0.png" alt="alt text" class="center" width="850" height="600">

