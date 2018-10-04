# Prototype 3

The purpose of the third prototype was address the problems of the second prototype and experiment with sensors. In order to construct this prototype I briefly attended the University Of Making Things Cheap, or, as it it usually known, WalMart. I found a kids tricycle, made of plastic and light thin metal, cut of the bits I didn't need, and added the bits I needed.

1. In this prototype the tote pick up mechanism had an aluminum H shape, with the top of the H fitting the lip of the tote,  attached to chains rather than a screw (roughly copying the design of some factory forklifts). The chains were "unnecessarily" long for the same reason the screw thread was 36 inches long in prototype 2.

2. To move and turn the tricycle configuration using toy wheels, the same motors attached, hoping that they would work with the light autotote.

3. The prototype had various sensors, including off-the-shelf distance/object detection and heath-robinson constructs out of standard sensor intended to guide the autotote in to position for a tote pick up. The picture shows a pair of cones that are reflective on the inside, that concentrate an incoming laser signal to a light detector at the center of the cone, as sensor that determines whether the autototes is aiming at the left side or right side of the a target laser. It shows a optical mouse attached at floor level as a sensor of movement relative to the floor.


![](images/autotote_prototype3.jpg)

The test result was not totally successful.

1. The motors were still not capable of moving the wheels under the required load. They were sufficient to move the autotote itself, slowly and for relatively short distances (10 ft), which was sufficient to test out control logic, but obvious not a viable solution.

2. The chain lift mechanism worked, but also suffered from in adequate motor power, but far more seriously from my engineering adequacies. The picture shows much more sag which is caused by the weight of the tote pushing the chains. Tighter chains or more support for the chains, or better engineering is needed.

2. The spectacularly cheap sensors available for the RPi did what they are supposed to do, but the prototype experimentation revealed the [challenges we have with sensors](Autotote-Sensor-Challenges).


I concluded from this third prototype that it's time to get some real hardware experts involved.









***
[Prev: Autotote-Prototype-2](Autotote-Prototype-2) \| Autotote-Prototype-3 \| [Next: Autotote-Sensor-Challenges](Autotote-Sensor-Challenges)  
Referenced by  [Autotote-Prototype-2](Autotote-Prototype-2) | [Autotote-Prototypes](Autotote-Prototypes) | [_book](_book) | [Contents](Contents) | [index](index)  

