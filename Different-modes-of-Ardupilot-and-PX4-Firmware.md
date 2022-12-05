# Different APM modes-

reference- http://ardupilot.org/copter/docs/flight-modes.html


## STABILIZE MODE

Stabilize mode allows you to fly your vehicle manually, but self-levels the roll and pitch axis.
Pilot’s roll and pitch input control the lean angle of the copter. When the pilot releases the roll and pitch sticks the vehicle automatically levels itself.
Pilot’s yaw input controls the rate of change of the heading. When the pilot releases the yaw stick the vehicle will maintain it’s current heading.
Pilot’s throttle input controls the average motor speed meaning that constant adjustment of the throttle is required to maintain altitude. If the pilot puts the throttle completely down the motors will go to their minimum rate.





## ACRO MODE

Acro mode (Rate mode) uses the RC sticks to control the angular velocity of the copter. Release the sticks and the vehicle will maintain its current attitude and will not return to level. Acro mode is useful for aerobatics such as flips or rolls, or FPV when smooth and fast control is desired.
Stick inputs are interpreted in the “body frame” in Acro mode(as opposed to Sport mode in which they are “earth frame”).
Acro is a body-frame controller meaning the pitch angle becomes the roll angle and the roll angle becomes the pitch angle.


## ALTITUDE HOLD MODE

In altitude hold mode, Copter maintains a consistent altitude while allowing roll, pitch, and yaw to be controlled normally.When altitude hold mode (aka AltHold) is selected, the throttle is automatically controlled to maintain the current altitude.


## BRAKE MODE

This very simple flight mode simply stops the vehicle as soon as possible using the Loiter controller. Once invoked, this mode does not accept any input from the pilot. This mode requires GPS.If the vehicle is landed in Brake mode it will immediately disarm.The pilots controls are ignored in this mode. The vehicle must be switched out of this mode before the pilot can re-take control.



## CIRCLE MODE

Circle will orbit a point located CIRCLE_RADIUS centimetres in front of the vehicle with the nose of the vehicle pointed at the centre. Setting the CIRCLE_RADIUS to zero will cause the copter to simply stay in place and slowly rotate (useful for panorama shots). The speed of the vehicle (in deg/second) can be modified by changing the CIRCLE_RATE parameter. A positive value means rotate clockwise, a negative means counter clockwise.  

                                                                     

## DRIFT MODE

Drift Mode allows the user to fly a multi-copter as if it were a plane with built in automatic coordinated turns.The user has direct control of Yaw and Pitch, but Roll is controlled by the autopilot.Drift Mode relies on your GPS for control.If you lose your GPS signal in flight while in Drift Mode, your copter will either land or enter altitude hold based on your failsafe - gps - enabled setting.



## GUIDED MODE

Guided mode is a capability of Copter to dynamically guide the copter to a target location wirelessly using a telemetry radio module and ground station application (like mission planner). This capability allows you to interactively command the copter to travel to a target location by clicking on a point on the Mission Planner Flight Data map. Once the location is reached, the copter will hover at that location, waiting for the next target.

for this we require-
a telemetry radio
a ground station PC/ tablet
a ground station application (e.g. mission planner)

•In the Mission Planner Flight Data screen map, try right-clicking on a nearby spot and select “Fly to Here”.
•You will be asked for a guided mode altitude. Enter an above home altitude in meters.



## LAND MODE

LAND Mode attempts to bring the copter straight down.
For coming down it has a different speed for altitude>10 m and for <10m it descends with a different speed which is 50cm/s by default.



## POSHOLD MODE

It is similar to Loiter in that the vehicle maintains a constant location, heading, and altitude. It is similar to Loiter in that the vehicle maintains a constant location, heading, and altitude.



## SPORT MODE

You can set the vehicle at a particular angle and it will maintain that angle.



## THROW MODE

This slightly dangerous flight mode allows the pilot to throw the vehicle into the air (or drop the vehicle) in order to start the motors. Once in the air, this mode does not accept any input from the pilot. This mode requires GPS.
It is recommended to takeoff normally instead of using throw mode whenever possible.



## FOLLOW ME MODE (GSC ENABLED)

Follow Me mode makes it possible for you to have your copter follow you as you move, using a telemetry radio and a ground station.
•	Once you click “Connect”, the Mission Planner will read the GPS data from your device and send it to your Copter as “fly to here” commands every two seconds.
•	Now pick up your laptop and start walking around.
•	The Copter should follow you!



## SIMPLE AND SUPER SIMPLE MODE

“Simple” and “Super Simple” modes allow the pilot to control the movement of the copter from the pilot’s point of view regardless of which way the copter is facing. This is useful for new pilots who have not mastered adjusting their roll and pitch inputs depending upon which way the vehicle is facing and for cases when the copter is far enough away that it’s heading is not apparent.Without Simple or Super Simple enabled, the pilot’s transmitter stick inputs are applied in the orientation of the copter.