Conveyor belts as means to flexibly move WIP among production operations leaves [a lot to be desired](Conveyor-Problems).

The obvious implementation is what we call "autototes". WIP (a tote and it's contents) carried by an Autonomous Guided Vehicle (ie computer controlled tote mover). We expect such devices to primarily fix the "flexibility" problem. An AGV can be instructed to go from A to B, regardless of whether or not that journey has even been done before, for any A, B  that has been defined to the system, or, perhaps, learnt by it. The computer control system would have flexibility to take WIP to where it's needed, limited, as it happens, only by ['Traffic Management'](AutoTote-Traffic-Management).
That would include just telling the device to go to sleep where it is, until the control needs to go somewhere. A feat that cannot be achieved with a tote of a conveyor.

The problems with all existing implementations of AGVs are:

1. They aren't scaled for our problem. They carry 100 times the payload that we need, and their intended product development is that the next version will carry 1000 times more payload than we need.

2. They are either very high tech devices that deliver the payload to a position with high accuracy, or they are low precision that expect a human intervention at the beginning and end of their journey. Typically they are intended operate in a highly dynamic environments and have sensors and smart software to let them do it.



1. While in principle it does not matter that they have payload capacity way beyond our needs, more precision beyond our needs, nor smarts & sensors beyond what is needed in a controlled factory environment, these things make them expensive, and that matters.

1. They are expected to be low-volume products and are therefore a high priced. A low-volume product carries a high amortization of the fixed costs in its unit cost, and therefore the cost is high. And since the cost and price is high, they are low volume devices. Essentially a self-fulfilling decision.

1. Because they are expensive there would be only a few in the factory. 

1. Having only a few, mean they would be points of failure, if not single points of failure. Because they are expensive, having a few spare AGVs in case one breaks would be uneconomic.  This means they have to be very reliable; which makes them more expensive.

1. Having a bunch of them sitting recharging their batteries would be economically painful. Which means their battery system needs to higher capacity (which typically means their motors need to be high powered to carry the extra batteries - a rapidly diminishing returns).

1. Having only a few they would be the limiting factor of the factory. It would expensive to have an AGV sitting waiting for an operation to be performed. It would be better for AGV to deposit the work item and go do something else. But existing AGV are either high precision (ie. expensive) depositors, or require  human to load and unload payload.

So we envisage a new breed of AGV, an "Autotote", something that owes more to a [Roomba](http://store.irobot.com/default/robot-vacuum-roomba/) than a [Kiva](https://vimeo.com/113374910):
>sidebar: [How much do Kiva robots cost?](http://www.mwpvl.com/html/kiva_systems.html)
> A "startup kit" of robots, for a small warehouse operation, costs is in the order of $1 million to $2 million. A typical warehouse setup with say 50 - 100 robots costs between $2 to 4 Million. A large warehouse operation with say 500 - 1,000 robots can cost in the order of $15 million to $20 million.

1. It is a high volume product. Priced so that people will buy a lot, so that its development costs of amortized over a large number of units. (Which implies and requires that it fulfils a high volume need).

1. It is built out of commodity parts. For example, an on-board computer like a Raspberry Pi - which starts at $5. Motors might be the in-wheel motors used in [electric skateboards](https://www.youtube.com/watch?v=hLWSiO-JQjg), which may also be the source of battery technology. In general, it should ride upon the rapidly developing consumer technology, (see new the [competitor](https://youtu.be/ELVJSqdO25Q?t=49) to the top electric skateboard, at a quarter the price). THis is analogous to the development of RAID disks.

2. It is at the low end of all goals. It carries a relatively small payload; it positions with accuracy of inches not microns; it requires a relatively control physical environment.  It is reliable enough, but cheap enough to have a bunch spares for when it breaks or when it needs to charge its battery.

1. It can pick up and put down its payload (the tote) without human intervention. This allows for fully automated processes such as:
    1. Storage - a large number of totes (with content) can be cheaply stored in a limited space when they contain work that its currently not to be processed.
    2. Combining the content of two totes into one tote (presumably using a separate pieces of machinery)
    1. Connecting to another tote handling system, such as existing conveyors
    2. In General being able to fully automate operations that are unworthy of human time.

The high level technical design is [here](Autototes-Technical-Design)



















































































***
[Prev: Order-Consolidation](Order-Consolidation) \| Autototes \| [Next: AutoTote-Traffic-Management](AutoTote-Traffic-Management)  
Referenced by  [Autotote-Charging](Autotote-Charging) | [Autototes-Technical-Design](Autototes-Technical-Design) | [Contents](Contents) | [Conveyor-Mistakes](Conveyor-Mistakes) | [Conveyor-Problems](Conveyor-Problems) | [Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory) | [index](index) | [On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers) | [OPM-Ingestion-Process](OPM-Ingestion-Process) | [Order-Consolidation](Order-Consolidation)  

