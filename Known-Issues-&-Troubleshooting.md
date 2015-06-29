## Green LED
The green LED (LD4) must always be blinking. If not, it means that the system has crashed for some reason. Restart STM32F4Discovery in this case.

## Publisher Update
A publisher on PC should be able to send messages to STMF4Discovery even if it is started after STM32F4Discovery is initialized since a publisher would normally send a publisher update XMLRPC request to notify STM32F4Discovery. In case no publisher update is sent, as described <a href="http://answers.ros.org/question/10171/ros-msgs-not-received-if-publisher-starts-after-subscriber">here</a>, you should try to restart the PC publisher and then restart STM32F4Discovery. It is so far unknown if the issue is related to ROS communication or the STM32 software.