# Code Structure
In this project, we use [CHAMP](https://github.com/chvmp/champ) for our kinematics and controlers. The implementation of CHAMP is done with ROS_control packages, most notably with a hardware interface which takes and interpret commands from the controler before sending them to the microcontroller. Feedback is then sent back to the hardware interface, and is interpreted before being sent to CHAMP's state estimator.

## ROS
Using ROS in a robotics project gives access to a vast amount of tools and packages which facilitates programming complex robots. It uses a publisher-subscriber model, which allows programs to be written in different languages (C++ or Python) and still be able to exchange data easily. Data is shared between programs through the use of "topics", which could be described as information boxes. A program typically will form a "node", which can subscribe and/or publish to a topic.
To work with this project, it would be strongly advisable to be familiar with the ROS ecosystem, and to at the very least follow the [official tutorials](https://wiki.ros.org/ROS/Tutorials).

## CHAMP
CHAMP packages take care of the kinematics and controlers, and are meant to be mostly left alone once built, but one important modification must be done if the project is built on the hardware suggested in the BOM. In `/champ/champ_base/src/quadruped_controller.cpp`, line 42: 

>double loop_rate = 200.0;

This is the rate at which CHAMP sends new commands to the hardware interface, and therefore to the microcontrolers. Since this project uses Arduino by default, serial communication and processor clock speed becomes a problem very fast when trying to control twelve servos simultaneously while reading sensors and sending feedback, which is the reason why motors are actuated from an Arduino, and sensors/feedback is handled from another. However, 200Hz is still too fast, and we recommend tuning this down to 25Hz, unless using better microcontrollers such as an ESP32.

## Hardware interface
After CHAMP does its magic, it outputs a command for every motor on the `/joint_group_position_controller/command` topic, and expects a feedback on the `joint_states` topic. Before relaying the command to microcontroler, the data on the topic must be copied on a lightweight message, and the command must be modified to take into account the gear ratios of the robot. This is done through the hardware interface, located in `/controls/src/hardware_interface.cpp`. The goal of the hardware interface is manage, interpret and direct information between the controlers, sensors, and motors. When CHAMP produces a new set of commands, the hardware interface take the command from the `/joint_group_position_controller/command` topic and modifies it through the `Bear::write` method before sending it to the motors' microcontroller through the `Command` topic. Similarly, when the the sensors microcontroller publishes a new set of readings on the `Feedback` topic, this message is treated with the Bear::IMU method and is published to the `joint_states` topic
The hardware interface's loop is run by default at 100Hz. This is set in the constructor, and should not be set below this value but could be set to a higher value if needed.

## Microcontrollers
Microcontroller performance is the bottleneck of this projet, and is the reason why there are two of them. The first one, a Arduino Mega, controls the servo motors by monitoring the `Command` topic. Every new set of command on this topic will trigger an interupt that will assign the command's values to each of the 12 servos with the use of the servo.h library. 
The second microcontroller polls a BNO055 for gyro and accelerometer data at a rate of 50Hz, and publishes the feedback to the topic `Feedback` in a controls::BNO custom message.
The arduinos are able to fetch data from topic with serial communication by using the rosserial communication protocol. By extension, this means that it can uses standard ROS messages such as Float64Multiarrays, however those tend to be too heavy for high speed control loops on underperforming micontroller, hence why we have custom ROS messages for commands (controls::servo_cmd) and for feedback (controls::BNO). Should there be a need to rebuild the ros_lib containing those custom messages, you must first delete the current ros_lib, then use the following command:

`rosrun rosserial_arduino make_libraries.py {absolute/path/to/lib} controls`

## Gait configuration
While we have arrived to a certain configuration for our quadruped's gait, it will very likely be necessary to fine tune at least one or two parameters for your own robot. In `/alphabear_config/config/gait` the file `gait.yaml` contains the parameters to tune the gait of the robot. Every parameter is explained on [CHAMP's github](https://github.com/chvmp/champ?tab=readme-ov-file#4-tuning-gait-parameters). Don't forget to `catkin_make` between every change made there.