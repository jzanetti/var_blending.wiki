If the system passes the wet criteria checks (e.g., how strong of the large scale information), we start extracting the model data for 
* (1) global model analysis, 
* (2) global model forecasts and 
* (3) LAM forecasts

# 1.3.1 Read global model forecasts and LAM forecasts

For example, in the following codes, `MODELTYPES` is `['lam', 'glb']`. Moreover, if the model variable is wind (e.g., either `U` and `V`), wind speed is stored.
 
    for modeltype in MODELTYPES:
        gridata[cur_val_datetime.strftime('%Y%m%d%H')][modeltype] = {}
        gridata[cur_val_datetime.strftime('%Y%m%d%H')][modeltype][fcst_length] = {}
        model_path = os.path.join(
            work_dir,  'hist_data',
            cur_val_datetime.strftime('%Y%m%d%H'),
            '{}_l{}_d0{}.nc'.format(modeltype, fcst_length, domain_id))
        
        (gridata[cur_val_datetime.strftime('%Y%m%d%H')][modeltype][fcst_length], 
        topo, model_height) = obtain_griddata(model_path, model_variable)
        
        if model_variable in ['U', 'V']:
            gridata_wind_spd[modeltype] = {}
            gridata_wind_spd[modeltype][fcst_length], _, _ = obtain_griddata(model_path, 'UV')

gridata has the structure of:
* `valid_time(YYYYMMDDHH) => lam/glb => forecast_length`

if winds data are required, we also have the wind speed data stored in `gridata_wind_spd`

# 1.3.2 Read global model analysis data

    model_path = os.path.join(work_dir,  'hist_data', cur_val_datetime.strftime('%Y%m%d%H'), 'ana_l0_d0{}.nc'.format(domain_id))
    gridata[cur_val_datetime.strftime('%Y%m%d%H')]['ana'][0], topo, model_height = obtain_griddata(model_path, model_variable)
    if model_variable in ['U', 'V']:
        gridata_wind_spd['ana'] = {}
        gridata_wind_spd['ana'][0], _, _ = obtain_griddata(model_path, 'UV')

The analysis data are also stored in gridata, which has the structure as:

* `valid_time(YYYYMMDDHH) => ana => 0`

Same as the extracted model forecast data, if winds data are required, we also have the wind speed analysis data stored in `gridata_wind_spd[YYYYMMDDHH]['ana'][0]`