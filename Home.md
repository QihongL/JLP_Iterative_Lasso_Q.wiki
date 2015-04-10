Welcome to the JLP_Iterative_Lasso_Q wiki!

### 1. The inputs for the iterative lasso procedure
`fitObj = iLasso(X, Y, CV, ...)`
* X: matrix - numItems x numVoxels
* Y: binary vector - numItems x 1 (code target items with 1)
* CV: binary matrix - numItems x nCV (code the test items with 1)



### 2. Get data into MATLAB

First of all, we need to pick a format 

* Head/BRIK (AFNI) 
* nifti (General/NIH). Here's a link to a matlab toolbox that handls nifti files: http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image