# STEP 1: Preparing model errors used in the 3DVar cost function
**VAR_BLENDING** is able to prepare the errors for both global and limited area models, and these errors are to be used in the cost function to determine the analyzed fields
## STEP 1.1: Download (or prepare) the model inputs
First we need to download (or copy over) the model inputs under certain formats in the working directory
### if we want to download model inputs from AWS S3