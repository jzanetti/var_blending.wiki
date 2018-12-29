We may start blending the global model (e.g., GFS) and LAM model (e.g., WRF) together by either using:
* Using the model errors estimated from STEP 1
* Using the user defined model errors

However, we need to consider that
> if the LAM forecasts has similar magnitude to the global forecasts (e.g., LAM already has strong large scale forcing, or LAM contains a large scale system like a frontal precipitation), the use of blended analysis may lead to worse results (the noises introduced by the blending is larger than the errors inherent in the LAM forecasts)

[STEP 2.1 Determine the model blending criteria](https://github.com/jzanetti/var_blending/wiki/STEP-2.1-determine-the-model-blending-criteria)

[STEP 2.2 Load model data, the model errors and auxiliary files](https://github.com/jzanetti/var_blending/wiki/STEP-2.2-Load-model-data,-the-model-errors-and-auxiliary-files)

[STEP 2.3 Best Linear Unbiased Estimator](https://github.com/jzanetti/var_blending/wiki/STEP-2.3-Best-Linear-Unbiased-Estimator)

[STEP 2.4 Running analysis](https://github.com/jzanetti/var_blending/wiki/STEP-2.4-Running-analysis)