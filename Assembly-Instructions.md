The assembly instructions are divided explaining each module individually and building it up at the end. If anyone doesn't need one or two modules, or want to modify one the don't used modules doesn't need to be assembled.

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

# Test

##Time to code up!