Welcome to the JLP_Iterative_Lasso_Q wiki!

### The inputs for the iterative lasso procedure
`fitObj = iLasso(X, Y, CV, ...)`
* X: matrix - numItems x numVoxels
* Y: binary vector - numItems x 1 (code target items with 1)
* CV: binary matrix - numItems x nCV (code the test items with 1)



### 1. Get data into MATLAB

First of all, we need to pick a format 

a. Head/BRIK (AFNI) 

b. nifti (General/NIH) 

Here's a link to a matlab toolbox that handls nifti files: http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image