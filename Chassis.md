<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/Wiki/chassis.gif">  
<br/><br/><br/>

The objective of the chassis is to provide mobility to the robot, moving through it's surround and being able to interactuate with it by means of the [MeArm](https://github.com/Nuriadj/Mecatronica-proyecto/wiki/MeArm). Also it offers us the perfect platform to couple all the required electronics in an order way.

It makes the robot statically stable with two motorized wheels and one crazy wheel. The two motorized wheels are designs made by us, making them perfectly coupled to the continous motors that we will use use to move them.

Also in the final version you will see how it is designed to also vent all the mounted electronics inside the robot.

# Chassis 3D Design

Just as it happened with the arm we pass through some versions in the designing until we obtain the final one. Let's have a look:

**1 Version:**  

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/chasis_aabajo.png" width=800>   
<br><br>
     
First we though about doing a chassis like a car chassis, with four wheels. But we realice that we can optimize this using only two wheels, in this way we will reduce: the number of motors required, the energy necesary to move the whole robot and also it will simplify the code to control this part of the robot.
<br>

**2 Version:**  

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/abajo_chasis_v2.png" width=800>   
<br><br>
   
Here we have the first sketch of the chassis with only two motorized whells. In order to make it more stable we added a crazy wheel, so it will have three points of support. Starting on this design we will able to develop it an make one more robust and functional.  
<br>

**Final Versio:**   


<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/chassis.png" width=800>   
<br><br>
The printable version, as you can see, has all the divisions necesary for order our electronics. Also we have the ventilation openings we commented before. On the top of it the chassis has a lid to cover all the electronics that also functions as a support to the MeArm.
And last but not least, it provide to our robot a more profesional appearence.

Here is how it looks complete with the cover:
<br><br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/chassis_complete.png" width=800> 
<br><br>
As you can see in the design, there are some holes in the upper cover. The reason of make thouse holes is becouse that will allow us to connect the wires between the eletronics and the other components that are above the chassis. But not all the holes are made with this intention, some of them are the way we thought to couple and descouple in an easy way the robot components.
<br><br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/arm_and_chassis_2.png" width=800> 
<br><br>
Here you have a deeper look to the pieze that join the components.

As you can see is like a bigger screw with it's own screwdriver, both designed by us. Making the union looks like this:
<br><br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/atornillar_chassis_exp.png" width=600> 
<br><br>

Here you have a demostration of how it looks once it has printed

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/montaje/union1.jpeg" width=500> 
<br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/montaje/union2.jpeg" width=500> 

# Motorized wheels 3D Design

Before design our own wheel we thought about using the classics yellow wheel.

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/ruedas_inicio.jpg" width=300> 
<br><br>
But then we decided to make our owns:
<br><br>
<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/wheel.png" width=300> 

# Hardware

**Micro Servo N20**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/micro_servo_n20.jpg" width=300> 

The micro servo N 20 with 60 rpm is responsible of moving the two motorized wheels. It provides a huge force to the wheels.

|Characteristics|
|----------------|
|High precision|
|Low power consuption|
|Rotating speed 60 rpm|
|Voltage 6V|
|vacumm torque 0.1 kg/cm|

**Crazy wheel**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/rueda_loca.jpeg" width=300> 

To make the robot statically stable.

**Joystick**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/joystick.jpeg" width=300> 

|Characteristics |
|--------|
|2-Axis joystick |
|4 large buttons |
|2 small buttons |
|Bluetooth |
|I2C interface |
|Power sitch to switch between 3.3 and 5V|

**Velocity controler L298N**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/control_vel.jpg" width=300> 

|Characteristics|
|----------------|
|2 input pins for motor A|
|2 input pins for motor B|
|2 output pins for motor A|
|2 output pins for motor B|
|Maximum motor supply voltage 46V|
|Maximum motor supply current 2A|

**Esp 32**

<img src="https://github.com/Nuriadj/Mecatronica-proyecto/blob/main/bitacora/hardware/esp32.png" width=300> 

|Characteristics|
|----------------|
|Wi-FI / Bluetooth|
|34 GPIO |
| I2C|
|SPI|


# Software

# Final Result

With all this we where obtain a functional chassis, with all the ideas we has in mind. It is a really simple chassis but it has all the elements to make it more modular, we have the holes for the wires or for join new pieces, inner space distributed for each component and holes for ventilation.

Giving robustness to our final robot and a eficient way to move by it's surround.