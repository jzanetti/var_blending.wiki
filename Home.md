# NWP models blending using Three Dimensional Variational approach
![3DVar for NWP models blending](https://github.com/jzanetti/var_blending/blob/master/doc/Lorenz.png)

--------------------------------------------------------------------------------------------

**VAR_BLENDING** package provides a method to blend different NWP models at spectral space

--------------------------------------------------------------------------------------------

> _Assumptions_
> * a global model (e.g., GFS or ECMWF) is able to provide better large scale weather patterns than a limited area model (e.g., high resolution WRF)
> * the truth of atmosphere lies between the global model and limited area model
> * there are no correlations among the fields to be blended
> * a global model and a limited area model contains similar amount of energies for the large scale patterns (e.g., where the wavenumber is bigger than a certain value)
> * the imbalances among fields after the blending analysis can be solved by the model itself

--------------------------------------------------------------------------------------------

**VAR_BLENDING** workflow examples

--------------------------------------------------------------------------------------------

[Step 1: preparing model errors](https://github.com/jzanetti/var_blending/wiki/Prepare-model-errors)

* [STEP 1.1 Download (or prepare) the model inputs](https://github.com/jzanetti/var_blending/wiki/STEP-1.1-Download-model-inputs)

* [STEP 1.2 Determine the model error estimation criteria](https://github.com/jzanetti/var_blending/wiki/STEP-1.2-determine-the-model-error-estimation-criteria)

* [STEP 1.3 Extract the model data](https://github.com/jzanetti/var_blending/wiki/STEP-1.3-extract-the-model-data)

* [STEP 1.4 Convert model data using FFT](https://github.com/jzanetti/var_blending/wiki/STEP-1.4-convert-model-data-using-FFT)

* [STEP 1.5 Calculate model errors](https://github.com/jzanetti/var_blending/wiki/STEP-1.5-calculate-model-errors)


[STEP 2 Running 3DVar blending](https://github.com/jzanetti/var_blending/wiki/STEP-2-run-3DVar-blending)

* [STEP 2.1 Determine the model blending criteria](https://github.com/jzanetti/var_blending/wiki/STEP-2.1-determine-the-model-blending-criteria)

* [STEP 2.2 Load model data, the model errors and auxiliary files](https://github.com/jzanetti/var_blending/wiki/STEP-2.2-Load-model-data,-the-model-errors-and-auxiliary-files)

* [STEP 2.3 Best Linear Unbiased Estimator](https://github.com/jzanetti/var_blending/wiki/STEP-2.3-Best-Linear-Unbiased-Estimator)

* [STEP 2.4 Running analysis](https://github.com/jzanetti/var_blending/wiki/STEP-2.4-Running-analysis)

