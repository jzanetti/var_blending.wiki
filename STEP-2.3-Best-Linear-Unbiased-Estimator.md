## STEP 2.3.1 Obtain the model error coefficient
The codes for BLUE is shown below:
```
    err_componenet0 = (lvl_glb_fcst_err + lvl_lam_fcst_err)**(-1)
```
For example, the shape of `err_componenet0` is `(219537, 1)`. Then in order to calculate BLUE fast, we convert the regular shape of `(219537, 219537)` (e.g., from `err_componenet0 * err_componenet0`) to sparse matrix:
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

## STEP 2.3.2 Smooth the model error coefficient over levels:
The codes below show that how the model weight (or called model error coefficient) is smoothed (e.g., `model_weights` means `all_err_coef` from the above section)
```
def smooth_model_weights(model_weights, total_model_levels, gaussian_sigma=1.0):
    """ using a gaussian filter to smooth the model weights"""
    # 1: extract the model weight diagnoal
    model_weights_diag = []
    for lvl in range(0, int(total_model_levels)):
        model_weights_diag.append(model_weights[lvl].diagonal())
    model_weights_diag_array = numpy.asarray(model_weights_diag)
    
    # 2: filter the model weight diagnoals vertically
    model_weights_diag_filtered = gaussian_filter1d(
        model_weights_diag_array, gaussian_sigma, axis=0)
    
    # 3: revert the diagnoals back to a sparse matrix
    matrix_length = model_weights_diag_array.shape[1]
    matrix_range  = numpy.array(range(0, matrix_length))
    
    smoothed_model_weights = []
    for lvl in range(0, int(total_model_levels)):
        cur_model_weights = csc_matrix(
            (model_weights_diag_filtered[lvl, :], (matrix_range, matrix_range)), 
        shape=(matrix_length, matrix_length))
        smoothed_model_weights.append(cur_model_weights)
    
    return smoothed_model_weights
```

