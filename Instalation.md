## ROS
To install and configure your ROS environment, we recommend you to see the installation guide present in the [ROS.org](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment). For this project, we use the ROS Noetic distribution. You can see [here](http://wiki.ros.org/noetic/Installation/Ubuntu) on how to install and configure this specific distribution.

## Kinect

### RGBD camera

A RGBD camera is a fundamental component when you're working with Point Clouds. One of the cheapest is the Kinect camera. 
One of the most used libraries for usage if this camera is the libfreenect.  The setup will be described in the next paragraphs. It is compatible with Ubuntu 20.04 and ROS Noetic. 

To start, install all the dependencies needed:

```
sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev ros-noetic-rgbd-launch
```

Now, clone the libfreenect GitHub repository to the folder you chose:

```
git clone https://github.com/OpenKinect/libfreenect.git
```

After that, make and install the code:

```
cd libfreenect 
mkdir build
cd build
cmake -L ..
make
sudo make install
sudo ldconfig /usr/local/lib64/
```

You can already run the Kinect by using:

```
freenect-glview
``` 

Supposing you already have your catkin workspace, you need to download the necessary ROS package:
```
cd ~/catkin_ws/src
git clone https://github.com/ros-drivers/freenect_stack.git
```
Now, you do catkin make so that ROS recognizes the package:
```
cd ..
catkin_make
```
After that, do the following so that ROS knows were the files are:
```
source devel/setup.sh
```
If you use zsh, just change the `.sh` accordingly.

Now, you need to launch the freenect to publish the camera topics:
```
roslaunch freenect_launch freenect.launch depth_registration:=true
```
In our launch files, we use the OpenNI library to launch the Kinect. ROS is already interfaced with this library, but the ROS desktop full installation may not install OpenNI packages. If so, we need to install it from the package manager:
```
sudo apt-get install ros-noetic-openni-launch 
```
If you want to use this library with other cameras such Asus Xtion Pro and Primesense Carmine, you must install OpenNI2:
```
sudo apt-get install ros-<version>-openni2-launch   
```
## Package
