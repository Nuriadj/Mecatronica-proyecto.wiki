Welcome to the Universal Robotic Education project for the subject of Mechatronic.
We are Jhon Alejandro Delgado and Nuria Díaz students of an egineer in software robotics from the Rey Juan Carlos university.

Here we are going to document all the development of our robot. 

We have created a teleoperate robot whose movement can be controlled by external commands. It also has an arm that will allow it to do pick and place operations, this arm is controlled by a joystick.

# Development
## Hardware
### Electronic Devices
#### FPGA Alhambra II
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/fpga.png)  
Characteristics:  
* Open hardware
* Compatible with Icestudio
* Same pins as Arduino Uno
* 20 pins Input/Output 3.3V  
  
Controls the movements of motors of the robotic arm.  
#### Esp 32
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/esp32.png)  
Characteristics:  
* Wireless connectivity (Wi-Fi and Bluetooth).
* 34 x programmable GPIOs  
  
It will recibe comands from the joystick and will translate into instructions for the fpga.  
#### Fundino Joystick
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/joystick.png)  
Characterisitcs:  
* 2 Axis in the joystick
* 4 large buttons
* 2 small buttons  
  
With the joystick we can give orders to the arm.
### Components
#### MeArm
We design our robotic arm basing on the desing of the project MeArm. It has three degrees of freedom, controlled by the joystick. 
For the movement we use Nema motors.
The design of this component passed through multiple versions until we get the final one.

Version 1:
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v1.png)

- First version with all the arm components complete in 3D design.

Version 2:
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v2.png)

- Changes to make some of the pieces to make them lighter.

Version 3:
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v3.png)

- Better design for the center piece of the arm.

Version 4:
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/my_arm_v4.png)

- Making pipes along the arm to put through them the wires that are needed for the gripper.

Final one:
#### Laser
#### Chassis
Initialy we contemplate the option of make a robot with four wheels.  
  
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/chasis_aabajo.png)  
  
But we realize that we can make it easier if instead four wheels we use two, we don't really need necesary four wheels it to make stable. Also it will be more eficient if we use only two, we will consum half and will be easier to make the control for two wheels rather than four.  
  
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/abajo_chasis_v2.png)  
  
It will have two levels. The lower level contains al the electronic devices. In the upper one holds the arm.  
So we have to decide how to join both levels. We design some options:  
  
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/opcion_union_chasis.png)  
  
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/opcion_union_chasis2.png)  
  
But finally we opted for the following design:  

## Software
# Final Result