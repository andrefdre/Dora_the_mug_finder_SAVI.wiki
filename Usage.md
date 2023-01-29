## Train Model

## Detect and classify objects

## Initiate Kinect

It is possible to use a Kinect camera for real time objects detection. After installing the necessary libraries, just plug in the camera. 
Then, at the launch you need to define the kinect argument, like this:
```
roslaunch dora_the_mug_finder_bringup dora_bringup.launch fn:=<folder name> mn:=<model name> kinect:=true
```
After that, in the interface select the Kinect option:

![interface](https://user-images.githubusercontent.com/113982087/215345687-5e914fe5-5842-487c-b01e-4b678ea28fee.png)

