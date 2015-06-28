## Wiring
Connect STM32F4Discovery to your PC using an Ethernet cable.

### IP Address
Currently, STM32F4Discovery has the static IP address 10.3.84.99 and expects the remote device to have an IP address 10.3.84.100. For interfacing it with your computer, go to your network settings and set static IP address 10.3.84.100 with netmask 255.255.255.0.

### Pin Locations for Ultrasonic Sensor HC-SR04
HC-SR04 has four pins: VCC (5V), ground, echo, and trigger. You should connect VCC to STM32F4Discovery's 5V power supply and GND to STM32F4Discovery's ground pin. Then you should connect Trigger to PC6 and Echo to PA0 on STM32F4Discovery.

### Pin Locations for IMU Sensor MPU-6050
MPU-6050 has five pins that we will use: VCC (5V), ground, SCL (I2C clock), SDA (I2C data), and ADD (address). You should connect VCC to STM32F4Discovery's 5V power supply and GND to STM32F4Discovery's ground pin. In order MPU-6050's address being 0x68, which is currently hard-coded in MPU-6050 library in the software, you should connect ADD to STM32F4Discovery's ground pin as well.

I2C requires two pull-up resistors to be connected between SCL-5V and SDA-5V, respectively. We currently use two 10kOhm resistors. After connecting pull-up resistors, connect SCL to PB6 and SDA to PB7 on STM32F4Discovery.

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

Initialize ROS master if it was not initialized. It is important that STM32F4Discovery is initialized after master node is initialized. Reset STM32F4Discovery if necessary.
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