Conveyor belts as means to flexibly move WIP among production operations leaves [a lot to be desired](Conveyor-Problems).

The obvious implementation is what we call "autototes". WIP (a tote and it's contents) carried by an Autonomous Guided Vehicle ("AGV" ie computer controlled tote mover). We expect such devices to primarily fix the "flexibility" problem. An AGV can be instructed to go from A to B, regardless of whether or not that journey has even been done before, for any A, B  that has been defined to the system, or, perhaps, learnt by it. The computer control system would have flexibility to take WIP to where it's needed, limited, as it happens, only by ['Traffic Management'](AutoTote-Traffic-Management).
That would include just telling the device to go to sleep where it is, until the control needs to go somewhere. A feat that cannot be achieved with a tote of a conveyor.

[AGVs on the market](AGV-Problems) don't address our needs, so we have designed our own.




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
[Prev: co-a4w-create-A4wCreator](co-a4w-create-A4wCreator) \| Chapter-x-Autototes \| [Next: AutoTote-Traffic-Management](AutoTote-Traffic-Management)  
Referenced by  [co-a4w-create-A4wCreator](co-a4w-create-A4wCreator) | [Contents](Contents) | [Conveyor-Problems](Conveyor-Problems) | [index](index)  

