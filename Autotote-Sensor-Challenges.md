The autotote sensor needs are

1. To know where it is in the factory. The autototes's job is to go from A (where it is)  to B (where the tote needs to be picked up from or taken to) so The Factory Positioning System (FPS) is to tell it where A and B are in the factory 2D space, and to know where it can and cannot travel to get from A to B. Knowledge can be distributed between the server and the autotote in many ways. The server might only tell the auto where B is, or it may give explicit instructions at the level of "start Motor 2", or some immediate level of abstraction. This does not matter from the point of view if the information required from the sensors.

2. The autotote needs to know where it is relative to nearby objects. In driving a car, the GPS system tells you which city you are in, which road you are on, which junction you are approaching, but it does not have sufficent accuracy to tell you how to turn the corner without hitting the curb, nor sufficient information to tell you how to avoid hitting the pedestrian crossing the road. Therefore I assume the autotote needs sensors to provide local knowledge accurate enough to miss a fixed obstacle, to "dock" with target, and to avoid hitting a moving object, that cannot be provided by the mechanism that tells it where it is in the factory. I assume that fixed objects (like columns and table and targets) will be known (eg to the server) having been discovered or programmed at initialization. I assume the autototes and the server will know about the presence of other autototes and control interactions, so that a collision would be only result from a malfunction or a bug in the programming. I assume the only other moving object is a human, or human controlled device (a vacuum cleaner), and that the role of the autotoe is to detect it, stop, and wait for it to get out of the way. I also assume that the design speed of the autotote is 60 ft/min which means collisions with humans would not cause injury, and which under OSHA rules means it does not need sensors. (Compare with conveyors which have  speeds of 80-100 ft/min but take longer routes).

3. It needs to manage docking, pick up and put down of a tote. This means spotting the hanger in 3D, but probably broken into a 2D spotting (all hangars would have a marker at a fixed height), and a 1D vertical spotting.

4. It needs sensors to measure the health of itself, such as battery charge status.

5. A wide variety of inessential, but useful if affordable, sensors are possible to enable the autototes to confirm that it is operating correctly. For example an RFID reader to check the identity of a tote that it is holding, or a pressure sense to check the it is holding a tote, or to check the weight of the contents.

At the time of the prototype "internal GPS systems" were not adequate to needs so the DYI FPS system used an IR LED on the top of each autotote, switched by the RPi to flash the Autotote's identifier, and spotted RPi's with IR camera's ($30 add on) in the factory ceiling (A Pi in the Sky). Multiple PIs in the Sky collaborate to cover the factory area, and communicate with each other and/or the server to distribute the location information.

Docking was design as a [class II](http://www.lasersafetyfacts.com/laserclasses.html), or safer, laser at each docking point (so hangers require power by not intelligence or communications), and the autotote has a horizontally bi-lateral sensor pair that concentrated the laser light into one of two sensor light sensor groups (several light sensors wired in parallel for each sensor, wired in a bridge configuration with the other group, and an ambient light sensor for scaling), to determine which side of the target laser the autotote was pointing, with the control logic using the autotote's single wheel steering perpendicular to the direction of travel to adjust the autototes direction, and, when necessary perform a horizontal scan for the target. 

The same or another at the target height of the hanger, using a vertically bilateral sensor pair, attached to the H, and the autototes vertical movement to scan for and hone in on the right height.

Depending on the functionality and reliability of the motors other sensors may be required. A stepper motor might be used to turn the steer wheel, or a sensor may detct the position of the wheel, or just critical positions, such as "straight" and "ninety degrees left/right of straight".  Stepper motors are more expensive, more complicated, and have them selves to be calibrated. A fixed sensor that "sees" the wheel is at the center of the autotote may be more reliable and/or cheaper.


## Gross Mechanical Stability vs Sensors

In general there is a design tradeoff between precision mechanics and sensors. Given high precision mechanics, the control software could order the mechanics to "go 10 feet straight forward" and rely on the accuracy of the 10ft and the "straight", but in general there will be an error in both the distance and the length. Alternatively the control software can turn on motor(s) that it expects to achieve approximately the effect of "go 10 feet straight forward" and then change the setting in accordance with feedback from sensors, until the sensors say that the desired position is achieved.
With cheap sensors and expensive mechanics, the latter would seem likely to be the better economics.

Robots typically employ a tight feedback loop between sensors and mechanical corrections. A Line-following robot reads the position of the line as to the left or the right of it's position, and adjusts the wheels to bring the robots position back on the line.
It must do this frequently because if it strays too far off the line it is lost.

The autotote design uses line-following or laser-following  for tote docking (fine movement). It does not use it for gross movement (getting from A to B in the factory). 

It uses a combination of the FPS and mechanical stability. 
The statistics for the mechanics is presumed to be well known.
We know how accurately (the standard deviation) of the error from the instruction to "go 10 feet", and the layout of the factory has sufficient tolerance to allow for that amount of deviation (with a reasonable number of standard deviations).
The FPS is presumed to be accurate enough to measure the actual deviation over 10 feet and therefore provide guidance for correction as a gross movement to the left or the right.

Execution of the correction will also suffer from error, but successive iterations of corrections will enable the control software to calibrate the correction within the statistical stability of the mechanics.

Therefore, assuming adequate mechanical stability over a 10 feet gross movement, the FPS need only provide a position to the autotote once every 10 seconds. 

This is important because the available FPS technologies are said "not to scale." For example an ultrasonics positioning system finds the position just one autotote at a time, and can do so 25 times per second (25Hz). It can find the position of N autototes at 25/N Hz. i.e. with 100 autototes it can provide the position of each one only once per 4 seconds.

Therefore if the autotote can survive on its own, without an FPS provided position, for 10 seconds, ultrasonic location works with a 150% contingency.

Some of the that contiguency might be consumed by paying special attention (providing more frequent updates) to a small number of autototes, such as those actively engaged in a docking maneuver.

## Precautionary Sensors

The autotote should have sensors for detecting objects in front of it as an emergency protection, and might have auxiliary sensors for confirmation. For example, a pressure sensor under the tote enables the software to confirm that it has picked up a tote, or put down a tote, and give it an approximation of the weight of the content. This would enable it to detect exceptions, such as dropping the tote, an expected tote not being there, and if the content is grossly incorrect.


