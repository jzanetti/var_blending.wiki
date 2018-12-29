# STEP 1: Preparing model errors used in the 3DVar cost function
**VAR_BLENDING** is able to prepare the errors for both global and limited area models, and these errors are to be used in the cost function to determine the analyzed fields

[STEP 1.1 Download (or prepare) the model inputs](https://github.com/jzanetti/var_blending/wiki/STEP-1.1-Download-model-inputs)

* 1.1.1 if download model inputs from AWS S3
    * download global model forecasts
    * download global model analysis
    * download LAM forecasts
    * data structure under the local working directory

* 1.1.2 if copy model inputs from somewhere else

* 1.1.3 check if all the required data are presented


[STEP 1.2 Determine the model error estimation criteria](https://github.com/jzanetti/var_blending/wiki/STEP-1.2-determine-the-model-error-estimation-criteria)

[STEP 1.3 Extract the model data](https://github.com/jzanetti/var_blending/wiki/STEP-1.3-extract-the-model-data)

[STEP 1.4 Convert model data using FFT](https://github.com/jzanetti/var_blending/wiki/STEP-1.4-convert-model-data-using-FFT)

[STEP 1.5 Calculate model errors](https://github.com/jzanetti/var_blending/wiki/STEP-1.5-calculate-model-errors)
