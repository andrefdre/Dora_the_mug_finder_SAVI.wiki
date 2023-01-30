# Record and play a bag file

## How to save a bag file.

Start the device:

``` 
roslaunch openni_launch openni.launch depth_registration:=true
 ```

Record the bag:

``` 
rosbag record camera/depth_registered/image_raw camera/depth_registered/camera_info camera/rgb/image_raw camera/rgb/camera_info --duration=20s -O kinect
``` 
Get information about the recorded bag file:
``` 
rosbag info kinect.bag 
```
## How to play the recorded bag file

Start camera:
```
roscore
``` 
``` 
rosparam set /use_sim_time false
roslaunch openni_launch openni.launch load_driver:=false
```
Open rviz and create a PointCloud2 display of /camera/depth_registered/points, with fixed frame /camera_link.
```
rosrun rviz rviz  
``` 
``` 
rostopic hz /camera/depth_registered/points
``` 
Playing back data:
``` 
rosbag play -l --clock <file_name.bag>
```

