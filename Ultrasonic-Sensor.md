Ultrasonic Sensor:-

-	A device that measures the distance to an object using sound waves.
-	It measures the distance by sending out waves at a particular frequency and listening for that sound wave to bounce back.
-	The distance can be measured by recording the time elapsed between transmitting and receiving the sound wave.
 

Therefore, distance measured= (speed of sound in air * time taken) / 2
•	Properties of Ultrasonic sensors:-

1.	Non-intrusive- do not require any physical contact with their target.
2.	Use acoustic waves of the frequency higher than the human audible range (around 40Khz).
Speed of sound in air =344 m/sec
•	The received waves are studied for the following properties:-

1.	Time of flight: for measuring distance
1.1	Reflection method:- (also known as echo ranging) as described above; transmitting and receiving transducers* are placed next to each other.
1.2	Direct measurement mode: - transmitter and receiver are two separate units that move relative to each other; eg. The transmitter can be fixed and receiver moves relative to it.

2.	Doppler shift: for sensing velocity
2.1	When sound wave reflects off a moving object, its frequency changes by an amount that is proportional to its velocity
2.2	fe - fr = 2 fe (v / c) cos(A)
fe= emitted frequency
fr= received frequency
v= velocity of the object
c= speed of sound 
a= angle between object’s and pulse’s line of motion

3.	Amplitude Attenuation: for distance, attenuation coefficient, directionality
3.1	I = I0e-ax  - can be used to measure the distance
I=received intensity
I0= original intensity
A= attenuation constant 
X= distance traveled by the pulse
*Transducer- a device that converts variations in physical parameters like pressure, temperature into electrical signals.
•	Wiring up of the sensor:-
The three pins on the sensor are- 5V pin, GND pin, and the Signal pin for both sending the start signal to the sensor and reading the distance from the sensor. 
 

•	Arduino program for measuring the distance from the sensor: (with explanation)




const int trigPin = 9;
const int echoPin = 10;

long duration;
int distance;

void setup()
{
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600); /*starting the serial communication for showing results on the serial monitor */
  }
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration= pulseIn(echoPin, HIGH); /*pulseIn function is used to read the travel time
  high means that the pulse in function will wait for the echoPin to go high and start the timing
  then it will wait for the Pin to go low and stop the timing
  and the function will result in the duration of the pulse in microseconds*/
  distance= duration*0.034/2;

  Serial.print("Distance:");
  Serial.println(distance); 
  }

•	Reasons for the inaccuracy of ultrasonic sensors:-

1.	Accuracy can be affected by the change in temperature and humidity.
2.	Some objects are placed and positioned in such a way that after reflection the waves are not reflected towards the sensor.
3.	Some objects are too small to deflect back enough waves to be detected.
4.	Some objects (cloth, carpeting) absorb waves completely, so there is no way for them to get detected.

	Environmental factors:-
1.	Air temperature- has the greatest impact on the accuracy of the sensor.
2.	Humidity
3.	Air Pressure
4.	Air Currents
5.	Paint Mist
6.	External noise
7.	Type of gas

•	RESOURCES:-

1.	Website: http://sensorwiki.org/doku.php/sensors/ultrasound
2.	Website: http://education.rec.ri.cmu.edu/content/electronics/boe/#header6
3.	Video Arduino tutorial: http://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/
4.	Wikipedia Link: https://en.wikipedia.org/wiki/Ultrasonic_transducer
5.	About errors and how to minimize them: https://www.pepperl-fuchs.com/global/en/25518.htm




