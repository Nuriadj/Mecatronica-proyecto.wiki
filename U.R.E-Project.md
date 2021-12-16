# Development
## Hardware
### Electronic Devices
#### FPGA Alhambra II
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/fpga.png" width="300">  
  
Characteristics:  
* Open hardware
* Compatible with Icestudio
* Same pins as Arduino Uno
* 20 pins Input/Output 3.3V  
  
Controls the movements of motors of the robotic arm.  
#### Esp 32
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/esp32.png" width="200">  
   
Characteristics:  
* Wireless connectivity (Wi-Fi and Bluetooth).
* 34 x programmable GPIOs  
  
It will recibe comands from the joystick and will translate into instructions for the fpga.  
#### Fundino Joystick
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/joystick.png" width="300">  
   
Characterisitcs:  
* 2 Axis in the joystick
* 4 large buttons
* 2 small buttons  
  
With the joystick we can give orders to the arm.
### Components
#### Laser
#### Chassis
Initialy we contemplate the option of make a robot with four wheels.  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/chasis_aabajo.png" width="800"> 
   
  
But we realize that we can make it easier if instead four wheels we use two, we don't really need necesary four wheels it to make stable. Also it will be more eficient if we use only two, we will consum half and will be easier to make the control for two wheels rather than four.  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/abajo_chasis_v2.png" width="800">  
   
  
It will have two levels. The lower level contains al the electronic devices. In the upper one holds the arm.  
  
So we have to decide how to join both levels. We design some options:  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/opcion_union_chasis.png" width="400">  
  
  
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/opcion_union_chasis2.png" width="400">  
  
  
But finally we opted for the following design:  

## Software
# Final Result