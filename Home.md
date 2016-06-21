# Welcome to the mathCognition_RAM wiki!


## genTrainExp:

In MATLAB, after setting all the parameters appropriately, type `outputImgs_*()` to generate training images. 

Here're some examples for **the oneObj data set** (28 x 28 pixels): 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/oneObj.jpg" width="512">

To get these images, first, I place the object at the center (14,14), then translate the location of that object by a random vector. The distribution of the random vector is uniform over a disk (see the figure below). 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_smpSize2000.jpg" width="1024">
