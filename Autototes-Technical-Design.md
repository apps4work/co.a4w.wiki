The [Autotote](Chapter-x-Autototes) is a combination of hardware and software, designed according to good [system design principles](How-Software-Works). That means that hardware provides a set of 'primitive' operations that the software composes into the desired operation. 
In modern hardware technology that means the hardware does not perform 'logic' operations using relays, levers, or interlocks, or similar mechanical devices if the logic can be handed to the software to perform.
On the other hand the 'hardware' is burdened with providing not only the 'hands' (and muscles) for the software, it must also be the eyes (sensors) of software.

Our design assumption is that an autotote's on board computer will be a [Raspberry Pi (RPi) ](https://en.wikipedia.org/wiki/Raspberry_Pi) or equivalent, (although an alternative might be an [Arduino](https://www.arduino.cc/) with a greater dependency of on a central server for logic and data).


The Connection characteristics of the RPi conveniently define the respective responsibilities of the software and hardware.

|Layers|
|:---:|
|Software|
|Raspberry PI with GPIO Pins, Motor HATs and ADCs|
|Hardware|

The hardware provides a chassis, with wheels, motors that controlled to perform moving and turning, with power (battery and charging mechanism), mechanics that can be composed into the pick up and put down operations, the mount, power (5.5V) and connections to the RPi, and sensors sufficient for the  RPi logic to deduce the instructions for the hardware.

RPi software can read 0 vs 3.5V-5.5V as 0/1 on the GPIO pins, and similarly set them. Motor HATs translate GPIO settings into [PWM](https://www.arduino.cc/en/Tutorial/PWM) voltages (eg -12V to +12v) and ADCs convert 
input of 0 - 5.5V to a binary value (0-255 or 0-[65535](https://en.wikipedia.org/wiki/65,535)).

There is  a wide range of sensors available for the RPi, and they are remarkably cheap. Typically of the order of $2, quantity of 1, retail, for example, for a sensor that measures distance 10cm-2m with and accuracy of 2cm.
But for example a light sensor is $2 for 20, and a laser diode $2/10. A (stationary) LIDAR is $30.

So, for example, the parts cost of placing 10 laser/detectors to monitor movement of mechanical arms to pick up and put down the tote would be $3.


## Hardware

1. *Frame, Wheels*, steering, for stability and movement
1. Tote *pickup*/attachment mechanics
1. *Motors *for movement, steering, pickup
1. *sensors *- position, movement, near something, at somewhere,
   pressure (eg tote present), ~weight (tote has content) ~distance (from
   something), battery voltage
1. *power* - battery, charging mechanism/hookup - power wiring to
   motors, steering, sensors, computer
1. Computer case, *mount*, wiring,  switches

## Software

1.  *Network* communications
1.  *where* am I?   [*globally*: eg  at X,Y near sue's desk, at not X1,
   Y1 near jane's desk]  Informs Server [can compute from own sensors] or
   told by server (building senses it's robot)
1.  where are other things [ data from server]
1.  Where should I *go* [instruction from server] [eg goto  X1,Y1 near
   jane's desk]
1.  *Path* to get there [locally computed or server instructions]

 ## *Movement* loop:

1.   move wheels/steering
1.   is something in way? report, replan, startover
1.   where am I?
1.   am I there?    [eg at X1,Y1 near jane's desk]
1.   , else loop

## *Picking* up loop

1.   move wheels/steering/ pickup mechanism
1.   where am I ? [local sensors]
1.   am I there?   [eg at desk top]
1. , else loop
1.  have I picked up a tote, does it have [no] content as expected

## *Monitoring*
1. check battery, other sensors, report, 
1. go to charging station as required, 
1. go for maintenance,
1. Positioning support, eg, beaconing its id

## *Server*
1. Positioning support,  reading building-level sensors, to find robots position/id,  
1. keep "map" up to date, inform robots.
1. connect factory knowledge to tote movement, instruct robots
1. calculate paths, positions, hold points,
1. Resolve exceptions
1. Queue priority, tote storage

## *General requirements*
1.     Passive pickup/dropoff points:
    1. cheap and low tech
    1. preferably not powered (no motors), definitely not smart.(no computer, no network). .
    1. easy to install. eg hook on wall/desk. Shiny sticker to locate it.
1. tote - standard totes.
1. robot. commodity parts. "cheap" but expect to be most of the cost.
1. building. cheap to kit out. "plug and play" (sticker on wall, not cut wire in concrete).

Nowe take a laugh at my [prototypes](Autotote-Prototypes) designed to prove that I can't do anything mechanical.




***
[Prev: AutoTote-Traffic-Management](AutoTote-Traffic-Management) \| Autototes-Technical-Design \| [Next: Autotote-Prototypes](Autotote-Prototypes)  
Referenced by  [AutoTote-Traffic-Management](AutoTote-Traffic-Management) | [_book](_book) | [Chapter-x-Autototes](Chapter-x-Autototes) | [Contents](Contents) | [How-Software-Works](How-Software-Works) | [index](index)  

