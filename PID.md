A proportional–integral–derivative controller (PID controller) is a control loop feedback mechanism (controller) commonly used in industrial control systems. A PID controller continuously calculates an error value : e(t)- as the difference between a desired setpoint and a measured process variable and applies a correction based on proportional, integral, and derivative terms (sometimes denoted P, I, and D respectively) which give their name to the controller type.
 
Simply put, these values (P,I,D) can be interpreted in terms of time:
1.P depends on the present error
2.I depends on the accumulation of past errors
3.D is a prediction of future errors, based on current rate of change.

Basic Working- 
The Setpoint (SP) is the value that we want the process to be. 
The PID controller looks at the setpoint and compares it with the actual value of the Process Variable (PV).
If the SP and the PV are the same – then the controller doesn’t have to do anything, it will set its output to zero.
However, if there is a disparity between the SP and the PV we have an error and corrective action is needed.
What a PID controller does is that it tries to reduce the error to zero, exponentially.

![](http://learn.parallax.com/sites/default/files/content/BASIC-Stamp/PID/PID-CLBD.gif)

Operation- The PV is subtracted from the SP to create the Error. The error is simply multiplied the calculated P, I and D actions (depending which ones are turned on). Then the resulting “error x control actions” are added together and sent to the controller output.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/PID_en.svg/400px-PID_en.svg.png)

As we change the values of Proportional, Derivative and Integral Gains (P,I,D) the way the error reduces to zero changes.
For further information on how error reduction changes as the value of these gains change, refer-
https://en.wikipedia.org/wiki/PID_controller

PID tuning-

PID tuning is the process of finding the values of proportional, integral, and derivative gains of a PID controller to achieve desired performance and meet design requirements. The goal of tuning a PID loop is to make it stable, responsive and to minimize overshooting.

Traditionally, PID controllers are tuned either manually or using rule-based methods. Manual tuning methods are iterative and time-consuming, and if used on hardware, they can cause damage.
Thus, auto-tuning is preferred.

References-
https://innovativecontrols.com/blog/basics-tuning-pid-loops

NOTE - A PID controller with a high gain tends to generate particularly aggressive corrective efforts.

Applying PID using python codes:

References-
1. https://github.com/ivmech/ivPID/blob/master/PID.py
2. http://examples.oreilly.com/9780596809577/CH09/PID.py

