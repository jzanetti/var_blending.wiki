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




