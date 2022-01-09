#MeArm

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/Wiki/MeArm.gif">  
<br/><br/><br/>
We want our design to be as complete as posible so we thought that implement a robotic arm on it would make it able to do more kind of tasks. It would expand the amount of aplications this robot can be programmed to do.  Also we had in mind that this arm has to be really simple so it could be an appropiate way of iniciating in the world of robotics arms.  
<br/><br/>
  
With all this in mind, we decide to design our robotic arm basing on the desing of the project MeArm. Which structure is simple to design, having only two degrees of freedom. Also we learn about it in [class](https://github.com/myTeachingURJC/Mecatronica/wiki/S3:-Estructuras-mec%C3%A1nicas-(II)) and the teacher provide us a version in freecad that allow us to have a deeper look into this arm.

But we made some changes to this design to make it more complete.
* Our robot would have two degrees of freedom, which is a good number of degrees in an arm of this dimensions.  
* Also we would design our own grippers, more robust and efficients.  
* And last but not least, the hole arm can be controlled by a joystick so we give the chance to the user to teleoperate the arm or programm it!.

The movement of the arm is done by three Nemas motors. This are steppers motors that allow more precise movements and gives to the arm a more robust behaviour.   
  
# Arm 3D Design  
The design of this arm passed through multiple versions until we get the final one. Let's check some of this versions: 
   
1 Version:  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v1.png" width="800">   
   
   
- First version with all the arm components complete in 3D design.
<br>

2 Version:  
   
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v2.png" width="800">   
   
   
- Changes to make some of the pieces to make them lighter.   
<br>

3 Version:  
 
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v3.png" width="800">   
   
   
- Better design for the center piece of the arm.   
<br>

4 Version:  
 
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v4.png" width="800">   
   
   
- Making pipes along the arm to put through them the wires that are needed for the gripper.   
<br>

Final one:   
   
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/final_mearm.png" width="800">   
   
   
- We made a base for the arm.   
- Change somethings to make the 3D printing easier. For example the part which connect the left nema to the arm was modified to make it smaller.
- We also edited the base to make an easy way to mount the arm on the chassis.

Here we leave you the [MeArm.stl](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/Designs/Components/MeArm/MeArm.stl) file so you can have a look on it.

## Assembly
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/despiece_arm.png" width="800">  

Now that we have a finale version, let's explain how to assemble the arm once you have printed it.

**Step 1**

Need:
* Nema motor
* Arm base
* 4 Screws of

Fit the left nema into the base and fasten it to the base with screws.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_1_exp.png" width="800">


**Step 2**

Need:
* Stick number 1 (Center stick).

Fit into the Nema the front center stick.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_2_exp.png" width="500">

**Step 3**

Need:
* Nema motor
* Stick number 6 (Right motor stick).
* 4 Screws of

Fit the right motor stick to the Nema through the base. And screw the base to the nema, as you can see in the below pictures.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_3_exp.png" width="500">
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_3_1_exp.png" width="600">

**Step 4**

Need:
* Stick number 2 (Left stick).
* 1 Screw of
* 1 Nut of

Join the new component by means of the screw mentioned in part Need.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_4_exp.png" width="500">

**Step 5**

Need:

* Stick number 3 (Triangle stick).
* 2 Screws of
* 2 Nuts of

Join the stick with the shape of a triangle to the center stick and the left stick needed in the step 4 as you can see below.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_5_exp.png" width="500">

**Step 6**

Need:

* Stick number 4 (Large center stick).
* 1 Screw
* 1 Nut

Set the large center stick between the two tiny arms of the center stick. Swcrew all with ____.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_6_exp.png" width="500">

**Step 7**

Need:

* Stick number 5 (Left top stick).
* 1 Screw of
* 1 Nut of

Screw the new component to the arm. Make sure it is positioned in the inner part of the triangle stick, same as the center stick is joined to the triangle stick.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_7_exp.png" width="500">

**Step 8**

Need:

* Stick number 7 (Right stick).
* 2 Screws of
* 2 Nuts of

Attach the last missing component.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_arm_8_exp.png" width="500">   
   
   

**Final Result**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/final_result.png" width="800">

<br/><br/><br/>
# Gripper 3D Design  
  
For the gripper we start making a really simple version of a parallel one. The reason of this is that our teacher, [Obijuan](https://github.com/Obijuan) taught us about [them](https://github.com/myTeachingURJC/Mecatronica/wiki/S3:-Estructuras-mec%C3%A1nicas-(II)), so before doing our owns we tried to replicate the one we saw in class.  
   
This was the first version:  
 
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/pinza-v1.png" width="800">  
<br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/v1_pinza.gif" height="450">  
  
It didn't turn out as well as we want. It had some errors:  
- The union between the finger and the gear wasn't parallel.  
- That union doesn't have to exist, it must be a unique pieze with the fingers.  
- The part of the finger that joins with the union pieze was too thin so it ended up breaking.  
- The gripper wasn't parallel!  
<br>
  
We were able to make a best one:  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/pinza-v2.png" width="800">  
<br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/Wiki/v2_pinza.gif" height="450"> 
<br>
As you can see it didn't open perfectly parallel but we were happy with the result. And more important now we were prepared to design our own grippers. 

[Parallel_gripper.stl](https://github.com/Nuriadj/Mecatronica-proyecto/tree/main/Designs/Components/pinza/pinza%20stl)
  
We started designing an optimized parallel gripper which ends in this design:  
<br><br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/pinza_paralela_final.png" width="800">  
<br><br>

Then two make an other example of gripper for other applicaton, we designed a paletizer gripper:  
<br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/paletizadora.png" width="800">

[paletizer_griper.stl](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/Designs/Components/pinza_pallet/pinza_pallet.stl)

## Assembly
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/despiece_gripper_exp.png" width="400">

Let's assemble the paletizer gripper.

**Step 1**

Need:

* Gripper base.
* Left gear.
* Right gear.
* Servo actuator arm.
* 1 Screw of 5mm and Ø 4mm 
* 1 Screw of 
* 1 Nut of

Fit the join actuator arm into the left gear. Screw the right gear into the gripper base, as you can see in the image (the screw is represented as the cylinder you can see).

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_pinza_1_exp.png" width="500">



**Step 2**

Need:

Screw the actuator arm we joined in the last step to the motor. Fix the motor to the base as you can see below.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_pinza_2_exp.png" width="500">

**Step 3**

Need:

* Flange pieze.
* 2 Screws of
* 2 Nuts of

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/explain_assemble_meArm/montaje_pinza_3_exp.png" width="500">

**Final Result**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/pinza_final.png" width="700">

# Hardware

For the arm we had differents components that make posible the movement of this component. Let's check each one:

**Nema**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/nema.jpeg">

<br>

We use exactly two Nema 17 motors for the movement of the arm. This are motors step by step which provides a high precision and robustness, which was one of the reasons to use them. Other reason was that we already had three of them so we don't have to expend money in motors for the arm.

|Characteristics | |
|--------|-------|
|Weight | 350 gr |
|Steps per lap | 200 |
|Step angle | 1.8º |

<br><br>
**Micro Servo MG90S**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/micro_servo.jpg" width= 200>

Is in charge of moving the paletizer gripper to open and close it.

|Characteristics | |
|--------|-------|
|Weight | 13.4 gr |
|Power supply | 4.8-6V DC |
|Velocity with 4.8V | 0.1sec - 60º |
|Velocity with 6V | 0.08sec - 60º |

<br><br>
**Joystick**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/joystick.jpeg">

This component will allow us to be able to control the robot movements.

|Characteristics |
|--------|
|2-Axis joystick |
|4 large buttons |
|2 small buttons |
|Bluetooth |
|I2C interface |
|Power sitch to switch between 3.3 and 5V|

<br><br>
**Fpga**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/fpga.png" width=200>

|Characteristics|
|----------------|
|Open hardware|
|Same pins as Arduino Uno|
|Compatible with Icestudio|
|20 Input pins|
|8 LED|
|2 Buttons of general propouse|

<br><br>
**Esp 32**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/esp32.png" width=200>

|Characteristics|
|----------------|
|Wi-FI / Bluetooth|
|34 GPIO |
| I2C|
|SPI|

# Software

# Final Result

Finally here is our MeArm! After struggleing with the design, the components and the software we have complete the arm.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/robot_images/brazo_completo.JPG" width="500">
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/robot_images/brazo_completo2.JPG" width="500">
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/robot_images/pinza.JPG" width="400">
<br><br>
video of the result:

As you can see in the video it's behaviour is not the best and has some errors. Anyway we were able to get a final complete result it which we learn so much.

**Future Corrections**

We have finish the development of our arm but we know it is not perfect. Here we leave you some aspects we should improve in the future:

* Make bigger the tubes from the left side of the ar to truely hold the wires.
* Ther arm has some difficulties to get up with only its own weight.
* Finish the parallel gripper.
*