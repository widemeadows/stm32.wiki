## Wiring
Connect STM32F4Discovery to your PC using an Ethernet cable. The Ethernet input is located on the base board, which has multiple peripherals.

### IP Address
Currently, STM32F4Discovery has the static IP address 10.3.84.99 and expects the remote device to have an IP address 10.3.84.100. For interfacing it with your computer, go to your network settings and set static IP address 10.3.84.100 with netmask 255.255.255.0.

<img src="https://github.com/bosch-ros-pkg/stm32/blob/master/doc/stm32pinout.png" />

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

## Writing Own ROS Nodes on STM32F4Discovery
Node functions are located in apps/nodes. In order to add a node to the system, the node needs to be registered in apps/nodes.h.

``` cpp
#ifndef ASW_APPS_APPLICATION_TASKS_H_
#define ASW_APPS_APPLICATION_TASKS_H_

#include "nodes/ultrasonic_sensor/ultrasonic_sensor.h"
#include "nodes/imu_sensor/imu_sensor.h"
#include "nodes/my_node/my_node.h"

typedef struct node_descriptor {
	char name[32];
	void (*function)(void* params);

} node_decriptor;

node_decriptor nodes[] = {
		{"ultrasonic_sensor", ultrasonic_sensor},
		{"imu_sensor", imu_sensor},
		{"my_node", my_node_function},
};


#endif /* ASW_APPS_APPLICATION_TASKS_H_ */
```

For each function registered in nodes.h (i.e. ultrasonic_sensor, imu_sensor, and my_node_function), a function has to be declared and defined, which has an argument of type void*. Here is an example code for ultrasonic_sensor node function.


``` cpp
#include "ultrasonic_sensor.h"
#include "rcl.h"
#include "Node.h"
#include "Publisher.h"
#include "Subscriber.h"
#include "sensor_msgs/Range.h"
#include "HCSR04Sensor/HCSR04.h"

// Period in milliseconds
#define PUBLISH_PERIOD 300

using namespace sensor_msgs;

ros::Publisher* ultrasonic_pub;

void ultrasonicLoop()
{
    Range msg;
    msg.radiation_type = Range::ULTRASOUND;
    msg.min_range = 0.03f;
    msg.max_range = 2.0f;

    // Get distance value acquired by ultrasonic sensor in meters.
    float distance_m = HCSR04::pingMedian(5)/100.0f;

    if (distance_m > -1)
    {
        msg.range = distance_m;
        ultrasonic_pub->publish(msg);
    }
}

void ultrasonic_sensor(void* params)
{
    // Register node in the ROS system and create a publisher with ultrasound topic.
    ros::Node* n = new ros::Node("ultrasonic_sensor");
    ultrasonic_pub = new ros::Publisher;
    ultrasonic_pub->advertise<Range>(n, "ultrasound");

    // Initialize sensor.
    HCSR04::init();

    // Begin periodic loop with PUBLISH_PERIOD in milliseconds.
    spinLoop(ultrasonicLoop, PUBLISH_PERIOD);

    // Code never reaches here, deleting allocated memory is not necessary.
}
```

A node for processing ultrasonic sensor values on PC would look as follows:
``` cpp
#include "ros/ros.h"
#include "sensor_msgs/Range.h"

/**
 * This tutorial demonstrates simple receipt of messages over the ROS system.
 */
// %Tag(CALLBACK)%
void chatterCallback(const sensor_msgs::Range::ConstPtr& msg)
{
  ROS_INFO("Range: %f min_range: %f max_range: %f", msg->range, msg->min_range, msg->max_range);
}
// %EndTag(CALLBACK)%

int main(int argc, char **argv)
{
  ros::init(argc, argv, "ultrasonic_listener");
  ros::NodeHandle n;
   
  // Transport hint must be unreliable since STM32 can only communicate via UDPROS.
  ros::Subscriber sub = n.subscribe("ultrasound", 1000, chatterCallback, ros::TransportHints().unreliable());
  
  ros::spin();

  return 0;
}
```


Note: FreeRTOS requires the task to be active all the time or being terminated after it is finished executing. For this purpose, use a void loop as below if no loop is necessary in your code.

``` cpp
void voidLoop()
{

}

void ultrasonic_sensor(void* params)
{
    // Register node in the ROS system and create a publisher with ultrasound topic.
    ros::Node* n = new ros::Node("ultrasonic_sensor");
    ultrasonic_pub = new ros::Publisher;
    ultrasonic_pub->advertise<Range>(n, "ultrasound");

    // Initialize sensor.
    HCSR04::init();

    // Define periodic loop as void loop.
    spinLoop(voidLoop, 60000);

    // Code never reaches here, deleting allocated memory is not necessary.
}
```

