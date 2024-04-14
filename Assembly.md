# 1 Alpha-bear's Assembly wiki page
This is where you'll find all the assembly informations.
## 1.1 Overview
Our Robot is made of different parts. All of witch are made with an intent. 

The cad files are integrated to this repository but there are some images down bellow to give a optimal documentation.

[**THE FINAL CAD ASSEMBLY LINK**](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/main/CAD/0_0_3_Final/0_2_ASSEMBLY_complet_3.SLDASM)

There are:
1. 4 legs
2. A body/torso
3. 12 Servo motors
4. Electronics components
5. External power-supply


## 1.2 Leg assembly
The leg is composed of 3 main 3d printed parts:
1. The Shoulder
2. The Femur
3. The Tibia

An important step before putting the legs on the body is to calibrate them using the calibration program on a computer and an Arduino Mega. (Arduino Mega for 12 pwm pins)


### 1.2.1 Shoulder
There are 4 shoulders on the robot. They are all similar/symmetric but the servo mount point for the shoulder joint are mirrored from front to back.
You can see the differences right bellow.

![Left Front Shoulder](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/main/docs/images/Front_left_Shoulder.png) 
![Left Rear Shoulder](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/main/docs/images/Rear_left_Soulder.png)

 *Left Front Shoulder*         --------    *Left Rear Shoulder*
 
First thing is to mount the servo motors on the shoulder with 6-32 bolts and nuts. It should look like this.

![Right Front Shoulder servo assembly]()-----------------<

Then add the tibia coupler

### 1.2.2 Femur and Tibia

The Femur and the tibia are parts that need to be assembled together. 

![Right Femur](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/main/docs/CAD_pictures/Femur_main_part.png)
![Right Tibia](https://github.com/TeamdEnfer/Alpha-Bear-Omega-3/blob/main/docs/CAD_pictures/tibia.png)

Right Femur ------------ Right Tibia

-In the femur printed part, insert the 4 bearings like this:

![Femur bearings]()-----------------<

-Then insert the pulley in the tibia while aligning the set screws.
-Add the pin clamp and screw it in the tibia with 6-32 screws.

![Femur Tibia joint]()-----------------<

-Add the belt and insert the tibia pin while aligning the pulley and clamp hole with the bearings. You now need to fasten the pulley's set screws and the clamp on the pin.


-Add the top pulley while inserting the belt and the pin while aligning it with the shoulder mount point and the installed bearings. You need to fasten the top pulley's set screws.
![Shoulder Femur joint]()-----------------<

-Finally, install the belt tensioner to the assembly.
![Femur tensionner]()-----------------<

The assembly at this point should look like this, where the tibia motor coupler is installed to the servo but not fastened to the top pin.


### 1.2.3 Calibration
After a leg is assembled and before it's servos are connected to the part,




## 1.3 Electric
Electric should be assembled as the electrical plan show. be sure to verify that the cable you use has a sufficient current capacity­. 8V wires where all the current for servos goes through should be at least an 14 awg. Any DC-DC converter that respect voltage and power given on the plan will be good. For connection we used wago and dupont connector. 















