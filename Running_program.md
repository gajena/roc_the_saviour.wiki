```sh
roslaunch rovio rovio.launch
# for rovio reset 
./rovio_ws/src/rovio/scripts 
```
open other shell
```sh 
roslaunch controller vin_mission_control.launch
# for yaw_init 
rosparam set /controller/vin_mision_control/yaw_reset 1
```
launch file should look like this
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