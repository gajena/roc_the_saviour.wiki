# Running_program

Make sure have the following dependencies satisfied.

## Dependencies
* [ROS](www.ros.org) : Robot Operating System  
For Installing ROS refer [ROS Installation Guide](http://wiki.ros.org/ROS/Installation). Preferably install `ROS-desktop-full`, otherwise, make sure all relevant packages are installed.
* [Mavros](http://wiki.ros.org/mavros) : ROS communication driver for various autopilots with MAVLink communication protocol.  
Run `sudo apt-get install ros-kinetic-mavros` and `sudo apt-get install ros-kinetic-mavros-extras`
* [px4flow_node](http://wiki.ros.org/px4flow_node) : This package parses the MAVLINK messages from the PX4Flow optical flow board, and converts them to ROS messages before publishing them.  
Refer to the guide on the link for installing this.   
* [Eigen3](http://eigen.tuxfamily.org/dox/) : Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.  
Run `sudo apt-get install libeigen3-dev` from command line or to install from source use the instructions from the [link](https://bitbucket.org/eigen/eigen/src/034b6c3e101792a3cc3ccabd9bfaddcabe85bb58/INSTALL?at=default&fileviewer=file-view-default)
* [CV Bridge](http://wiki.ros.org/cv_bridge) : converts between ROS Image messages and OpenCV images.  
Run `sudo apt-get install ros-kinetic-cv-bridge`
* [Image transport](http://wiki.ros.org/image_transport) : For subscribing and publishing images as ROS message.  
Run `sudo apt-get install ros-kinetic-image-transport`
* [voxel grid](http://wiki.ros.org/voxel_grid) : For subscribing and publishing images as ROS message.  
Run `sudo apt-get install ros-kinetic-voxel-grid`
* [global planner](http://wiki.ros.org/global_planner): This package provides an implementation of a fast, interpolated global planner for navigation.

**Note**  We implemented this system on ROS Kinetic, so all the instructions are for installing ROS Kinetic packages, though feel free to replace the `-kinetic` with whatever your ROS distro might be.

## Packages
* For odometry
  * [rovio](https://github.com/gajena/rovio)
* For Reconstruction
  * [flame_ros](https://github.com/gajena/flame_ros)
* For Mapping
  * [octomap_mapping](https://github.com/gajena/octomap_mapping)
* For [Controller](https://github.com/gajena/roc_the_saviour/tree/master/controller), [costmap_2d](https://github.com/gajena/roc_the_saviour/tree/master/costmap_2d), [tfmini_ros](https://github.com/gajena/roc_the_saviour/tree/master/height_estimator/tfmini_ros), [height_estimator](https://github.com/gajena/roc_the_saviour/tree/master/height_estimator/estimator), [gripper_control](https://github.com/gajena/roc_the_saviour/blob/master/controller/scripts/gripper.py) 
  * [roc_the_saviour](https://github.com/gajena/roc_the_saviour)
  > for adding px-ros-pkg
    ```sh
    git submodule sync --recursive 
    git submodule update --init --recursive
    ```
* For exploration (frontier detection)
  * [frontier_explorer](https://github.com/gajena/frontier_explorer)
* For Trajectory generation
  * [mav_trajectory_generation](https://github.com/gajena/mav_trajectory_generation)

## Run
* first run separate roscore
* then launch rovio (For Odometry)
  * rovio also contain launch for bluefox and xsens
```sh
roslaunch rovio rovio_node.launch
# for rovio reset 
./rovio_ws/src/rovio/scripts/reset.sh 
```
For visualization (to check that frame is alligned with world frame) 
* `export ROS_MASTER_URI=http://ros_ip:11311`
  * example: `export ROS_MASTER_URI=http://192.168.1.122:11311`
* then launch rviz on ground station and check is mav frame aligned with world
Then launch vin_mission_control.launch (High level PID Controller )
```xml
<launch>
       #heigt estimator
	<include file="$(find estimator)/launch/zestimator.launch"/>
	# aruco launch with usb_cam
        <include file="$(find aruco_ros)/launch/usb_cam.launch"/> 
	<!-- <include file="$(find px4flow)/launch/px4flow.launch"/> 

	<node pkg="robot_exploration" type="frontier_detection" name="robot_exploration" clear_params="true" respawn="true"/> -->
	<node pkg="mav_trajectory_generation_ros" type="waypoint_node" name="waypoint_node" clear_params="true" respawn="true"/>
	 <node pkg="controller" type="aruco_median_filter.py" name="aruco_median_filter" clear_params="true"/> 
	 <node pkg="controller" type="gripper.py" name="gripper" clear_params="true" /> 
	<node pkg="controller" type="vin_mission_control" name="vin_mission_control" clear_params="true" output="screen" respawn="true">
		<rosparam file="$(find controller)/param/vin_mission_control.yaml" />
	</node>

</launch> 
```
open another shell 
```sh 
roslaunch controller vin_mission_control.launch
# for yaw_init 
rosparam set /controller/vin_mision_control/yaw_reset 1
```

* gripper control
  * [Check here](https://github.com/gajena/roc_the_saviour/blob/56f53a065183cd8b020aace125be259f053b94aa/controller/scripts/gripper.py#L163)
* For waypoints go to mav_traj_ws
  * then go to mav_tajectory_generation_ros src folder 
  * and edit waypoint node