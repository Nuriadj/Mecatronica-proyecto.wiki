
The idea of the main project is to design and create a robot that is easy to build and to code, but there is no complex coding just a test code because the idea is to create a platform for others to try some robotics programming. 

# The SPI Communication

The communication between the microcontroller (ESP-32) and the ffpga (Alhambra-II) was done with SPI. The idea was to use the microcontroller as a pure programming board, creating a more abstract layer. Underneath was the complexity of the hardware hidden in the FFPGA and its code. 

# Debugging

One of the main time killing problems in the programming of real robots is the debugging process when something doesn't work as expectly because a wire has snapped off. To overcome this problem we have designed an 8 bit communication that is showed in real time through the 8 leds of the ffpga board, this way we can fully check if there is a problem in the programming side or in the hardware side. 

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

