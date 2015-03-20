# Several Approaches for Porting ROS on Embedded Systems

|                       |    rosc   |  rosserial |
------------------------|-----------|-------------
|ROS Version            |    1.0    |     1.0    |
|Platforms              |Linux      |     Embedded Linux, Arduino, XBee    |
|Code language          |C          |     C++   |
|Messages sent via      |Ethernet(TCP/IP)|     Serial Communication (UART)   |
|Interaction with master|Direct interaction using XMLRPC|     Messages are sent to/received from a server on the host PC that interacts with master    |
|HW OS Abstraction      |Not yet          |Yes (although very primitive)   |
|How to build           |Catkin|Using Arduino IDE or self-created makefile for the platform    |
|Documentation          |Missing documentation about how to build/how to run nodes. No comments in the source code, functions are not self-explanatory|    Arduino and AVR version are well-documented. Lots of comments in the source code, functions/classes are self-explanatory    |
|Development Status     |Alpha release, official release ongoing|   ?   |

## Rosc
- a dependency-free ROS 1.0 client implementation in C.
- catkin is required to build.
- aims to support embedded systems.
- supports subscribers and publishers.
- sends messages using ethernet.
- uses xmlrpc.
- Linux required or code needs to be ported to FreeRTOS.

See https://github.com/synapticon/rosc.

## Rosserial
- allows electronics to talk directly to the rest of the ROS system.
- they can use topics, services, and the logging features of ROS.
- sends messages using the serial connection.
- one node on the embedded system.
- a client application that forwards the messages from the embedded system to the rest of the ROS.

See https://github.com/ros-drivers/rosserial and http://wiki.ros.org/rosserial_arduino/Tutorials.
## uROSnode
uROSnode is a middleware targeted to embedded systems which need to communicate with ROS, in a lightweight and fast way. It is developed in pure ANSI C, which makes it easily portable and optimizable by almost all the embedded system compilers. See: https://github.com/openrobots-dev/uROSnode.
## ROS Embedded NuttX
Prototype of ROS 2.0 for embedded systems using NuttX, Tinq, and the boards STM32F4Discovery and STM3240GEval. 

See https://github.com/ros2/ros2_embedded_nuttx.

|              Layers             |
----------------------------------
|           application           |
|               rcl               |
|            DDS (Tinq)           |
|          RTOS (NuttX)           |
|        Hardware (STM32F4)       |

### Meeting with Victor Mayoral Vilchez
Victor implemented a ROS 2.0 prototype for embedded systems that consists of the following layers:
- Hardware (STM32F4Discovery or STM3240GEval).
- Real-time OS (NuttX) that is a POSIX-compliant API, therefore it supports threading mechanisms.
- DDS implementation, which is called Tinq. More on this: https://github.com/brunodebus/tinq-core. And porting into NuttX: https://github.com/brunodebus/tinq-core/issues/7.
- RCL, i.e. ROS Client Library. This library declares classes and methods as in the ROS 2.0 C++ so that ROS developers can write the same code for the embedded device without any need of modification. The purpose of this library is a minimal bastraction of the DDS layer, i.e. developers only have to use RCL routines without having to know the internal details of DDS.
- ROS 2.0 applications. Currently, there are several example applications, which have only one node running in the system.

Victor basically ported Tinq into NuttX by implementing UDP buffering/queuing/select. A real-time evaluation has not been done, however. The RCL is also not implemented completely, the current code should rather be considered as a prototype. It seems to be possible, though, to use the original roscpp (ROS 2.0) that Dirk Thomas has introduced recently, since the RCL is based on DDS. In Victor's project, there are example applications such as ROSIMU subscriber and publisher that are able to pass acceleration messages between two STM32 boards or between a PC and an STM32 board. 

As Morgan Quigley had already mentioned, Victor told us that the most recent version of NuttX implements UDP Queuing. Apparently, one has to deal with both this sort of UDP queuing and Victor's implementation in order to make sure that transferring messages satistfies the specified real-time requirements. According to Victor, the current ROS 2.0 Embedded NuttX is able to send/receive data in real-time with a rate of 70 Hz. Also, since NuttX is a real-time OS, satisfying real-time conditions for internal tasks, which do not use the network (e.g. 1 ms tasks), should be easy to realize, which of course depends on the processor.

We also asked Victor why he chose NuttX but not FreeRTOS. He told us that the DDS implementation relies on POSIX threading & synchronization mechanisms. See the discussion on https://github.com/brunodebus/tinq-core/issues/7. A DDS implementation on FreeRTOS should still be possible, though.

# Data Distribution Layer (DDS)
The goal of DDS is to facilitate the efficient distribution of data in a distributed system, i.e. DDS creates a global data space that any participant can read and write efficiently.

DDS realizes the data distribution using the publish-subscribe system that is composed of processes, each running in a separate address space possibly on different computers. Each of these processes are referred to as a participant, which may simultaneously publish and subscribe to information.
## Tinq
Tinq is a free DDS implementation and is completely based on the Qeo publish/subcribe framework produced by Technicolor. See https://github.com/brunodebus/tinq-core.

Tinq normally requires a Linux platform. For the discussion of porting Tinq into NuttX: https://github.com/brunodebus/tinq-core/issues/7.