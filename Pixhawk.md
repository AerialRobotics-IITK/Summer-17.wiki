Pixhawk is an independent, open hardware project aiming at providing high-end autopilot hardware suitable for robotic platforms.

DIFFERENT PORTS OF PIXHAWK- 

![](http://ardupilot.org/copter/_images/PixhawkLabled.jpg)

Pixhawk has 2 IMUs- 
REASONS-
Reliability: the system should be reliable. Several values can be fetched from several sensor.
Safety and critical systems: if one sensor fails, there should be another one which can replace it.
Power consumption: some sensor consume more power because of their higher precision. Using two sensor with different precisions can make a big difference on power consumption. The sensor with high precision is turned on whenever high precision sampling is needed.
Frequency analysis: if you sample from a sensor at 1200Hz and another external frequency with same value is applied then you will get a dc-offset because of the two frequencies interfering with each other.

Specifications of Pixhawk 1- 
Processor:
32-bit ARM Cortex M4 core with FPU
168 Mhz/256 KB RAM/2 MB Flash
32-bit failsafe co-processor

Reference link- http://ardupilot.org/copter/docs/common-pixhawk-overview.html 