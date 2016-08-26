## genTrainExp:

Under `src/genTrainExp` directory, I have some MATLAB code the generate training images that is suited for the counting task. It should be simple to use: after setting all the parameters appropriately, just run `outputImgs()`. I will automatically save images to a pre-specified directory.

Here're some parameters that you can set: 

* `numImages`: the number of images you want to generate 
* `showImg`: show a sample image after the data is generated 
* `saveImg`: save the data in image format, such as jpg
* `saveStruct`: save the data as feature vector, which is obtained by unrolling the image matrix. At the end of the vector, the number of object (1 element), and the coordinates of the objects (max_num_obj X 2 element) are attached. 
* `pattern`: (string) the distribution of the distortion vector 
* `alignment`: center the object array OR left-align them
* `max_num_obj`: (int) the maximum number of objects in the image 
* `obj_radius`: (int) the radius of the object 
* `varySize`: (bool) randomize the size of the object
* `frame_ver` & frame_hor: (int) vertical and horizontal length of the image 
* `frame_boundary`: (int) distance between objects and the boundary of the image, before distortion  
* `frame_space`: (int) spacing in between each object, before distortion 
* `distortion_x` & `distortion_y`: (float) horizontal and vertical distortion 
* frame_rand_vecDistribution: (string) the shape of the distribution of the distortion vector 
* `supervised`: (bool) indicate that there is a label attached at the end of the image 
* `numObj_sampling`: (string) the distribution of the number of objects in the image 


<br><br><br>
##Examples 

Here's a data set called "oneObj": There is only one object in the image. The model's task is to direct its eye and fixate on the object. 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/oneObj.jpg" width="512">


When the my code generates these images, first, it places the object at the center, then it translates the location of that object by a random vector. The distribution of the random vector is **uniform over a disk** (see the figure below) with a pre-specified radius. Note that when the points are uniform over a disk, the norm will not be uniform, since there are more points on the surrounding region (than the center). 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_circle_smpSize2000.jpg" width="600">

<br><br>
Similarly, you can generate images with multiple objects, here's a demo:  

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/multiObj.jpg" width="800">

The size of the object can be random: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/multiObj_varySize.jpg" width="800">


There are **two distributions** of the random vector that you can use: 

1. Elliptical: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_elip_smpSize2000.jpg" width="600">

Note that the previous **uniform-disk** is just a special case of this elliptical distribution. 


2. Rectangular: 

<img src="https://github.com/QihongL/mathCognition_RAM/blob/master/demo/randVecDistribution_rect_smpSize2000.jpg" width="600">




