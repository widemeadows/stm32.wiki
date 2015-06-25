# How to Setup
Copy the rosembedded_tutorials folder in the repository to your catkin workspace's src folder. 
```
user@linux:~/Projects/stm32$ cp -a rosembedded_tutorials ~/catkin_ws/src
```

Go to your catkin workspace and call catkin_make to compile the tutorials.
```
user@linux:~/Projects/stm32$ cd ~/catkin_ws
user@linux:~/catkin_ws$ catkin_make
```

Initialize ROS master if it was not initialized.
```
user@linux:~/catkin_ws$ roscore
```

Open a new terminal window and run ultrasonic_listener node to display ultrasonic sensor output. Make sure that you have connected the HC-SR04 sensor to STM32 as described here: https://github.com/bosch-ros-pkg/stm32/wiki/How-to-Setup#pin-locations-for-ultrasonic-sensor-hc-sr04
```
user@linux:~/catkin_ws$ rosrun rosembedded_tutorials ultrasonic_listener
```

Open another window and run imu_listener node to display IMU sensor output. Make sure that you have connected the MPU-6050 sensor to STM32 as described here: https://github.com/bosch-ros-pkg/stm32/wiki/How-to-Setup#pin-locations-for-imu-sensor-mpu-6050
```
user@linux:~/catkin_ws$ rosrun rosembedded_tutorials imu_listener
```