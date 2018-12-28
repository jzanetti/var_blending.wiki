The blending process would only happen if:
* LAM forecasts (over lands) are not very wet
* Large scale power ratio in LAM is not that big

## STEP 2.1.1 obtain LAM maximum reflectivity:
    ncfile = Dataset(datapath)
    mdbz = getvar(ncfile, 'mdbz').values
    topo = getvar(ncfile, "HGT").values
    ncfile.close()

The following figures show `mdbz` and `topo`:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/mdbz.png" alt="alt text" class="center" width="350" height="350">

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/topo.png" alt="alt text" class="center" width="350" height="350">

## STEP 2.1.2 obtain Welch model power over latitudes
    # the ratio of the large scale information in dbz
    data_shape = mdbz.shape
    model_power_along_lat = []
    for i in range(0, data_shape[0]):
        cur_dbz = mdbz[i, :]
        model_power_along_lat.append(signal.welch(
            cur_dbz, nperseg=data_shape[1])[1])
    
    model_power_along_lat = numpy.asarray(model_power_along_lat)
    model_power_along_lat = numpy.mean(model_power_along_lat, 0)

The following figure show the mean Welch power over latitudes

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/model_power_along_lat.png" alt="alt text" class="center" width="400" height="350">

## STEP 2.1.3 Obtain the large scale power ratio over the total power:
    total_power = numpy.sum(model_power_along_lat)
    large_scale_power = numpy.sum(model_power_along_lat[0:max_wavenumber])
    large_scale_power_ratio = large_scale_power/total_power
In the above codes, `max_wavenumber` is usually determined by the distances between two ratiosondes. For example, in the above case, we have `total_power=134480.78`, `large_scale_power=42747.742` therefore `large_scale_power_ratio=0.3178725`


## STEP 2.1.4 Obtain the wet ratio over lands
    # the ratio of rainfall areas over lands
    mdbz[topo < lowest_land_height] = numpy.NaN
    wet_points = numpy.nansum(mdbz > lowest_dbz_consider_dry)
    dry_points = numpy.nansum(mdbz < lowest_dbz_consider_dry)
    wet_ratio = wet_points/float(dry_points + wet_points)
The maximum dBZ over lands are shown as:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/mdbz_lands.png" alt="alt text" class="center" width="400" height="350">

In the above example, we have `wet_points=4257`, `dry_points=12262`, therefore `wet_ratio=0.2577`.


## STEP 2.1.5 Blending criteria
The blending will only be carried out if:

* LAM forecasts large scale forcing is not that strong:
    * `large_scale_power_ratio` < `WET_CRITERIAS['max_allowed_large_scale_power']`, and
* LAM forecasts are not that wet:
    * `wet_ratio < WET_CRITERIAS` < `WET_CRITERIAS['max_allowed_wet_ratio']`

```
    if (not max_allowed_large_scale_power_from_hist) or (not max_allowed_wet_ratio_from_hist):
        # used in the step of checking the data for creating errors
        if large_scale_power_ratio < WET_CRITERIAS['max_allowed_large_scale_power'] \
                and wet_ratio < WET_CRITERIAS['max_allowed_wet_ratio']:
            return True, large_scale_power_ratio, wet_ratio        
        else:
            return False, large_scale_power_ratio, wet_ratio
```
Note that it is suggested to use the consistent `WET_CRITERIAS` in both blending process and model error estimation.
