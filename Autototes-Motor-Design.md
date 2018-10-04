THe autotote's critical design parameter is cost. Motors are a significant part of the cost, and of the weight. The motor that are used, the more weight the drive motor has to carry, and the bigger the battery it requires (and so the bigger the drive motor).

It has three requires for movement:
1. Drive
2. Steer
3. Lift (the vertical movement of the tote pickup mechanism), which is also uses the drive and steer to position in the autotote the horizontal plane  to dock on the tote).

## Single Motor Design
Therefore the autotote design has only one motor. 
The critical idea is that **we only need to do one of these motions at a time**. 
At the speed the autotote moves we can afford to stop the drive wheel in order to point the steering in a different direction. The docking mechanism positions the the autotote the horizontal plane by a series of movements of either steering or drive, and then will lift without steering or driving.

In general, the single motor design is a motor (reversible, speed controllable), and three solenoids or other computer operated electro-mechanical devices that enable the onboard computer to control which of three rotations the motor is driving. Effectively three computer operated clutches.

One design for achieving the single motor design is the Tricycle.

## Tricycle Design
Tricycles suffer from in stability on rough terrain, but we don't have rough terrain.

The advantages are:

1. A single wheel can be used for driving and steering. With the other two wheels being passive. This _might_ complicate the mechanics, but it creates the opportunity for a single cleanly component that does the two jobs.

2. It does not require precisely synchronized (stepper) motors, with exact matching wheels, and grip, in order to go in a straight line. A tricycle goes in a straight line by pointing the steering/drive wheel in the straight direction and driving the drive wheel. It requires no ongoing precise synchronization. Most of the life of an Autotote is spent going in a straight line. It does not make sense to use a design for which the most common action is "hard".

3. The tricycle drive/steering wheel can be turned to 90 degrees from straight. In that position the driving the wheel move the autotote perpendicular to normal traval direction. This is the action required for positioning the autotote accurately for docking on a tote. (it works best if the steering/drive wheel is at the end of the autotote with the tote hanger/lift. This is the opposite end to that used in the prototypes).

## Motors vs Sensors
Typically the motors in a robot are stepper motors, which enables the computer to control exactly way much the motor moves.
Steppers motors are more complicated, and likely to be more expensive, and less reliable, than ordinary motors.

An alternative to a stepper motor is an ordinary motor plus a sensor. Instead of the computer telling the stepper motor how many steps to move, it tells the ordinary motor to move (using a known, repeatable, voltage and duration) and a sensor _measures_ how much movement happened. The computer can then calibrate its voltages and duration to get a repeatable behavior, and/or it can provide the voltage until the sensor returns the movement that it wants.

The advantage of this (apart from the assumed cost advantage) is that the sensor can sense what actually happened rather than the computer assuming that it got what it asked for.

For example, a sensor the measures the rotation of the drive wheel is closer to measuring what is wanted than measuring the movement of the motor that drives the wheel. Even better would measuring the movement of the autotote over the floor (Prototype 3 attempted to do that using a mouse), because the purpose of the drive function is to move the autotote, not to make the motor or wheel go round.

Similar the steering motor's purpose might only be to position the steering wheel in 2 positions - straight and 90-degrees to the right (90 degrees to the left is the same as 90 degrees to the right with the drive wheel running backwards). A Micro-switch or pressure sensor at each end of the travel would be sufficient to tell the computer that the desired effect has been achieved.

Similarly the purpose of the lift motor is to position the hanger at the correct height, which has nothing to do with the number of steps the motor as to turn, and needs to be sensed.
***
[Prev: Autotote-Sensor-Challenges](Autotote-Sensor-Challenges) \| Autototes-Motor-Design \| [Next: Autotote-Charging](Autotote-Charging)  
Referenced by  [Autotote-Sensor-Challenges](Autotote-Sensor-Challenges) | [Contents](Contents) | [index](index)  

