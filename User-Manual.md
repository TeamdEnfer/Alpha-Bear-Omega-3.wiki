## First time running the program
After successfully installing [Development Environment](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3?tab=readme-ov-file#development-environment) and [Robot Environment](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3?tab=readme-ov-file#robot-environment), you need to source the right folder for the executing program. Make sure that you are sourcing in the `~/control/ros_ws` directory.
```bash
source /dev/setup.bash
```
Each time that you change the terminal, you need to resource with this line. This is not optional, because the current terminal need to have access to the `ros_ws` files. 

After, you can `catkin_make` for updating the executables. Stay in the `~/control/ros_ws` directory while launching the executables. 
If you modified files, you need to `catkin_make` before using the executables. This will upload the modification to the current files. 

***

## Using the robot without a joystick

For controlling the robot with your keyboard, you need to launch this command on the raspberry Pi:

```bash
roslaunch controls controls.launch
```
This launch all the useful files on the Pi. You can see what file are used for making the robot walk here: [Control_pi launch file](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/fe66e66c5eeaaf14bd9ed78468808a17d75cbc82/control/ros_ws/src/controls/launch/controls_pi.launch)

If you want a map of the robot's environment, you can launch the RViz file. The RViz is a _package_ used for visualizing the robot in 3-D maps. On the other hand, in this case, the _LiDAR_ can only do 2-D map. 

```bash
roslaunch controls rviz.launch
```
![434634661_808600541140367_9163146959725650307_n](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/assets/95887260/8c1532e9-4ca5-4c74-80b3-503a5ec139f3)


## Using the robot with a joystick
If you want to use a joystick, like a PS3 or a XBOX controller, just add the value of the joystick argument at true. 

```bash
roslaunch controls rviz.launch joystick:=true
```

You can change the controller type on the GUI. The robot can be controlled by a PS3 or XBOX joystick. 

## Using the robot autonomously with the _LiDAR_
The launching process is the same as the [Using the robot without a joystick](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/wiki/User-Manual#using-the-robot-without-a-joystick), but you need to launch the RViz map. 

You can send navigation goal with the _2D Nav Goal_. The robot is now in its autonomous state, and it will go on until the goal is reached. If there is any obstacle in its way, it will recalculate its trajectory, until it finds a way out. The commands from the map overrule the commands from the teleop. 

### Changing the _LiDAR_ 
In this project, we used a RPlidar from Slamtec. _CHAMP_ already have a couple of pre-configured ROS packages for differents _LiDARs_. If you use a different one, please change the argument value in the controls_pi.launch file. Here is the value you need to change depending on your _LiDAR_: [_CHAMP_ pre-configured lidar](https://github.com/chvmp/champ/wiki/Hardware-Integration#5-light-detection-and-ranging-sensor-lidar).

The line you need to change is here: [Control_pi launch file](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/fe66e66c5eeaaf14bd9ed78468808a17d75cbc82/control/ros_ws/src/controls/launch/controls_pi.launch#L14)

```bash
<arg name="laser" value="#### your lidar value ###"/>
```

## Using the GUI

> N.B. As of the project's deadline, the GUI is exclusively used for fine control over an individual motor.  

To launch the GUI when launching the main program, set the argument `show_GUI` to `true`:

```bash
roslaunch controls controls.launch show_GUI:=true
```

### Before using the GUI

> ***IMPORTANT!*** BEFORE using the GUI, you should do `rostopic echo /Command` when all servos are at their "zero-ing" position, and you should log the results. These are the angle commands sent by CHAMP and they will be used when modifying the zero-ing positions' values.

### Features

In the GUI, you can specify a command in angle (deg) to a servomotor. The commands can be specified using either the sliders or the entry boxes. In order to be able to send a command to a motor, you need to:  

1) Toggle the 'Controller' button to `Manual`;
> The control panel is disabled if it's set to `CHAMP`
2) Select a leg with the selection (combo) box;
> In order for the selection to take place, you **must** click the `Change Leg` button

### Release `v1.0` notes

> The `set zero` buttons do essentially nothing; they currently just re-send the latest command.
> The GUI version released in `main` is `v1.0`; `v1.1` was in development at some point, but the changes were lost in an unfortunate `git merge` incident. Oops!

### A note on modifying zero-ing positions

> ***IMPORTANT!*** The GUI does NOT alter the servos' zero-ing position.  

When a servo is "calibrated", the angle should be logged. To modify the actual zero-ong position, modify the appropriate value by changing the offset to `CHAMP_angle_cmd - GUI_angle`, using the commands previously logged. The sign of the offset SHOULD be correct; if not, then experiment a bit 😄.
