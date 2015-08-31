# How to Setup
In this wiki, we give a tutorial on how to compile and flash the software to STM32F4Discovery. The tutorial assumes that the developer uses a Linux PC. With small modifications, developers using other OSs can also make use of this tutorial.

After setting up the system, STM32F4Discovery can be connected to a PC. Here is a <a href="https://github.com/bosch-ros-pkg/stm32/wiki/ROS-Embedded-Tutorials">tutorial</a> for displaying ultrasonic or IMU sensor outputs on PC.

## Required Hardware
### Embedded platform
![](https://github.com/bosch-ros-pkg/stm32/blob/master/doc/stm32f4_discovery_pinout.jpg)

The embedded software runs on an STM32F4Discovery board. For further details:
http://www.st.com/stm32f4-discovery

http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/LN1848/PF252419
### USB Cable
For powering up and flashing software, the host computer needs to be connected to the STM32F4Discovery platform via USB cable, which is typically included in the STM32F4Discovery accessory kit.

### Ethernet Cable
ROS messages are transmitted over Ethernet. STM32F4Discovery should be connected to a host computer, on which there is a ROS master.

### Optional: Ultrasonic Sensor HC-SR04
<img src="https://github.com/bosch-ros-pkg/stm32/blob/master/doc/HC-SR04.jpg" width="350" />

The sensor HC-SR04 is required for the ultrasonic sensor example. If another ultrasonic sensor is being used, HC-SR04 library may have to be modified. For interfacing the sensor to STM32F4Discovery, four wires are required.

### Optional: IMU Sensor MPU-6050
<img src="https://github.com/bosch-ros-pkg/stm32/blob/master/doc/GY-521.png" width="250" />

The sensor MPU-6050 (GY-521) is required for the IMU sensor example. For interfacing the sensor, five wires and two resistors (e.g. 10 kOhm resistors) are required.



## Setting Up Compiler Toolchain and Flash Programming Software
For manual setup, click <a href="https://github.com/bosch-ros-pkg/stm32/wiki/Setting-Up-ARM-GCC-Compiler-and-STLink-Flash-Programmer-Manually">here</a>. For automatic setup, first clone the repository to your workspace.
```
user@linux:/home/user/workspace$ git clone ...
user@linux:/home/user/workspace$ cd stm32
```
Run the setup.sh script, specifying an install directory (/home/user/stm32-tools below), and source the ~/.bashrc file
```
user@linux:/home/user/workspace/stm32$ ./setup.sh /home/user/stm32-tools
user@linux:/home/user/workspace/stm32$ source ~/.bashrc
```
if you have some error autoreconfig: not found 
https://help.ubuntu.com/community/CompilingSoftware

## Compiling the Code
First, clone this repository to your workspace if you haven't already done so.
```
user@linux:/home/user/workspace$ git clone ...
user@linux:/home/user/workspace$ cd stm32
```
If your system cannot locate arm gcc binaries by default, you have to specify the absolute path for the toolchain in CMakeLists.txt. For this, open CMakeLists.txt and modify the following lines accordingly. (# means that the line is commented out.)
```
# Default Toolchain Path
#set(TOOLCHAIN_PATH "/opt/CodeSourcery/arm-2011.09/bin/")
set(TOOLCHAIN_PATH "")
```

Then create a directory named build and go to that directory.
```
user@linux:/home/user/workspace/stm32$ mkdir build
user@linux:/home/user/workspace/stm32$ cd build
```

Afterwards, call cmake command to generate a makefile.
```
user@linux:/home/user/workspace/stm32/build$ cmake ..
```

For only compiling the code, call the make command.
```
user@linux:/home/user/workspace/stm32/build$ make
```

For both compiling and flashing the code to an STM32F4Discovery, connect the board to computer's USB port and call the make flash command. While flashing, the LED LD1 should be blinking green and red. After flashing is complete, the LED will become red.
```
user@linux:/home/user/workspace/stm32/build$ make flash
```

After flashing the software to STM32, make sure that the green LED (LD4) is blinking. If not, reset the device for it to start blinking.