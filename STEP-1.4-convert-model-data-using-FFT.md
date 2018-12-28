After extracted global model (forecasts and LAM) and LAM model (forecasts), we convert the data from grid space to spectral space level by level:
```
for i in range(start_level, end_level):
    cur_griddata_lvl = cur_griddata[i, :, :]
    (cur_fft_coef_useful_lvl, cur_power_spectrum_useful_lvl, 
     cur_freq_rows_useful_lvl, cur_freq_cols_useful_lvl) = run_fft(cur_griddata_lvl)
```
# 1.4.1 convert 2D grid data using 2D FFT:
The 2D model grid data (at a certain level) is to be converted to a spectral space. For example, the following figure shows the temperature data at Level 0:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/griddata.png" alt="alt text" class="center" width="450" height="350">

`numpy.fft` class is used to convert grid data to spectral data as below:

```
    fft_coeff_all = numpy.fft.fft2(griddata)
    fft_coeff_all = fftpack.fftshift(fft_coeff_all)
```

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/fft_2d.png" alt="alt text" class="center" width="450" height="350">

# 1.4.2 create the power from the grid data:
We also create the FFT power using the method mentioned in:
https://www.researchgate.net/post/How_to_find_Power_Spectral_Density_PSD_of_any_image:

```
power_spectrum_useful = abs(numpy.fft.fftshift(numpy.fft.fft2(griddata)))**2
```

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/fft_power_2d.png" alt="alt text" class="center" width="450" height="350">

# 1.4.3 return standard powers and FFT coeffs 
The function would return the FFT coefficients and powers for global (fcst and analysis) and LAM (fcst):
```
    return (cur_fft_coef_useful, cur_power_spectrum_useful, 
            cur_freq_rows_useful, cur_freq_cols_useful)
```
* cur_fft_coef_useful: FFT coefficients with the structure of:

    `model_type('lam/glb/lam') => forecast_lead_hour => model_levels` 
     (e.g., cur_fft_coef_useful['lam'][12][35])

* cur_power_spectrum_useful: FFT powers with the structure of:

    `model_type('lam/glb/lam') => forecast_lead_hour => model_levels` 
     (e.g., cur_power_spectrum_useful['lam'][12][35])

* cur_freq_rows_useful, cur_freq_cols_useful: FFT frequencies

# 1.4.4 create the Welch power vertical profile from the grid data:
Besides calculating the power using the standard method (in `1.4.2`), we also calculate the power vertical power with the Welch's method :
```
power_spectrum_welch = fft_process.obtain_power_spectrum_using_welch(
    gridata[cur_val_datetime.strftime('%Y%m%d%H')], 
    fcst_length, MODELTYPES,
    total_model_levels, max_wavenumber)
```
`power_spectrum_welch` has the structure of: `model_type('lam/glb/lam') => forecast_lead_hour`, 

which is a list
(e.g., power_spectrum_welch['lam'][12] = [1.1, 3.0, 7.5, 5.2, ..., 1.3])

The following figure shows the Welch power vertical profile (`power_spectrum_welch`):

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/welch_power_profile.png" alt="alt text" class="center" width="550" height="450">