The assembly instructions are divided explaining each module individually and building it up at the end. If anyone doesn't need one or two modules, or want to modify one the don't used modules doesn't need to be assembled.

Link to the f3z designs https://urjc-my.sharepoint.com/:f:/g/personal/ja_delgado_2018_alumnos_urjc_es/EqFhjayDtmRFpkMhwy05RIMB0N3mYz-JqZdU03joZdeAIA?e=Yxf83d

# The chassis module
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/chassis.png)
The chassis module is made up of a box like base, its lid and two wheels that are directly attached to the N20 motor through a 3x5mm screw and 3mm nut for each wheel.

The lid is attached to the base using the three 3d printed screws, the box has three threaded holes to attach the screws.

## The chassis boards
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/boards.png)
The boards are attaches to the chassis using the previous organization.

![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/board-screw.png)
The boards are attaches to the board using a 3mm nut and 3x10mm screw (similar sizes may attach too.)

## Wiring diagram

![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/chassis-circuit.png)
This way, the spi master to output communication from ESP-32 to Alhambra II is done. We also have connected the N20 motors for the wheels and its driver. The 12v to 5v converter can have a power supply from 5-24v less voltage may work ok but it may work way too slow. if using a 3v power supply better to power the esp32 with the 3.3v pin.
If more power is needed, the N20 motors can work with 5.5-9v, more should also be ok but best read the specs of your motors. 

*Be careful, the Alhambra II needs to be powered using it's usb power supply connectors (any of the two of them). Don't power it using the vin pin as you would do in an arduino.

# The sensor module

The sensor is directly screwed to the 3d printed sensor support. 

![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/sensor-circuit.png)
* Different ml53L0x modules have different sizes, the support may need to be adjusted for other modules. 
* Different ESP-32 may have different pinout, please refer to specs before following the diagram, the important thing is that the laser communicates to the esp-32 though SDA and SCL.

# The arm module

![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/arm.png)
The arm is mounted using 7 6x15mm, 2 6x30mm screws and 8 6mm nylon nuts.

The grip or other robot end effector is attached to the robot flange with its own threaded rod, it also have an hole in the center to pass some wires or 3mm air tubes.  

## Wiring diagram

![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/arm-circuit.png)
![](https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/assembly/bradboard.png)
The arm diagram uses the same communication between the microcontroller and the ffpga, in this case the stepper motors are controlled using 2 driver a4988 modules (other stepper drivers may work fine or even better refer to their specs to wire) The steppers are powered with the same voltage that comes from the power supply, anything between 12-36v should work ok, although if you use 36v it needs to be powered independently of the converter board. 

The ms1,ms2,ms3 pins are used for the microstepping, directly connecting those to the or the microcontroller and setting it to 1 or 0 can be done to control the resolution of the movements.

# Test (Optional)

For the test some buttons are needed, we did choose the Funduino joystick board but any bunch of buttons can be used to test the robot. As long as the buttons are connected to the ESP-32 the same or similar code can work.  

If anything doesn't works properly, using the 8 LEDs with the 8 bit code can be useful to debug the problem.

##Time to code up!

Now, if everything is working fine is time to start creating and testing some robot programming!