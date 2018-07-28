# Hardware
* MAV-Frame
  * [Tarot Ironman 650](https://hobbyking.com/en_us/tarot-fy650-iron-man-650-quad-copter-carbon-kit-tl65b01.html?___store=en_us)

![tarrot ironman](http://www.mydronehq.com/content/images/thumbs/0000047_tl65b01-tarot-iron-man-650-3k-carbon-fiber-fully-foldable-quadcopter-frame_300.jpeg)
  > easily replaceable with any MAV frame with good payload carrying structure

* Autopilot
  * We are using [Pixhawk 1](https://docs.px4.io/en/flight_controller/pixhawk.html) although the user can select  anyone from [this list](https://docs.px4.io/en/flight_controller/)
![Pixhawk 1](https://docs.px4.io/assets/hardware/hardware-pixhawk.png)

* Onboard Processing Unit
  * [Intel NUC7i5BNH](https://www.intel.in/content/www/in/en/products/boards-kits/nuc/kits/nuc7i5bnh.html) (i5, 16GB RAM, 128GB SSD)
  > It can be done with 8GB RAM and lower Storage Capacity

* Cameras
  * [mvBlueFOX-MLC](https://www.matrix-vision.com/USB2.0-single-board-camera-mvbluefox-mlc.html) for Visual Inertial Odometry 
  > It can be easily replaceable with any camera which takes a hardware synched trigger from IMU
  * [PlayStation Eye](https://en.wikipedia.org/wiki/PlayStation_Eye) downward facing camera
  > This camera can provide images at 120 frames per second and it also has [low-cost](https://www.amazon.com/PlayStation-Eye-3/dp/B000VTQ3LU/ref=pd_lpo_sbs_63_t_0?_encoding=UTF8&psc=1&refRID=YS1HBH8YYNCKPB8J01SQ)

* IMU
  * [Xsens MTi 10](https://www.xsens.com/products/mti-10-series/) it can take in as well as generate trigger signals for Camera IMU synchronization
* Dynamixel 
* [Tfmini LiDAR](http://www.benewake.com/en/tfmini.html) 
* Sonar
* Battery
* Motor [SunnySky 740kv](http://www.rcsunnysky.com/index.php?s=/Article/detail/id/127/m/Home.html&lang=en-us)
* ESC
* TTLtoUSB converter
* DynamixelToUSB converter

# Software
* Ubuntu Operating System
  * Version: 16.04 LTS Xenial Xerus
  * [64-bit deaktop image](http://releases.ubuntu.com/releases/16.04/)

* Robot Operating System: [ROS-Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
  > Recommended full-desktop version

* Robust Visual Inertial Odometry
  * git repository: [ROVIO](https://github.com/ethz-asl/rovio)
  * branch: master

* mavros 
  * git repository: [mavros](https://github.com/mavlink/mavros)
  * branch: master

* MAV Trajectory generation
  * git repository: [mav_trajectory_generation](https://github.com/ethz-asl/mav_trajectory_generation)
  * branch: master

* Xsens ros driver
  * git repository: [ethzasl_xsens_driver-release](https://github.com/ethz-asl/ethzasl_xsens_driver-release)
  * branch: master

* Bluefox2 ros driver
  * git repository: [bluefox2](https://github.com/KumarRobotics/bluefox2)
  * branch: master

* TFmini ros driver
  * git repository: [TFmini-ROS](https://github.com/TFmini/TFmini-ROS)
  * branch: master

* Costmap_2d
  * ros wiki: [costmap_2d](http://wiki.ros.org/costmap_2d)

* 

