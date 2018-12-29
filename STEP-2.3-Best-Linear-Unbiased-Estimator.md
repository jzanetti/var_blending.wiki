## STEP 2.3 Best Linear Unbiased Estimator
The codes for BLUE is shown below:
```
    err_componenet0 = (lvl_glb_fcst_err + lvl_lam_fcst_err)**(-1)
```
The shape of `err_componenet0` is `(219537, 1)`. Then in order to calculate BLUE fast, we convert the regular shape of `(219537, 219537)` to sparse matrix:
``` 
    matrix_length = lvl_lam_fcst_err.shape[0]
    matrix_range  = numpy.array(range(0, matrix_length))

    lvl_lam_fcst_err = csc_matrix(
        (lvl_lam_fcst_err.reshape(matrix_length), (matrix_range, matrix_range)), 
        shape=(matrix_length, matrix_length))
    
    err_componenet0 = csc_matrix(
        (err_componenet0.reshape(matrix_length), (matrix_range, matrix_range)), 
        shape=(matrix_length, matrix_length))
```
From the above codes, we have the shapes of `lvl_lam_fcst_err` and `err_componenet0` as `(219537, 219537)`. Then the coefficient from the errors is:
```
    err_coef = lvl_lam_fcst_err.dot(err_componenet0)
    all_err_coef.append(err_coef)
``` 
The shape of `err_coef` is `(219537, 219537)`, and `all_err_coef` is a list contains all levels.
