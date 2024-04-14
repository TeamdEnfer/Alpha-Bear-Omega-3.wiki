# Code Structure
This is where all the programation informations will be.

## ROS
Using ROS in a robotics project gives access to a vast amount of tools and packages which facilitates programming complex robots. It uses a publisher-subscriber model, which allows programs to be written in different languages (C++ or Python) and still be able to exchange data easily. Data is shared between programs through the use of "topics", which could be described as information boxes. A program typically will form a "node", which can subscribe and/or publish to a topic.
To work with this project, it would be strongly advisable to be familiar with the ROS ecosystem, and to at the very least follow the official tutorials https://wiki.ros.org/ROS/Tutorials.

Once the setup is done, the project is built using >catkin_make< at the root of the workspace, in this case >/Alpha-Bear-Omega/control/ros_ws<

