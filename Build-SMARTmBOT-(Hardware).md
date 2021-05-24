## Introduction
In this page, we introduce how to build the SMARTmboT platform. 
Please see this video to easily follow the details of assembly for the SMARTmBOT platform:

[![SMARTmBOT Assembly](https://yt-embed.herokuapp.com/embed?v=hEa0x9cL72s)](https://youtu.be/hEa0x9cL72s "SMARTmBOT Assembly")



## Contents

The contents are as follows:

1. [3D Printing Parts](https://github.com/SMARTlab-Purdue/SMARTmBOT/wiki/2.-Build-SMARTmBOT-(Hardware)#1-3d-printing-parts)

2. [Solder the PCB Layers](https://github.com/SMARTlab-Purdue/SMARTmBOT/wiki/2.-Build-SMARTmBOT-(Hardware)#2-solder-the-pcb-layers)

3. [Assembly](https://github.com/SMARTlab-Purdue/SMARTmBOT/wiki/2.-Build-SMARTmBOT-(Hardware)#3-assembly)




### 1. 3D Printing Parts

3D-print the following STL files.

Base:

* [Battery Holder](https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/master/Hardware_design/3D%20printing%20Parts/main_case.STL)
* [Motor Housing](https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/master/Hardware_design/3D%20printing%20Parts/motor_holder.STL)
* [Wheel Holder](https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/master/Hardware_design/3D%20printing%20Parts/wheel_holder_x2.STL)
* [Pi Camera Mount](https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/master/Hardware_design/3D%20printing%20Parts/pi_cam_holder.STL)

Case:

* [Customizable Outer Case](https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/master/Hardware_design/3D%20printing%20Parts/outside_case.STL)

### 2. Solder the PCB Layers
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/all_parts.jpg" width="600">

Please see this video to easily follow the details of soldering PCBs of the SMARTmBOT platform: https://youtu.be/hEa0x9cL72s


### First Layer
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/1st_layer.PNG" width="450">


Parts required:
* 2 rpr-220 optical sensors
* 2 68k ohm resistors
* 2 200 ohm resistors
* 1 L293D motor driver
* 1 MCP3008 SPI-ADC driver
* 3 2-pin female JST connectors
* 1 12-pin FFC cable connector
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/1st_parts.jpg" width="450">

Steps:

1. Place and solder the drivers in their respective positions and orientations.
2. Place and solder the JST connectors.
3. Place and solder the resistors.
4. Place and solder the optical sensors. Be aware of the correct orientation.
5. Flip the PCB and place and solder the FFC connector.

### Second Layer
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/2nd_layer.PNG" width="450">

Parts required:
* 8 90-degree, 6-pin female pin headers
* 1 40-pin female pin headers
* 2 20-pin female pin headers
* 1 12-pin FFC cable connector
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/2nd_parts.jpg" width="450">


1. Place and solder the 6-pin headers. The pin headers should be pointing outwards.
2. Place and solder the 40-pin header at the center of the board.
3. Place and solder each of the 20-pin headers at both ends.
4. Place and solder the FFC connector.

### (optional) Third Layer 
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/3rd_layer.PNG" width="450">

Parts required:
* 4 5050 LEDs
* 2 20-pin male pin headers
* 3 100 ohm resistors
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/media/wiki/3rd_parts.jpg" width="450">


1. Place and solder the LEDs. Be aware of the correct orientation, for not all 4 have the same orientation.
2. Place and solder the 100 ohm resistors
3. Place and solder each of the 20-pin headers at both ends. 

### 3. Assembly
<img src="https://github.com/SMARTlab-Purdue/SMARTmBOT/blob/main/Hardware_design/SMARTmBOT_assemble.gif" width="450">

Parts required:
* 1 FFC cable
* 3 JST male cables
* 8 5mm spacers
* 4 10mm spacers
* 1 Portable charger
* 2 DC motors
* 8 VL53L0X time-of-flight sensors
* 1 RaspberryPi 4B
* 20 M3 bolts and nuts

1. Attach JST male cables to each of the motors and the power source for the motors.
2. Place the portable charger in the battery holder.
3. Place the motors in the motor housing and attach the motor housing to the battery holder. 
4. Add wheels to the motors and wheel holders. Attach the wheel holders to the battery holder.
5. Add 5mm spacers to the battery holder. Secure the 1st layer PCB on the spacers.
6. Add 10mm spacers to the 2nd layer PCB.
7. Secure the 2nd layer PCB on the top of the battery holder, aligning the PCB's square holes to the battery holder. 
8. Connect the 1st and 2nd layers using the FFC cable.
9. Insert the time-of-flight sensors to the pin headers
10. Mount the RaspberryPi to the 40-pin header
11. Add 4mm spacers to the 3rd layer PCB.
12. Connect the 3rd layer to the 2nd layer using the pin headers. Be aware of the GPIO pin alignments.
13. Secure the outer case to the robot using the spacers on the 3rd layer.