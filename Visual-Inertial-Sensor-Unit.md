#### Our MAV VIS unit has hardware-based synchronization between IMU and Camera:
* Using Bluefox2 global shutter camera:
  * [mvBlueFOX-MLC](https://www.matrix-vision.com/USB2.0-single-board-camera-mvbluefox-mlc.html)
     > accepts external hardware trigger 
* Using Xsens MTi-10 series:
  > It can take in as well as generate trigger signals for Camera IMU synchronization
  
  > It can be easily replaceable with any hardware trigger generator IMU like [razor IMU](https://www.sparkfun.com/products/retired/10736)

**Do not use an alternative like [Loitor Cam2pc](https://www.robotshop.com/en/loitor-cam2pc-visual-inertial-slam-sensor.html?gclid=CjwKCAjwgYPZBRBoEiwA2XeupSSwkOklBXtg1yz2Y7qdqO-8TgNIR3VsPJ4o_NPxjCCH2l9cyb-JzRoCbw0QAvD_BwE) Visual-Inertial SLAM Sensor or [Optor](https://www.robotshop.com/en/optor-visual-inertial-camera.html) Visual-Inertial sensor.** 

> These above two sensors have high drift in IMU with time

You can use Arduino based hardware clock sync:

![arduino sync](http://grauonline.de/wordpress/wp-content/uploads/bluefox2_mpu6050_synchronize.png)

For this build, instruction are given [here](http://grauonline.de/wordpress/?page_id=1951)