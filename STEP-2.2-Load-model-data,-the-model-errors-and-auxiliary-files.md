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
