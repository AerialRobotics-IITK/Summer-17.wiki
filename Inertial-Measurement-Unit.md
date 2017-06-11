IMU- Inertial Measurement Unit
 
	Reports a body’s:

1.	Specific force (non- gravitational force)
2.	Angular rate
3.	Magnetic field surrounding the body

	Consists of:

1.	Magnetometer
2.	Accelerometer
3.	Gyroscope
 
	Used in :

1.	Unmanned aerial vehicles
2.	Satellites
3.	Landers
4.	Spacecraft

 	Accelerometer:

	Uses:-

1.	Measures proper acceleration: proper acceleration- acc. Measured relative to free fall or observer who is momentarily at rest relative to the object being measured.)
2.	Accelerometers are used in tablet computers and digital cameras so that images on screens are always displayed upright.
3.	Used in drones for flight stabilisation.
4.	Measure gradient of the gravitational field (difference in proper acceleration).


	Principle:
-Measures proper acceleration.
-By measuring the change in capacitance by use of a movable mass connected by springs. When an acceleration is applied, the mass moves and the capacitance changes. The capacitance change is measured and processed and thus the acceleration is measured.

The problem with accelerometer is that they are not very accurate; they cannot distinguish between earth’s gravitational acceleration and aircraft’s acceleration. also gets easily affected by vibrations. 

Using accelerometer we can estimate data for only roll and pitch; not yaw.

 	Gyroscope:
Today, we use MEMS (microelectromechanical systems) gyroscopes.
1.	Measures the angular velocity in degrees/sec

	Principle:
Measures angular velocity using Coriolis Effect. If a mass is moving in a particular direction with a particular velocity and an external angular rate is applied, an external Coriolis force acts which causes the displacement of the capacitor plates. This capacitance change is measured and processed and corresponds to a particular angular rate.

 	Magnetometer:
-Measures the magnetic field.
	Principle: 
Hall’s Effect (90% cases) and Magneto-Resistive Effect (10% cases).

But it can easily get affected from the magnetic sources, and thus, should be installed as far as possible from motors, cables, metal parts etc.



	Connecting IMU to Arduino:
The IMU sensor communicated with the Arduino using I2c (i-square c, used for connecting components on the same circuit board) bus protocol.
Connect 5V [IMU MPU-6050] to VCC [ARDUINO] 
Connect SDA [IMU MPU-6050] to Analog IN (A4) [ARDUINO] 
Connect SCL [IMU MPU-6050] to Analog IN (A5) [ARDUINO] 
Connect GND [IMU MPU-6050] to GND [ARDUINO]
Connect INTPIN [IMU MPU-6050] to Pin 2 (Digital PWM pin) [ARDUINO]





	Resources:

1.	MIT lecture:https://iesc-s2.mit.edu/6S08/__STATIC__/S17/lectures/Lecture3_deck.pdf
2.	Stanford lecture: https://stanford.edu/class/ee267/lectures/lecture10.pdf
3.	Arduino: https://create.arduino.cc/projecthub/Aritro/getting-started-with-imu-6-dof-motion-sensor-96e066
4.	Video on working of sensors: https://www.youtube.com/watch?v=eqZgxR6eRjo
5.	Wikipedia Link: https://en.wikipedia.org/wiki/Inertial_measurement_unit






