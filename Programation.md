# Code Structure
In this project, we use [CHAMP](https://github.com/chvmp/champ) for our kinematics and controlers. The implementation of CHAMP is done with ROS_control packages, most notably with a hardware interface which takes and interpret commands from the controler before sending them to the microcontroller. Feedback is then sent back to the hardware interface, and is interpreted before being sent to CHAMP's state estimator.

## ROS
Using ROS in a robotics project gives access to a vast amount of tools and packages which facilitates programming complex robots. It uses a publisher-subscriber model, which allows programs to be written in different languages (C++ or Python) and still be able to exchange data easily. Data is shared between programs through the use of "topics", which could be described as information boxes. A program typically will form a "node", which can subscribe and/or publish to a topic.
To work with this project, it would be strongly advisable to be familiar with the ROS ecosystem, and to at the very least follow the [official tutorials](https://wiki.ros.org/ROS/Tutorials).


