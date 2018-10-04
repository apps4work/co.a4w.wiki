# Prototype 2
The second prototype was physically constructed by a pro. The design is my fault.
The purpose of this prototype was

1. To test a tote pick up mechanism. THis was a steel H shape, with the top of the H fitting the lip of the tote. The H was attached to a screw thread (from a 3D printer) such that a motor turning the screw moved the H up and down. Note the thread in 36 inches long, even the movement necessary to pick and put down the tote is ~ 1 inch. BUt the long thread, which introduces minimal extra cost, would allow the auto tote to hang the tote at a range of heights, such a set of hangers on a wall.

2. To move and turn the tricycle configuration using real wheels, motors attached to the single active wheel, using battery powered motors. The wheels we standard "robot wheels". The motors were commodity geared motors (small fast reversible electric motors geared to whatever RPM required, available as a single unit for less that $20. The turn mechanism was a single motor, very low RPM, turn the "fork" that held the rive wheel. The Drive wheel was power by a pair of quite low RPM motors driving a single axle. The pairing worked (in the sense that they did not bind - I feared that that inevitable variations in speed or start up would cause one moptors to bind the otyher - by they didn't).

3. To mount and connect an onboard computer (RPi) to control the motors (from commands received over Wifi) and therefore have the device operate standalone, and so use as a development/test vehicle for smarter programming.


![](images/autotote_prototype2.jpg)

The test result was negative.

1. The motors were not capable of moving the wheels under the required load. This is either under-powered motors or over-demanding load. That load was unnecessarily high problem because the autotote was build in steel and was heavier than I intended.

2. The steering mechanism worked - in the sense that the motor could turn the steeering wheel, and the steering wheel steered the autotote.

3. The pickup mechanism failed. The weight on the screw causes the nylon screw thread to bind, and heat and melt.

I was unable find commodity motors to upgrade the power. I discovered the viscous feedback loop in the design process. Bigger motors and heavier and they consume higher currents (the next level motor I could find was 10-100 times increase in current, and 10 times the weight); higher currents require bigger batteries which weight more (the prototype use LiOn batteries, which are light), heavier batteries (possibly lead-acid batteries which are heavy) requires bigger motors. This suggests that find the right sized motor and corresponding battery is a critical design issue.

Providing there was no load (wheels in the air), the RPi with the appropriate Motor HAT, and the programming, successfully controlled the speed and direction of the wheels, under battery power for both  motors and RPi. (The LiON battery is available in a form the delivers 5.5V for the RPi and 12V for the motors).





***
[Prev: Autotote-Prototype-1](Autotote-Prototype-1) \| Autotote-Prototype-2 \| [Next: Autotote-Prototype-3](Autotote-Prototype-3)  
Referenced by  [Autotote-Prototype-1](Autotote-Prototype-1) | [Autotote-Prototypes](Autotote-Prototypes) | [_book](_book) | [Contents](Contents) | [index](index)  

