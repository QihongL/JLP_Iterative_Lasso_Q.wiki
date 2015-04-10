Welcome to the JLP_Iterative_Lasso_Q wiki!

### 1. The inputs for the iterative lasso procedure
`fitObj = iLasso(X, Y, CV, ...)`
* X: matrix - numItems x numVoxels
* Y: binary vector - numItems x 1 (code target items with 1)
* CV: binary matrix - numItems x nCV (code the test items with 1)

![(https://www.google.com/search?q=lasso&es_sm=119&biw=1115&bih=661&source=lnms&tbm=isch&sa=X&ei=xkYoVa-rNNjkoAS7tYDgCg&ved=0CAYQ_AUoAQ#imgrc=4r1fMOhQcWoltM%253A%3Bu6OhSODKyM0z7M%3Bhttp%253A%252F%252Fvignette2.wikia.nocookie.net%252Fdeadliestwarrior%252Fimages%252F5%252F54%252FIst2_2607087-lasso.jpg%252Frevision%252Flatest%253Fcb%253D20100616214523%3Bhttp%253A%252F%252Fdeadliestwarrior.wikia.com%252Fwiki%252FLasso%3B380%3B371)
]

### 2. Get data into MATLAB

First of all, we need to pick a format 

* Head/BRIK (AFNI) 
* nifti (General/NIH). Here's a link to a matlab toolbox that handls nifti files: http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image