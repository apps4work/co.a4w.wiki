Conveyor belts, as means to flexibly move WIP among production operations, leaves a lot to be desired.

1. They aren't scaled for the problem.

2. They are noisy, heavy engineering, high energy consuming industrial dinosaurs. In particular they consume energy and produce noise and wear out themselves, even when they are not achieving anything useful. While it is physically possible to stop the conveyors, or sections of conveyors, when they have nothing to do, the act of starting requires klaxon warnings that will drive the humans in the factory nuts. Conveyors and their supporting engineering are huge in comparison to their payload, and the consume large amounts of floor space because they can't turn abruptly.

3. Almost every point on them and every physical item (eg rollers, diverts) is single point failure for all or a substantial part of the factory.

1. The technology they are built out off is archaic. The PLC is a computer that pretends to be a cascade of relays (eventually cascading to actual relays), designed primarily to make electrical engineers turned "relay programmers" feel comfortable. The PLC, as a computer, in measurements other than the number of real relays attached, the size of the box it lives in, and the price, is smaller than the server that "serves" it by a factor between 1  million and 10 million. Whether or not using relays as an abstraction for programming is a good idea (it isn't), "relay" programmers are dying off. In our case, unfortunately, [literally](Michael-Johnson). Servers are generally not good at having a relay attached, nor reading real time data signals, but a $35 Raspberry PI with a $30 Motor HAT does it just fine. The PLC controls the actions of the conveyors (and therefore the totes running on them) by servos triggered by a mixture of electrical systems and compressed air, and some that are TCP/IP attached. In a modern architecture they would all be modular control systems signalled by TCP/IP.  

1. They are inflexible. A Conveyor goes from A to B; that never changes. If there is a branch in the flow of work it was engineering in, at considerable expense. We made [some mistakes](Conveyor-Mistakes) in the design of the conveyors that are really hard to fix after the fact.

The obvious implementation is  WIP (a tote and it's contents) carried by an Autonomous Guided Vehicle (ie computer controlled moving totes). We call these "[autototes](Chapter-x-Autototes)".






























***
[Prev: Humans-in-Automation](Humans-in-Automation) \| Conveyor-Problems \| [Next: Conveyor-Mistakes](Conveyor-Mistakes)  
Referenced by  [_book](_book) | [Chapter-x-Autototes](Chapter-x-Autototes) | [Contents](Contents) | [Humans-in-Automation](Humans-in-Automation) | [Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory) | [index](index)  

