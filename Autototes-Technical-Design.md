The [Autotote](Autototes) is a combination of hardware and software, designed according to good [system design principles](How-Software-Works). That means that hardware provides a set of 'primitive' operations that the software composes into the desired operation. 
In modern hardware technology that means the hardware does not perform 'logic' operations using relays, levers, or interlocks, or similar mechanical devices if the logic can be handed to the software to perform.
On the other hand the 'hardware' is burdened with providing not only the 'hands' (and muscles) for the software, it must also be the eyes of software.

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