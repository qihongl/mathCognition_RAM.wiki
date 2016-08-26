## counting:


The counting model is based on the following RAM (recurrent attention model [2]) code[3], which is a debugged version of [1]. 

This model extracts a local patch of the entire image at each time step, and integrate information over time to form a representation of the environment. For example, given an image of, say, 4 objects, the model's task is to look around and say "four" at the end ([ram_subitizing.py](https://github.com/QihongL/mathCognition_RAM/blob/master/src/counting/ram_subitizing.py)). Note that each individual glimpse is not big enough to decide the amount of objects in the image. 


<br><br><br>
References: 

[1] https://github.com/seann999/tensorflow_mnist_ram

[2] http://arxiv.org/abs/1406.6247

[3] https://github.com/QihongL/RAM