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


***
[Prev: Autotote-Sensor-Challenges](Autotote-Sensor-Challenges) \| Autototes-Motor-Design \| [Next: Autotote-Charging](Autotote-Charging)  
Referenced by  [Autotote-Sensor-Challenges](Autotote-Sensor-Challenges) | [Contents](Contents) | [index](index)  

