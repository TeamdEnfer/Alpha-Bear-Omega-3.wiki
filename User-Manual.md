# User manual 

## First time running the program
After successfully installing [Development Environment](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3?tab=readme-ov-file#development-environment), you need to source the right folder for the executing program. Make sure that you are sourcing in the `~/control/ros_ws` directory:

`~/control/ros_ws$ source /dev/setup.bash` 

After, you can `catkin_make` for updating the executables.

***

## Using the robot without a joystick

For controlling the robot with your keyboard, you need to launch this command on the raspberry Pi:

`roslaunch controls controls.launch`

If you want a map of the robot's environment, just type this command in your terminal:

`roslaunch controls rviz.launch`

## Using the robot with a joystick

`roslaunch controls controls.launch`

## Using the robot autonomously with the _LiDAR_`

If you want to send the robot command via it's 
