# STEP 1: Preparing model errors used in the 3DVar cost function
**VAR_BLENDING** is able to prepare the errors for both global and limited area models, and these errors are to be used in the cost function to determine the analyzed fields
## STEP 1.1: Download (or prepare) the model inputs
First we need to download (or copy over) the model inputs under certain formats in the working directory
### 1.1.1 if download model inputs from AWS S3
#### download global model forecasts
global model forecasts are downloaded from `global_fcst_on_s3` in AWS S3, the filename must be in the format of `global_a[YYYMMDDHH]_v[YYYYMMDDHH].nc`, where `YYYYMMDDHH` represent either the analysis time or valid time. Making sure that the file structure in AWS S3 is similar as below:

<img src="https://github.com/jzanetti/var_blending/blob/master/doc/blending_global.png" alt="alt text" class="center" width="350" height="200">

For example, in the above screenshot, the filename `global_a2018100112_v2018100200.nc` means a 12h global forecasts initialized at 1200 UTC 01 Oct 2018 (valid at 0000 UTC 02 Oct 2018)

The following codes are used to determine the location of global forecasts in S3

    cur_hist_glb_fcst_path_on_s3 = os.path.join(
        global_fcst_on_s3, 'global_a{}_v{}.nc'.format(cur_ana_datetime.strftime('%Y%m%d%H'), 
                                   cur_val_datetime.strftime('%Y%m%d%H')))

The local destination of the global forecasts is `cur_hist_dir`, and the filename must follow the format of `glb_l[forecast_length]_d0[domain_id].nc`, where both `forecast_length` and `domain_id` are represented by numbers (e.g., glb_l12_d02.nc). The following codes are used to determine the location of global forecasts in a local directory:

    cur_hist_glb_fcst_path_on_local = os.path.join(
        cur_hist_dir, 'glb_l{}_d0{}.nc'.format(fcst_length, domain_id))

#### download global model analysis
Downloading global model analysis is similar to the process of downloading global forecasts. The difference between global forecasts and analysis is that, in a global analysis, `global_a[YYYMMDDHH]_v[YYYYMMDDHH].nc` has the same analysis and valid times. Moreover, the local filename for the global analysis has a fixed `forecast_length` as 0. For example, `glb_l0_d0[domain_id].nc`

#### download LAM forecasts
LAM forecasts sit directly in the operational archive directory, and the filename follows regulation of the direct WRF output, e.g., `wrf_hourly_[model_name]_d0[domain_id]_{YYYY-MM-DD_HH:MM:SS}` where the date string at the end indicates the model valid time. The local filename is similar to the ones of global models, which is `lam_l[forecast_length]_d0[domain_id].nc` (e.g., lam_l12_d02.nc).
The codes determine the source (on S3) and destination (local) are defined as:

    cur_hist_lam_fcst_path_on_s3 = os.path.join(
        lam_fcst_on_s3, lam_model_name,
        cur_ana_datetime.strftime('%y'),
        cur_ana_datetime.strftime('%m'), cur_ana_datetime.strftime('%d'),
        cur_ana_datetime.strftime('%H'),
        'wrf_hourly_{}_d0{}_{}'.format(
             lam_model_name,
             domain_id, 
             cur_val_datetime.strftime('%Y-%m-%d_%H:00:00')))
    cur_hist_lam_fcst_path_on_local = os.path.join(
        cur_hist_dir, 'lam_l{}_d0{}.nc'.format(fcst_length, domain_id))
  
#### data structure under the local working directory
<img src="https://github.com/jzanetti/var_blending/blob/master/doc/data_structure.png" alt="alt text" class="center" width="650" height="250">

### 1.1.2 if copy model inputs from somewhere else
the local file structure must be shown as above, which has the valid time ('YYYYMMDDHH') as the upper directory name, and under this directory there are model data which are named as:
* global model: `glb_l[lead_hour]_d0[domain_id].nc`
* LAM model: `lam_l[lead_hour]_d0[domain_id].nc`

### 1.1.3 check if all the required data are presented
In order to estimate the model error, a full set of data (under the directory with the valid time as directory name) must include: global forecast data, global analysis data and LAM forecast data.
The following codes are used to check the availability of full dataset:
```
def check_hist_data(args):
    all_data_available = {}
    start_val_datetime = args.start_datetime
    end_val_datetime = args.end_datetime
    cur_val_datetime = start_val_datetime
    
    while cur_val_datetime <= end_val_datetime:
        all_data_available[cur_val_datetime.strftime('%Y%m%d%H')] = \
            var_bld_err_processing.init_all_data_available(
                int(args.forecast_length))

        # check forecasts
        for modeltype in MODELTYPES:
            model_path = os.path.join(
                    args.work_dir,  'hist_data', 
                    cur_val_datetime.strftime('%Y%m%d%H'), 
                    '{}_l{}_d0{}.nc'.format(
                        modeltype, 
                        int(args.forecast_length), 
                        args.domain_id))

            if not os.path.exists(model_path):
                all_data_available[cur_val_datetime.strftime('%Y%m%d%H')][
                    modeltype][int(args.forecast_length)] = False
        
        # check analysis
        model_path = os.path.join(
            args.work_dir, 'hist_data', 
            cur_val_datetime.strftime('%Y%m%d%H'), 
            'ana_l0_d0{}.nc'.format(args.domain_id))
        if not os.path.exists(model_path):
            all_data_available[
                cur_val_datetime.strftime('%Y%m%d%H')]['ana'][0] = False

        cur_val_datetime = cur_val_datetime + timedelta(
            seconds=3600*int(args.analysis_interval))
        
    return all_data_available
```
The output `all_data_available` is a dict with nested key names as:
* `valid_time => data_type => lead_hour`

Where `valid time` has the format of `YYYYMMDDHH`, `data_type` can be either `ana` or `fcst`, and `lead_hour` is the lead hour for the data (e.g., if data_type is `ana`, `lead_hour` must be `0`). A `True` value will be returned if the full dataset is available
