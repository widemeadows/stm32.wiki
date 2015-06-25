## Required Hardware
### Embedded platform
![](https://github.com/bosch-ros-pkg/stm32/blob/refactored/doc/stm32f4_discovery_pinout.jpg)

The embedded software runs on an STM32F4Discovery board. For further details:
http://www.st.com/stm32f4-discovery

http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/LN1848/PF252419
### USB cable
For powering up and flashing software, the host computer needs to be connected to the STM32F4Discovery platform via USB cable, which is typically included in the STM32F4Discovery accesory kit.

### Ethernet cable
ROS messages are transmitted over Ethernet. STM32F4Discovery should be connected to a host computer, on which there is a ROS master.

### Optional: Ultrasonic sensor HC-SR04
<img src="https://github.com/bosch-ros-pkg/stm32/blob/refactored/doc/HC-SR04.jpg" width="350" />

The sensor HC-SR04 is required for the ultrasonic sensor example. If another ultrasound sensor is being used, HC-SR04 library may have to be modified.

### Optional: IMU sensor

## Download and install CodeSourcery ARM Toolchain (Compiler)

Download the compiler from here:
https://sourcery.mentor.com/sgpp/lite/arm/portal/package9740/public/arm-none-eabi/arm-2011.09-69-arm-none-eabi-i686-pc-linux-gnu.tar.bz2

Then extract the compiler software into /opt/CodeSourcery directory.
```
root@linux:/home/user/Downloads$ mkdir /opt/CodeSourcery
root@linux:/home/user/Downloads$ cd /opt/CodeSourcery
root@linux:/opt/CodeSourcery$ tar xvf /home/user/Downloads/arm-2011.09-69-arm-none-eabi-i686-pc-linux-gnu.tar.bz2
```

Afterwards, set environment variables and verify that you have the correct arm-none-eabi-gcc in your system. If you do not set environment variables for the binaries, you will have to specify the toolchain path in CMakeLists.txt before compiling.
```
root@linux:/opt/CodeSourcery$ echo PATH=\"$PATH:/opt/CodeSourcery/arm-2011.09/bin\" >> /etc/environment
root@linux:/opt/CodeSourcery$ source /etc/environment
root@linux:/opt/CodeSourcery$ arm-none-eabi-gcc --version
arm-none-eabi-gcc (Sourcery CodeBench Lite 2011.09-69) 4.6.1
Copyright (C) 2011 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## Download and install STLink flash programmer software
Create a directory named src and clone stlink software there. 
```
user@linux:~$ mkdir src
user@linux:~$ cd src
user@linux:~/src$ git clone git://github.com/texane/stlink.git
```

Go to the stlink directory and compile the software.
```
user@linux:~/src$ cd stlink
user@linux:~/src/stlink$ ./autogen.sh
user@linux:~/src/stlink$ ./configure
user@linux:~/src/stlink$ make
```

Create an stlink directory in /opt/, copy stlink executables there, and set necessary environment variables.
```
root@linux:~$ mkdir /opt/stlink
root@linux:~$ cd /opt/stlink
root@linux:/opt/stlink$ cp /home/user/src/stlink/flash/flash ./st-flash
root@linux:/opt/stlink$ cp /home/user/src/stlink/gdbserver/st-util .
root@linux:/opt/stlink$ echo PATH=\"$PATH:/opt/stlink\" >> /etc/environment
root@linux:/opt/stlink$ source /etc/environment
```

## Compile the code
First, clone this repository to your workspace.
```
user@linux:/home/user/workspace$ git clone ...
user@linux:/home/user/workspace$ cd stm32
```
If your system cannot locate arm gcc binaries by default, you have to specify the absolute path for the toolchain in CMakeLists.txt. For this, open CMakeLists.txt and modify the following lines accordingly. (# means that the line is commented out.)
```
# Default toolchain path
#set(TOOLCHAIN_PATH "/opt/CodeSourcery/arm-2011.09/bin/")
set(TOOLCHAIN_PATH "")
```

Then create a directory named bin and go to that directory.
```
user@linux:/home/user/workspace/stm32$ mkdir bin
user@linux:/home/user/workspace/stm32$ cd bin
```

Afterwards, call cmake command to generate a makefile.
```
user@linux:/home/user/workspace/stm32/bin$ cmake ..
```

For compiling the code, call the make command.
```
user@linux:/home/user/workspace/stm32/bin$ make
```

For flashing the code to an STM32F4Discovery, connect the board to computer's USB port and call the make flash command.
```
user@linux:/home/user/workspace/stm32/bin$ make flash
```

## System settings
### IP address
Currently, STM32F4Discovery has the static IP address 10.3.84.99 and expects the remote device to have an IP address 10.3.84.100. For interfacing it with your computer, go to your network settings and set static IP address 10.3.84.100 with netmask 255.255.255.0.

### Pin locations for ultrasonic sensor HC-SR04
HC-SR04 has four pins: VCC (5V), ground, echo, and trigger. You should connect Trigger to PC6 and Echo to PA0 on STM32F4Discovery.

### Pin locations for IMU sensor MPU-6050
VCC: 5V, GND: GND, SCL: PB6, SDA: PB7, ADD: GND