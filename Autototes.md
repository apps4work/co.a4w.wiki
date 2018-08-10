
Conveyor belts as means to flexibly move WIP among production operations leaves a lot to be desired.

1. They aren't scaled for the problem.

2. They are noisy, heavy engineering, high energy consuming industrial dinosaurs. In particular they consume energy and produce noise and wear out themselves, even when they are not achieving anything useful. While it is physically possible to stop the conveyors, or sections of conveyors, when they have nothing to do, the act of starting requires klaxon warnings that will drive the humans in the factory nuts. They are huge in comparison to their payload, and the concern large amounts of floor space because they cant turn abruptly.

3. Almost every point on them and every physical item (eg rollers, diverts) is single point failure for all or a substantial part of the factory.

1. They are inflexible. A Conveyor goes from A to B; that nevers changes. A branch in the flow of work has to be pre-engineered by expensive diverts. 

The obvious implementation is "autototes". WIP carried by an Autonomous Guided Vehicle (ie computer controlled moving totes). We expect such devices to primarily fix the "flexibility" problem. An AGV can be instructed to go from A to B, regardless of whether or not that journey has even been done before, for any A, B  that has been defeined to the system, or, perhaps, learnt by it. The computer control system would have flexibility to take WIP to where it's needed, limited, as it happens, only by ['Traffic Management'](AutoTote-Traffic-Management).
That would include just telling the device to go to sleep where it is, until the control needs to go somewhere. I feat that cannot be achieved with a tote of a conveyor.

The problems with all existing implementations of AGVs are:

1. They aren't scaled for the problem. They carry 100 times the payload that we need, and their intended product development is that the next version will carry 1000 times more payload than we need.

2. They are either very high tech devices that deliver the payload to a position with high accuracy, or they are low precision that expect a human intervention at the beginning and end of their journey. Typically they are " intended operate in a highly dynamic environments and have sensors and smart software to let them do it.



1. While in principle it does not matter that they have payload capacity way beyond our needs, more precision beyond our needs, nor smarts & sensors beyond what is needed in a controlled factory environment, these things make them expensive, and that matters.

1. They are expect to be low-volume products and are therefore a high priced. A low-volume product carries a high amortization of the fixed costs in its unit cost, and therefore the cost a lot. And since the cost and price is high, they are low volume devices. Essentially a self-fulfilling decision.

1. Because they are expensive there would be only a few in the factory. 

1. Having only a few, mean they would be points of failure, if not single points of failure. Because they are expensive, having a few spare AGVs in case one breaks would be uneconomic.  THis means they have to be very reliable; which makes them more expensive.

1. Having a bunch of them sitting recharging their batteries would be economically painful. Which means their battery system needs to higher capacity (which typically means their motors need to be high powered to carry the extra batteries - a rapidly diminishing returns).

1. Having only a few they would be the limiting factor of the factory. It would expensive to have an AGV sitting waiting for an operation to be performed. It would be better for AGV to deposit the work item and go do something else. But existing AGV are either high precision (ie. expensive) depositors, or require  human to load and unload payload.

So we envisage a new breed of AGV, an "Autotote", something that owes more to a Rumba than a Kiva:

1. It is a high volume product. Priced so that people will buy a lot, so that its devcelopment costs of amortized over a large number of units. (Which implies and requires that it fulfils a high volume need).

2. It is at the low end of all goals. It carries a relatively small payload; it positions with accuracy of inches not microns; it requires a relatively control physical environment.  It is reliable enough, but cheap enough to have a bunch spares for when it breaks or when it needs to charge its battery.

1. A questionable design point is whether it can pick up and put down its payload without human intervention. This is largely a matter of price.  It is somewhat a matter of size. If the goals is to have a 100 totes sit in the corner and do nothing until they are needed, they need to be cheap and pack into space well. If they are cheap enough that they can hang around waiting for human intervention, then may be they dont need pick up /put down capabilities. 






***
[Prev: Apps-For-Work](Apps-For-Work) ************** Autototes ************** [Next: Canonicalization-of-Data](Canonicalization-of-Data)  
Referenced by [A4W-is-a-"portable-object"](A4W-is-a-"portable-object")|[A4W-Managers](A4W-Managers)|[A4W-Technical-Structure](A4W-Technical-Structure)|[An-A4W-file](An-A4W-file)|[Apps-For-Work](Apps-For-Work)|[Canonicalization-of-Data](Canonicalization-of-Data)|[Changing-Style-Size](Changing-Style-Size)|[co-a4w-create-A4wCreator](co-a4w-create-A4wCreator)|[Contents](Contents)|[Converting-Measurements](Converting-Measurements)|[Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects)|[Economics-of-Software](Economics-of-Software)|[eco-systems](eco-systems)|[Everything-is-a-NVH](Everything-is-a-NVH)|[Exception-Handling](Exception-Handling)|[Extending-Parts](Extending-Parts)|[Function-Part-Piping](Function-Part-Piping)|[Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work)|[Glossary](Glossary)|[Hardware-mindset](Hardware-mindset)|[History-of-the-name](History-of-the-name)|[Home](Home)|[How-To-Get-Paid](How-To-Get-Paid)|[implementation-notes](implementation-notes)|[JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)|[Leaving-Money-on-the-Table](Leaving-Money-on-the-Table)|[Making-an-A4W-a-service](Making-an-A4W-a-service)|[Making-Web-Application-Server-STP-Aware](Making-Web-Application-Server-STP-Aware)|[Mutability-of-Parts](Mutability-of-Parts)|[On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory)|[On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers)|[On--Demand-Pipeline-Math](On--Demand-Pipeline-Math)|[Open-Product-Licence](Open-Product-Licence)|[Part-Diff](Part-Diff)|[Part-Factory:---creating-a-part](Part-Factory:---creating-a-part)|[Priming-The-Pump](Priming-The-Pump)|[Programming-System](Programming-System)|[Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions)|[Technical-Characteristics-of-ValueType-objects](Technical-Characteristics-of-ValueType-objects)|[Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)|[The-Billion-Dollar-App](The-Billion-Dollar-App)|[The-Digital-Product](The-Digital-Product)|[The-Garment-Industry](The-Garment-Industry)|[The-On-Demand-Business](The-On-Demand-Business)|[The-Part-Interface---Changing-a-Part](The-Part-Interface---Changing-a-Part)|[The-Part-Interface---Details](The-Part-Interface---Details)|[The-Part-Interface](The-Part-Interface)|[The-Part-Interface---Overview](The-Part-Interface---Overview)|[The-Part-Interface---Principles](The-Part-Interface---Principles)|[The-Production-Process-diagram](The-Production-Process-diagram)|[The-Project](The-Project)|[Traversing-a-Part](Traversing-a-Part)|[Types-and-Schemas](Types-and-Schemas)|[Use-Cases](Use-Cases)|[Utilization-of-Programming-Talent](Utilization-of-Programming-Talent)|[ValueTypes](ValueTypes)|[VDY-3D-file-parsing](VDY-3D-file-parsing)|[We-Can-Do-Better](We-Can-Do-Better)|[Why-we-Might-Succeed](Why-we-Might-Succeed)|[Writing-a-Mutable-Part](Writing-a-Mutable-Part)|[Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch)|[Writing-a-Part](Writing-a-Part)|[Writing-a-Part-Wrapper](Writing-a-Part-Wrapper) 

