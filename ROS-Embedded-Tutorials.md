## System Settings
### IP Address
Currently, STM32F4Discovery has the static IP address 10.3.84.99 and expects the remote device to have an IP address 10.3.84.100. For interfacing it with your computer, go to your network settings and set static IP address 10.3.84.100 with netmask 255.255.255.0.

### Pin Locations for Ultrasonic Sensor HC-SR04
HC-SR04 has four pins: VCC (5V), ground, echo, and trigger. You should connect Trigger to PC6 and Echo to PA0 on STM32F4Discovery.

### Pin Locations for IMU Sensor MPU-6050
VCC: 5V, GND: GND, SCL: PB6, SDA: PB7, ADD: GND

## Running the Tutorials
Running the tutorial assumes that you have installed ROS and created a catkin workspace. Go to <a href="http://wiki.ros.org/ROS/Installation">ROS Installation</a> if ROS is not set up in your system. Afterwards, copy the rosembedded_tutorials folder in the repository to your catkin workspace's src folder. 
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

Open a new terminal window and run ultrasonic_listener node to display ultrasonic sensor output. Make sure that you have connected the HC-SR04 sensor to STM32 as described above.
```
user@linux:~/catkin_ws$ rosrun rosembedded_tutorials ultrasonic_listener
```

Open another window and run imu_listener node to display IMU sensor output. Make sure that you have connected the MPU-6050 sensor to STM32 as described above.
```
user@linux:~/catkin_ws$ rosrun rosembedded_tutorials imu_listener
```