## Train Model
To Train the model, run the code:
```
rosrun dora_the_mug_finder_bringup model_train.py -fn <folder_name> -mn <model_name> -n_epochs 50 -batch_size 256 -c 0
```

Where the __*<folder_name>*__ and __*<model_name>*__  should be replaced by the names you want to give. 

Here you can control the number of epochs you want the train to do with the `-n_epochs`, as well as the batch size with `-batch_size`. 
The `-c` is the number of cuda device.

There are also a few arguments of the model train script that you can see by doing the `-h` when executing the script. 
You can pre-visualize the dataset using `-p`; visualize the loss during the train with `-v`; define loss value as stop criteria with `-loss`, being the default value 0.01; as well as define a learning rate of the model by adding `-lr`, being the default value 0.01. 

At any moment you can exit the training and the next time you launch, you can resume it.

## Detect and classify objects
To run the detector with a previous trained model run the code:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name>
```
Where the __*<folder_name>*__ and __*<model_name>*__ should be replaced by a name for the model previously set while training. 
If you want to visualize extracted images run:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> visualize:=True
```
It's also possible to add the argument __*audio*__ to initialize audio describing the objects, setting it to true:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> audio:=true
```

## Usage
The main launch commands and args are visible in the [README](https://github.com/andrefdre/Dora_the_mug_finder_SAVI/blob/main/README.md) and in the previous section, but there are also a few extras that are meant to simplify the usage. 

It's possible to add the argument `rqt_graph` to initialize RosGraph, setting it to true:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> rqt_graph:=true
```
It's also possible to add the argument `audio` to initialize audio describing the objects, setting it to true:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> audio:=true
```
Where the <folder_name> and <model_name> should be replaced by a name for the model previously set while training. 
## Kinect

### Initialize Kinect mode
It is possible to use a Kinect camera for real time objects detection. After installing the necessary libraries, just plug in the camera. 
Then, at the launch you need to define the `kinect` argument, like this:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch fn:=<folder name> mn:=<model name> kinect:=true
```
After that, in the interface select the Kinect option:

![interface](https://user-images.githubusercontent.com/113982087/215345687-5e914fe5-5842-487c-b01e-4b678ea28fee.png)

### Initialize bag file mode

It's also possible to use a previously recorded bag file of an RGBD camera for object detection with our project. First, make sure the bagfile is stored inside the `rosbag` folder that's inside Dora.
Now, when launching, you need to define the `bag` variable and the `bag_name` as well, like this:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> bag:=true bag_name:=<your_bag_file_name>
```
By default, the bag file name is `kinect_complete`, but if you gave another name, then just tell it to the launch file as previous mentioned.

To initialize RViz, use the argument `rviz`:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch mn:=<model_name> fn:=<folder_name> rviz:=true
```