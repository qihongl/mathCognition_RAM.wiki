# Welcome to the mathCognition_RAM wiki!


## genTrainExp:

In MATLAB, after setting all the parameters appropriately, type `outputImgs()` to generate training images. 

Here're some examples for **the oneObj data set** (28 x 28 pixels): 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/oneObj.jpg" width="512">


To get these images, first, I place the object at the center, then translate the location of that object by a random vector. The distribution of the random vector is **uniform over a disk** (see the figure below). 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_circle_smpSize2000.jpg" width="800">


Similarly, you can generate images with multiple objects, here's a demo:  

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/multiObj.jpg" width="800">

The size of the object can be stochastic: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/multiObj_varySize.jpg" width="800">


---
There are **two additional distributions** that you can use (for the random vector): 

Elliptical: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_elip_smpSize2000.jpg" width="800">


Rectangular: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_rect_smpSize2000.jpg" width="800">





## fixate: (under construction)
references: 
[1] https://github.com/seann999/tensorflow_mnist_ram
[2] http://arxiv.org/abs/1406.6247

Fixate on the object with the recurrent attention mechanism. 

