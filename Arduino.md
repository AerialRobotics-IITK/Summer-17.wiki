ARDUINO:-

	WHAT IS AN ARDUINO :-
- An open-source platform (open source refers to any program whose source code is  made available for use or modification as users or other developers see fit) used for building electronics projects
-Consists of:-
1.  a physical programmable circuit board (often referred to as a microcontroller)
2.  a piece of software, or IDE (Integrated Development Environment) that runs on     your computer, used to write and upload computer code to the physical board.
	WHY ARDUINO:-

1.	Inexpensive
2.	Cross-Platform
3.	Simple, clear programming platform
4.	Open source and extensible software
5.	Open source and extensible hardware

	What’s On The Board:-
 
1.	USB Connection: to supply power and load code onto the Arduino board
2.	Barrel Jack
3.	GND: (Ground) can be used to ground the circuit 
4.	5V pin: supplies 5Volt of power
5.	3.3V pin: supplies 3.3Volt power
6.	AnalogIn pins: read signal from an analog sensor and convert it into digital values
7.	Digital Pins: used for digital inputs and digital output
8.	PWM pins(digital pins having ~): (Pulse Width Modulation) can be used for simulating analog output
9.	AREF: (Analog Reference) used to set an external reference voltage as the upper limit for the analog input pins.
10.	Reset button: restart any code already loaded onto Arduino
11.	Power LED Indicator
12.	TX and RX LED’s: (TX- Transmitter, RX-receiver) responsible for serial communication, gives indication when our Arduino is receiving or transmitting signals.
13.	Main IC: brain of our Arduino, usually from the ATmega line of IC’s.
14.	Voltage Regulator: controls the amount of voltage that is let into the Arduino Board.

Terminologies:- Digital signals, analogue signals, logic levels, why digital over analogue, analogue to digital conversion, digital to analogue and pwm (pulse width modulation), voltage dividers, voltage regulators

	RESOURCES: -

1.	Video tutorials:- https://www.youtube.com/watch?v=fCxzA9_kg6s&feature=youtu.be&list=PLA567CE235D39FA84
2.	About the Arduino Board and different types of Arduino: https://learn.sparkfun.com/tutorials/what-is-an-arduino
3.	Wikipedia Link: 
https://en.wikipedia.org/wiki/Arduino

•	Lecture 5(Jeremy Blum tutorials): NPN Transistors-
It has 3 pins- an emitter, a base and a collector. Current flows in through the collector and out through the emitter but its value depends on the voltage of the base pin. The more the voltage of the base pin, more the amount of current that is allowed to flow.
We will send PWM signal into the base that will change the amount of current and consequently the speed of the motors.
The reason that we use transistor to control the motors is that it keeps the motors isolated from the Arduino and allows us to draw more current than the Arduino can provide. It also allows us to drive the motors at 9V instead of 5V which drives the motors faster.

1.	Servo.h – servo library. The servo has to be attached to the program (Servo.attach)

