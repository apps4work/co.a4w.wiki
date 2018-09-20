# Prototype 3

The purpose of the third prototype was address the problems of the second prototype and extend the function to have sensors. In order to construct this prototype I briefly attended the University Of Making Things Cheap, or, as it it usually known, WalMart. I found a kids tricycle, made of plastic and light thin metal, cut of the bits I didn't need, and added the bits I needed.

1. In this prototype the tote pick up mechanism had an aluminum H shape, with the top of the H fitting the lip of the tote,  attached to chains rather than a screw (roughly copying the design of some factory forklifts). The chains were "unnecessarily" long for the same reason the screw thread was 36 inches long in prototype 2.

2. To move and turn the tricycle configuration using toy wheels, the same motors attached, hoping that they would work with the light autotote.

3. Th .. e prototype had various sensors


![](images/autotote_prototype3.jpg)

The test result was not totally successful.

1. The motors were not capable of moving the wheels under the required load. This is either under-powered motors or over-demanding load. That load was unnecessarily high problem because the autotote was build in steel and was heavier than I intended.

2. The steering mechanism worked - in the sense that the motor could turn the steeering wheel, and the steering wheel steered the autotote.

3. The pickup mechanism failed. The weight on the screw causes the nylon screw thread to bind, and heat and melt.

I was unable find commodity motors to upgrade the power, but I discovered the viscous feedback loop in the design process. Bigger motors and heavier and they consume higher currents (the next level motor I could find was 10-100 times increase in current, and 10 times the weight); higher currents require bigger batteries which weight more (the prototype use LiOn batteries, which are light), heavier batteries (possibly lead-acid batteries which are heavy) requires bigger motors. This suggests that find the right sized motor and corresponding battery is a critical design issue.

Providing there was no load (wheels in the air), the RPi with the appropriate Motor HAT, and the programming, successfully controlled the speed and direction of the wheels, under battery power for both  motors and RPi. (The LiON battery is available in a form the delivers 5.5V for the RPi and 12V for the motors).

