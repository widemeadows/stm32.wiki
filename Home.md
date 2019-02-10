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
First clone the repository to your workspace. The example assumes that the user has a directory called workspace in their home directory.
```
user@linux:~/workspace$ git clone ...
user@linux:~/workspace$ cd stm32
```

### Download and Install CodeSourcery ARM Toolchain (Compiler)
Next, let's install the pre-built compiler toolchain for ARM Cortex-M. On Ubuntu, we can do this easily from an Ubuntu Personal Package Archive (PPA) maintained by “GCC ARM Embedded Maintainers” team:
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
sudo apt-get update
sudo apt-get install gcc-arm-embedded
```
(The above instructions are taken from https://github.com/ros2/freertps/wiki/Prerequisites)

### Download and Install STLink Flash Programmer Software
In the root directory of the repository, clone the stlink software. 
```
user@linux:~/workspace$ cd stm32
user@linux:~/workspace/stm32$ git clone git://github.com/texane/stlink.git
```

Go to the stlink directory and compile the software. Before compiling, make sure that the packages autoconf automake pkg-config libusb-1.0-0-dev are installed.
```
user@linux:~/workspace/stm32$ cd stlink
user@linux:~/workspace/stm32$ sudo apt-get install autoconf automake pkg-config libusb-1.0-0-dev
user@linux:~/workspace/stm32/stlink$ make
user@linux:~/workspace/stm32/stlink$ cd build/Release
user@linux:~/workspace/stm32/stlink/build/Release$ cp st-* /usr/local/bin
```

If you have some error such as "autoreconfig: not found", this means that the package autoconf is missing. See: https://help.ubuntu.com/community/CompilingSoftware

Set necessary environment variables. (~ stands for /home/user)
```
user@linux:~/workspace/stm32/stlink$ echo PATH=\"$PATH:/home/user/workspace/stm32/stlink\" >> ~/.bashrc
user@linux:~/workspace/stm32/stlink$ source ~/.bashrc
```

## Compiling the Code
First, clone this repository to your workspace if you haven't already done so.
```
user@linux:~/workspace$ git clone ...
user@linux:~/workspace$ cd stm32
```
If your system cannot locate arm gcc binaries by default (for instance if you haven't installed the arm gcc compiler using apt-get but have set it up manually), you have to specify the absolute path for the toolchain in CMakeLists.txt. For this, open CMakeLists.txt and modify the following lines accordingly. (# means that the line is commented out.) 
```
# Default Toolchain Path
#set(TOOLCHAIN_PATH "/opt/CodeSourcery/arm-2011.09/bin/")
set(TOOLCHAIN_PATH "")
```

Then create a directory named build and go to that directory.
```
user@linux:~/workspace/stm32$ mkdir build
user@linux:~/workspace/stm32$ cd build
```

Afterwards, call cmake command to generate a makefile.
```
user@linux:~/workspace/stm32/build$ cmake ..
```

For only compiling the code, call the make command.
```
user@linux:~/workspace/stm32/build$ make
```

For both compiling and flashing the code to an STM32F4Discovery, connect the board to computer's USB port and call the make flash command. While flashing, the LED LD1 should be blinking green and red. After flashing is complete, the LED will become red. 

Warning: make flash requires stlink software to be installed (see the instructions above).
```
user@linux:~/workspace/stm32/build$ make flash
```

After flashing the software to STM32, make sure that the green LED (LD4) is blinking. If not, reset the device for it to start blinking.