
The idea of the main project is to design and create a robot that is easy to build and to code, but there is no complex coding just a test code because the idea is to create a platform for others to try some robotics programming. 

# The SPI Communication

The communication between the microcontroller (ESP-32) and the ffpga (Alhambra-II) was done with SPI. The idea was to use the microcontroller as a pure programming board, creating a more abstract layer. Underneath was the complexity of the hardware hidden in the FFPGA and its code. 

# Debugging

One of the main time killing problems in the programming of real robots is the debugging process when something doesn't work as expectly because a wire has snapped off. To overcome this problem we have designed an 8 bit communication that is showed in real time through the 8 leds of the ffpga board, this way we can fully check if there is a problem in the programming side or in the hardware side. 

<img align="left" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/led.png" width="200">

The 8 bit code is:
1st bit - Open/Close the grip, changes it's state when a 1 is send. 

2nd bit - Step the left servo motor.

3rd bit - Change the direction of the left servo motor.

4th bit - Step the right servo motor.

5th bit - Change the direction of the right servo motor.

6th bit - Moves forward the robot

8th bit - Moves left the robot

9th bit - Moves right the robot

8 and 9 bit simultaneously moves the robot backwards.



# The ffpga code

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/spi.png" width="800">

Here the ffpga receives 8 bit through SPI

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/debug.png" width="800">

We connect each bit reacieved to it's corresponding led. 

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/stepper.png" width="800">

The code for both steppers. 

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/wheels.png" width="800">

The code for the wheels, we used logic gates to apply a combination of 7th and 8th led to move backward. If any other combination was sent, the wheels didn't move to avoid spurious movements. 

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/wheels.png" width="800">

The code for the clamp is a bistable to change the state (opened or closed) of the clamp. When mounting the clamp it may be necessary to adjust the frequencies or the position of the stepper to get the correct angles. 

# Arduino code 

As explained before, here we have a higher level code that doesn't needs to worry on how the hardware is connected. It only needs to know with the 8 bit code through SPI. 


<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/arduino1.png" width="400">

<img align="center" src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/codigo/arduino2.png" width="400">

Here we have a test code for the robot, the microcontroller reads the buttons and joystick of the joystick funduino board and sends the corresponding code to the ffpga. 

At this point, more complex programming can be done by the users of the URE!.