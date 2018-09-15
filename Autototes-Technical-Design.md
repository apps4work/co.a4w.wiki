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
