# STEP 1: Preparing model errors used in the 3DVar cost function
**VAR_BLENDING** is able to prepare the errors for both global and limited area models, and these errors are to be used in the cost function to determine the analyzed fields
## STEP 1.1: Download (or prepare) the model inputs
First we need to download (or copy over) the model inputs under certain formats in the working directory
### if download model inputs from AWS S3
#### download global model forecasts
global model forecasts are downloaded from `global_fcst_on_s3` in AWS S3, the filename must be in the format of `global_a[YYYMMDDHH]_v[YYYYMMDDHH].nc`, where `YYYYMMDDHH` represent either the analysis time or valid time. For example, the following codes are used to determine the location of global forecasts in S3

    cur_hist_glb_fcst_path_on_s3 = os.path.join(
        global_fcst_on_s3, 'global_a{}_v{}.nc'.format(cur_ana_datetime.strftime('%Y%m%d%H'), 
                                   cur_val_datetime.strftime('%Y%m%d%H')))

The local destination of the global forecasts is `cur_hist_dir`, and the filename must follow the format of `glb_l[forecast_length]_d0[domain_id].nc`, where both `forecast_length` and `domain_id` are represented by numbers (e.g., glb_l12_d02.nc). The following codes are used to determine the location of global forecasts in a local directory:

    cur_hist_glb_fcst_path_on_local = os.path.join(
        cur_hist_dir, 'glb_l{}_d0{}.nc'.format(fcst_length, domain_id))

#### download global model analysis
Downloading global model analysis is similar to the process of downloading global forecasts. The difference between global forecasts and analysis is that, in a global analysis, `global_a[YYYMMDDHH]_v[YYYYMMDDHH].nc` has the same analysis and valid times. Moreover, the local filename for the global analysis has a fixed `forecast_length` as 0. For example, `glb_l0_d0[domain_id].nc`

#### download LAM forecasts

