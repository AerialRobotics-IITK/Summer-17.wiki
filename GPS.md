GPS ( GLOBAL POSITIONING SYSTEM):-

 	Ownership:-
-space based radio navigation system owned by the United States Government. 
-built by United States Department of Defence (DOD) and was originally operated with 24 satellites.
- became fully operational in 1995.
- fully accessible by anyone who has a GPS receiver.

 	OVERVIEW:-

1.	Consists of 30+ GPS satellites in medium earth orbit (2000-35000 km).
2.	Made up of two dozen satellites working in harmony known as a satellite constellation.
 
 	USES:-

1.	Surveying
2.	Telematics
3.	Vehicle Tracking
4.	Target tracking, search and rescue (military) and many more!

 	Structure of GPS:

1.	Space Segment (SS):-
1.1	Satellites fly in circular orbits with altitude of 20,000 km and a time period of 12 hours.
1.2	Satellites are powered by solar cells
1.3	Orbits are so designed such that, at least, six satellites are always within the line of sight from any location on the earth.
2.	Control Segment (CS)
3.	User Segment (US):-
3.1	GPS receivers (more in the doc about receivers)

 	GPS Signals ( L1, L2,L3,L4,L5 frequencies)- 

Radio signals emitted by the GPS satellites to enable GPS receivers to determine location and synchronize time.
L1- civilian use signal, C/A code is transmitted on this frequency
L2- Precision code is transmitted on this frequency as well as on L1
L3- used by Defence Support system
L4- for additional correction
L5-civilian safety of life signal 
 	How GPS works:-

1.	Trilateration
-	GPS uses 3D Trilateration
1.1	Distance measurements from 2 satellites limit our location to intersection of 2 spheres ,i.e. a circle
1.2	A third sphere narrows our location to just 2 points.
1.3	A fourth measurement determines which point is our true location.
 
2.	Measuring distance
3.	The perfect timing
4.	Position of satellites
5.	Error correction

 	Sources of error:-

1.	Ionosphere and Troposphere
2.	Signal Multipath
3.	Receiver clock errors
4.	Orbital errors
5.	Satellite Geometry
6.	No. of satellites visible

 	Increasing accuracy of GPS:-

1.	Differential Correction :- 
2.	Relative Kinematic Positioning (RKP):-
3.	Dual Frequency Monitoring
4.	Carrier- Phase Enhancement (CPGPS)

 	RESOURCES:-

1.	Slides-
1.1	https://www.slideshare.net/jawadali19252/gps-ppt-33758814
1.2	https://www.slideshare.net/mostafahussien91/global-positioning-system-gpsmain-pdf

2.	All about gps: http://electronics.howstuffworks.com/gadgets/travel/gps4.htm
3.	Wikipedia Link:  https://en.wikipedia.org/wiki/Global_Positioning_System

     Methods to increase GPS accuracy

Differential GPS (DGPS)
The basic idea is to gauge GPS inaccuracy at a stationary receiver station with a known location. Since the DGPS hardware at the station already knows its own position, it can easily calculate its receiver's inaccuracy. The station then broadcasts a radio signal to all DGPS-equipped receivers in the area, providing signal correction information for that area. In general, access to this correction information makes DGPS receivers much more accurate than ordinary receivers.

Real-Time Kinematic (RTK)
is a technique used to reduce and remove common positioning errors. Rather than use code-based positioning, RTK GPS uses carrier-based ranging and provides real-time corrections with the help of a single reference station. This enhances the precision of position data received from satellite-based positioning systems, and results in the centimeter-level accuracy required for many applications.

RTK GPS Segment
RTK GPS consists of three segments: a base station, one or more rover users, and a communication channel. The base station monitors satellite signals and sends information to the rover user(s) through the communication channel, which allows the base to broadcast correction data in real-time. Satellite measurements are transmitted to receivers from a fixed reference station, the exact location of which is known. By combining their measurements with those of the reference station, these receivers are able to remove common errors such as ionosphere errors and satellite clock errors. Once these errors are removed, the phase measurements can be used to determine an exact position within 2-5 centimeters.
RTK GPS provides highly accurate positioning information, and should ideally be used to establish several unknown points within the vicinity of the known base location, and when it is important that the coordinates be delivered in real-time. For best results, it is recommended that the distance between the rover receivers and the reference station be limited to between 20 and 30 kilometers, after which RTK GPS position accuracy begins to decrease.


SBAS ( satellite-based augmentation system )
a system that supports wide-area or regional augmentation through the use of additional satellite-broadcast messages. Such systems are commonly composed of multiple ground stations, located at accurately-surveyed points. The ground stations take measurements of one or more of the GNSS satellites, the satellite signals, or other environmental factors which may impact the signal received by the users. Using these measurements, information messages are created and sent to one or more satellites for broadcast to the end users.

POST PROCESSING
http://www.edc.uri.edu/nrs/classes/nrs524/documents/Class_5/Class_05_PFO_PostProcessing_20160223_Revised_handout.pdf


DILUTION OF PRECISION-

DOP (dilution of precision) is a term used to describe the strength of a satellite configuration on the accuracy of data collected with GPS receivers. When satellites are bunched together in the same area of the sky view, the satellite geometry is termed "weak." The DOP will therefore be high in cases where satellites are directly overhead (bad), and low when the satellites are spread apart in the sky (good).

One interesting thing about DOP is that it does not depend on the anything that cannot be predicted in advance. It only depends on the positions of the GPS satellites relative to the GPS receiver's location.

The DOP factor is used in a very simple equation: SD(position) = DOP * SD(inputs).
This means that the standard deviation of the position is simply the standard deviation of the inputs multiplied times the DOP factor.
For example, a DOP of 2 means that whatever the input errors were, the final error will twice as big.






