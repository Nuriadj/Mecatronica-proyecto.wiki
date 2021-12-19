<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/Wiki/MeArm.gif">  
<br/><br/><br/>
We want our design to be as complete as posible so we thought that implement a robotic arm on it would make it able to do more kind of tasks. It would expand the amount of aplications this robot can be programmed to do.  Also we had in mind that this arm has to be really simple so it could be an appropiate way of iniciating in the world of robotics arms.  
<br/><br/>
  
With all this in mind, we decide to design our robotic arm basing on the desing of the project MeArm. Which structure is simple to design, having only two degrees of freedom. Also we learn about it in [class](https://github.com/myTeachingURJC/Mecatronica/wiki/S3:-Estructuras-mec%C3%A1nicas-(II)) and the teacher provide us a version in freecad that allow us to have a deeper look into this arm.

But we made some changes to this design to make it more complete.
* Our robot would have three degrees of freedom, which is the normal number of degrees in small arms.  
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

Here we leave you the .stl file so you can have a look on it.

## Assembly
Now that we have a finale version, let's explain how to assemble the arm once you have printed it.

**Step 1**

Fit the left nema into the base and fasten it to the base with screws.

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
  
We started designing an optimized parallel gripper:  
  
  
Then two make an other example of gripper for other applicaton, we designed a paletizer gripper:  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/paletizadora.png" width="800">