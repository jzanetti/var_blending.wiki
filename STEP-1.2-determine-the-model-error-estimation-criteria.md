# Determine the model error estimation criteria
In the blending scheme, the quality of the blended analysis is usually dependent on several criteria (these criteria are obtained from some sensitivity studies in New Zealand):

In the codes, there are two things to be considered to meet this criteria:

* the ratio of the large scale information in dBZ
* the ratio of rainfall areas over lands

## 1.2.1 It would be good if the background does not have significant large scale forcing:

**(a). Obtain the column maximum dBZ:**

    mdbz = getvar(ncfile, 'mdbz').values

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/mdbz.png" alt="alt text" class="center" width="450" height="350">

**(b).Obtain the power along latitude using Welch's method:**

    for i in range(0, data_shape[0]):
        cur_dbz = mdbz[i, :]
        model_power_along_lat.append(signal.welch(
            cur_dbz, nperseg=data_shape[1])[1])

    model_power_along_lat = numpy.asarray(model_power_along_lat)
    model_power_along_lat = numpy.mean(model_power_along_lat, 0)

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/power.png" alt="alt text" class="center" width="450" height="350">

**(c). Obtain the ratio of large scale power over the total power:**

The threshold of determining the large scale power would be the maximum allowed wavenumber (e.g., the maximum distance between different radiosonds)

    total_power = numpy.sum(model_power_along_lat)
    large_scale_power = numpy.sum(model_power_along_lat[0:max_wavenumber])
    large_scale_power_ratio = large_scale_power/total_power

## 1.2.2 It would be good if the background is mostly dry:

**(a). Obtain the rainfall area over lands:**

`mdbz[topo < lowest_land_height] = numpy.NaN`

For example, maximum reflectivity over New Zealand is shown as below:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/rainfall_lands.png" alt="alt text" class="center" width="450" height="350">

Then we can have the ratios between total wet grid points (raining) and dry grid points:

    wet_points = numpy.nansum(mdbz > lowest_dbz_consider_dry)
    dry_points = numpy.nansum(mdbz < lowest_dbz_consider_dry)
    wet_ratio = wet_points/float(dry_points + wet_points)

## 1.2.3 Determine if the blending can be continued 
If the system:
* does not have very strong large-scale forcing:
    * threshold is `WET_CRITERIAS['max_allowed_large_scale_power']`
* the system is mostly dry:
    * threshold is `WET_CRITERIAS['max_allowed_wet_ratio']`

we consider that the blending process can be continued:

    if large_scale_power_ratio < WET_CRITERIAS['max_allowed_large_scale_power'] and wet_ratio < WET_CRITERIAS['max_allowed_wet_ratio']:
        return True, large_scale_power_ratio, wet_ratio        
    else:
        return False, large_scale_power_ratio, wet_ratio




