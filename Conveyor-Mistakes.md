_If you don't know how to do something better the second time, you weren't paying attention the first time._

***

When you make decisions about a conveyor system, your decisions aren't set in concrete. They are set in steel, and the steel is set in concrete.
That's the number one reason why [Autototes](Chapter-x-Autototes) is a better solution than conveyors.

But the nature of the mistakes we made and those the we just avoided making is educational for the future.

Some mistakes were obvious to me from the start, but I could not summon evidence at the time to justify extra expense to fix them. 
In many cases, it was my programmer intuition that told me it was a mistake, but I didn't know enough about the future to prove that it would be worth fixing.

[Bill Barnes](Bill-Barnes) and I completely agreed on one thing that caused us to completely disagree on the conclusion.

Bill loyally served his client (Kirby). Bill solves problems for his client. He does not spend the client's money on problems that the client doesn't have.

I felt exactly the same way.

The difference was the Bill solved problems using hardware - expensive hardware - and would not spend Kirb's money on hardware to solve a problem that didn't exist.

I solve problems using software. To me, hardware is a set of capabilities that I will compose into a solution for some problem that needs to be solved. What I look for in hardware is what like what mathematicians call "completeness".

Imagine, for example, you were purchasing a four-function calculator to solve arithmetic problems. This calculator could do everything that ordinary calculator can do except that it could not multiply 42325 by 635; just those specific numbers. You tell the salesperson it is defective. He says it is not important unless you can tell him when exactly you will need to multiply 42325 by 635. Which of course you can't, but you would not buy the calculator. Is is not complete.

When I looked at the conveyor system I thought the purpose was to allow the software to move a tote from any place to any other place.

And so I pointed to two points A and B on the plan and asked how my software would get a tote from A to B. 
The answer was always "Why Would you want to?". 
My answer was invariably that I don't know.

As it turned out, there was always a reason. Some special case, or some problem we never knew existed required a tote to go A to B. Of course there was always the solution of having a human pick the tote up at A and put it down at B, but that's not what you want for an automated factory. 
At best it is a very tedious job; at worst it as reliable as a human.
And it causes "creeping manualization".

>sidebar
>"creeping manualization" is phenomenon that when a human intervenes in an automated process, it almost always creates >the need for another  human intervention. Single "helpful" intervention near of the beginning of process can require
>the entire process to be manually.

So the rules that we should have followed are
1. No dead ends. No matter where a tote goes, it should possible for the programming to get it back and so it can do something else with it. You don't want it stuck in a dead end. 
   1. The first dead we built was Shipping. You shipped the product that was in tote; how could you possibly care were the tote goes next? 
Well, it goes back to the start - which is cutting, which Bill and Kirby had thoughtful designed so that they were physically close - but not physically close enough to run a conveyor between them, or at least one that Bill felt worth spending Kirby's money on. A human can take batches of empty totes over to cutting.  

   2. That means the second dead end - actually dead-beginning - was cutting. Why would we ever want to send a tote to cutting, other than the stack of empty totes hand carried from shipping?

   3. Dead ends numbered 3 to 35 were the ribs. Totes for a operator and a machine to work, fall into a "rib" which is a gravity fed shoot that holds five totes. Kirby's purpose for this was sewer motivation. Seeing a stack of work ahead of her would motive her to work faster. I have some issues with that to do with pipeline rules and human communications, but the problem here is the dead end. Having dropped a tote into a rib I could not get it out again. Why would I want to? (There are only two reasons to move stuff: either you want it somewhere else or your don't want it where it is.)
       1. To send it somewhere else, such as a rib with a machine/operator that is available to work, when this one isn't (it's broken or on a bathroom break, etc.)
       2. To get it out of way. The problem may be that the five totes lined up for this machine/operator are not the five totes that are the highest priority for that machine/operator to work on. May bethere were when I dropped them into the queue, but not now that I have an emergency order. My emergency is stuck waiting from 5 sewing operations to be done on less important work. Obviously all totes spends 5 times longer waiting for the the work to be done than the spend having the work to be done. That means that the Factory TAT (Turn Around Time) is up to 5 times longer than it needs would be without the 5-tote-queue.
In the event of a predictable emergency, which is almost but not quite, an oxymoron, the system could drain the queues in preparation for the emergency.
The non-oxymoron part for this is that an emergency tote has to go through many operations, so while it can't be predicted for the first operation, it can be predicted for subsequent ones, and so by the time it gets to the fifth operation after the emergency, the fifth queue can be drained.
I liken this to a modern cities where emergency response vehicles do not blast through red traffic lights. 
Instead the City's "Server" changes the traffic lights in favor of the emergency response vehicles before they get there. They only have deal with the unpredictable behavior of humans. Oh for Driverless cars. 
(There's going to be very beautiful You-Tube videos showing the entire car population of a city clearing a path for a Driverless Ambulance going at 100mph. Also some very nasty videos of a human driving a car into a driverless-car-only zone and causing deaths like a jumbo jet crashing). 
But I digress, that has nothing to do with the factory and the interactions between humans, machines and The Server.
The irony of the "drain the queues" process is that, if the messaging of the full queue works as Kirby predicted, 
when we are trying to get a tote through the system as fast as possible
it will be telling everyone to go slower.

    3. Dead-ends 36 to 39 were not so much a mistakes as a lost opportunity. The backbones delivering totes to he sewer's ribs continued to a dead end after the last rib. This would be where a tote would end if it did not turn down any ribs, which would only happen something went wrong. 
        * The system has multiple levels of failsafe. The server will not send a tote if the ribs was already full, the PLC will not send a tote down a rib if the was full, nor send it down the backbone if the destination rib was full. But timing can introduce error. And of course so can humans. 
        * The rare occurrences of tote ending up at the dead end would be fixed by a human, who would definite do the right thing, or not. Typically they take the tote to where it was going, to "help out".
        * The problem was that the server knew that it missed the RIB - possibly not where it went or why - but since it knows that it didn't go to get the operation done, it will send it again. Then another human intervention is required.
        * This missed opportunity was that underneath to conveyor delivery work to the workstations is the "return" that takes the tote with the operation completed back to the brain to be dispatch for the next operation. 
        * So right under the end of the dead end, was a "Dead Beginning". A mechanism that would drop the tote from the dead end on to the dead beginning would open up many new opportunities for solving problems.
    * Avoiding dead ends allows the Server to operate the factory less cautiously using a general strategy of "I will send it to where I probably will need it, but it is doesn't turn out right, I'll try something else". 
This completely reverses the optimization characteristics. 
    * When the server makes decisions that are irreversible, it optimization is primary on keeping percent of errors as small as possible; avoiding regret.
    * If it can recover from any decisions that they turn out to be wrong, then it's optimization is based on getting the right 80-20 rules has that is it right as often as it can be.
    * For example, the Server will not send another tote to a rib unless if is a sure as possible the the rib will have space for it. That includes calculating whether there is a tote ahead of this one, some where on the journey to the same rib, that will take the last available space.
And because the PLC cant see whether the rib is full until it becomes full, the server has to be pessimistic in all its assumption. 
How long does it have to wait before it can guarantee that the  "rib full" signal is not going to be raised? 
Even though we might know that 95% of the time is wont happen, the server is primarily focused on avoiding the 5% where it will. Without the dead end, it can send the next tote without waiting at all, because in the 5% case tote will come back and can be sent gain.

2. Don't set dynamic values into concrete (or steel). I won this one. This was  [Order Consolidation]
(Order-Consolidation). 
After I bullied Kirby into agreeing to automated order consolidation, he wanted the automation to send the totes to one of several shoots, each of which would hold (as a dead end) a number of totes that made up an order. He wanted some statistics run of on the average size of orders, typical size of orders. 1 piece (1 tote), 2 totes, etc.. 
Of course the automation could route the 1-tote into the 1-tote shoot, and the first tote of the 2-tote order into 2 tote shoot, and when the matching second tote was ready, route to the where first tote went.
Easy stuff.
    * It could even get cute. Send a 2-tote order to the 3-tote shoot if the 2-tote is already in use.
Any programmer will know that is not the hard part. The hard part is all the exceptions. What to do when actual order patterns don't match the fixed hardware. What do I do with the the first tote of a three tote order, if the only available shoot is the two-tote shoot.  
    * Actually I could cute with that. 
I could park the first 2 totes of the three tote order in the 2 tote shoot and then move to the 3-tote shoot when it became available, but getting into hairy algorithms before long (though it would be fun little project), BUT the shoots are dead-ends, so I can't move the totes out.
    * It doesn't take too long to realize that the "shoots" should be joined together in a loop so that any the combination  of orders would fit, and long as total number of totes for all the orders, fitted on the loop. (which, of course, it didn't, but that's a [whole different problem](Order-Consolidation))

1. The next one was a notorious draw. Kirby's new design for order consolidation was a loop - we call it the "packing loop", and it was fed from the Brain (or "sewing loop") when tote was carrying a garment ready to be shipped. 
And you know what question troublemaker-pullin is asked, and the answer. Q; "How do I get a tote from the Packing Loop to the Sewing Loop. A: why would you want to do that? "I dont know."
However I dont know anything about the conveyor hardware or its costs, but I can count. So I counted the number and types of the conveyors units -- all the things that cost money -- and realized that they could be rearranged, without using any more of them, into a pattern where I could send a tote from the packing loop to the sewing loop. So I figured if it didn't use more units, or different units, it wouldn't cost any more, so I didn't need a reason to do it. Kirby and Bill gave in, but then I messed up the communication. 
My solution required that the packing loop and the sewing loop to turn in opposite directions  - was just two intersecting loops one running clockwise and the other running anti-clockwise. But I didn't tell Bill. And he built it, once Kirby authorized it, but had use additional units of conveyors - quite expensive ones - to create a return connection from the packing loop to the sewing loop.
I, therefore, am right blamed for that extra expenditure, and the connection is now notoriously known as **The Useless Connection.** 
But it turns out The Useless Connection is used all the time, and is invaluable asset to the software in solving problems the limited capabilities of the conveyor hardware.  

1. We avoided running into a deadend with Parts and Quality. As originally envisaged conveyors would take totes from cutting, and pause at "Parts" to pick up buttons and things and then go to the RBT system to cycle through the appropriate operations. When done it would go passed "Quality Assurance, and then "Packing" and then "Shipping".

> Confusion warning: "Parts" is an operation in the manufacturing process where buttons, zips, labels, etc are place into the tote for later sewing into the product. It has nothing to do with the [Part Interface](The-Part-Interface).

I persuaded Kirby that "Parts", "Quality" and "Packing" should each be considered as "just another sewing operation" from a topology point of view.
And so "Parts", "Quality" and "Packing" are workstations on a backbone and can be routed to or from anywhere in the RBT system. 

In the first day of operation Quality Assurance rejected a seam. 
Somewhat shocking that no one what prepared for that possibility.
So therefore a tote needed to be routed back from "Quality" at the end of the line to the seamstress to fix the seam.
Unfortunately if QA decided the piece was badly cut (typically the fabric had a manufacturing defect), the tote with the good pieces could not be routed back to cutting to collect a replace for the bad piece.


And, coincidentally, on the first day of the operation, Kirby invented the product which has two different fabrics in. The workflow we had set up wasn't designed to handle products made out of two different Fabrics. Even the highest quality cutter can't handle making pieces of two different fabrics out of the same roll of fabric. 

But we had hemmed ourselves in with the limitations in the tote workflow. I could not send a tote back to cutting to collect the second  fabric. I could not join the contents of one tote to the contents of another. 
    * I could, as it happens cut one Fabric, and send it to "Parts" and then have "Parts" put that fabric into another tote. this worked okay because the second fabric was for pockets and so we have to activate pocket as a part like we create buttons.

1. Storage. To me the conveyor system is a computer that I program to execute operations. As computer it is woefully short of storage - for totes, that is. The Server has very limited capacity to send a tote somewhere just to get rid of it for a while. This manifests itself as a limited ability optimize flow through the manufacturer. Too frequently the Server encounters work on totes, not because they are right ones to work on, but because it has to get them out of the way. 
There are good reasons for the limitation: mainly cost. Conveyor space cost capitals and operating it consumes expense. 
This one of the reason why the dead ends at the end of the ribs are a lost opportunity. If joined to the returns, the server could send totes on round trip, just to get them out of the way. The conveyors and already paid for and operating.

1. Merging the contents of two totes. The single most obvious operation that is missing from the set of "tote-operations" the server needs is the ability tip the contents of one tote into another, under control of the Server. 
    * for example, this solves the "re-cut a piece" problem and multiple fabrics per garment. 
    * It overcomes the limitation that a non-empty toe cant be sent to cutting. Cutting the extra pieces and then the server routes the tote to extra pieces to be tipped into tote with the rest of the garment.
    * It ameliorates the Order Consolidation problem, because a single tote can physical hold all of the garments in almost all orders. So the server could accumulate all the garments in a order and send one tote to shipping, instead of a line of totes. This means that the avaiable storage capacity is used more efficiently and the that ORder Consolidation controller has to step in less frequently, and therefore override all other optimizations less frequently.

But merging totes also depends on gettting the emptied tote back cutting for reuse, and we can't that automatically.

My general observation about the design is that by looking at it from the hardware point-of-view - where the hardware is considered the solution the problem, and hardware cost is the number one optimization parameter, you cut the software's ability to solve problems. And the effect of multiple cuts is that you hem the software to pint that it can do almost nothing about problems.

This may have made economic sense thirty years ago. 
It does not make sense today, and definitely not for an On Demand Manufacturing Factory.
This is why I highlight [Hardware Mindset](Hardware-mindset) in the Garment Industry.

Just for fun, I designed the [Ideal Conveyor Based On Demand Factory](Ideal-Conveyor-Based-On-Demand-Factory) using the lessons learnt from the first one. (Even though [Autototes](Chapter-x-Autototes) are obviously  a better solution.)

It is entirely analogous to the problem of garment industry software. 

***

My overall conclusion from this experience is that the workflow that we truly believe is right, is not. 
Actually the words "I truly believe in" should always be seen as a red flag. "Believe" means I don't "know" - usually because have facts or evidence, and so I truly believe means "I truly dont have any facts or evidence".

But the problem is less with devout belief, and more with the absence of questions. I never asked "when would we need to send a non-empty tote to cutting?". I never asked, in 2000 on visit to NYC, "Should we visit the World Trade Center Towers _while they are still there_?" because of "will they would be there next year?" occurred to exactly nobody. 
We Humans more shocked answers to questions we didn't ask than by questions we asked but got the answer wrong.

Of course one could divide design a factory with a fixed workflow without the unnecessary expense and complexity of RBT and its computerized control system, but that wasn't our goal I'll go was to create an on-demand at manufacturing facility and On Demand is all about variation and product. 

To assume that we knew the workflow in advance was unwise.

Much of the established garment industry is obsessed with work flow.  they truly believe that there is one way to do it it's the way they do it it's the only way to do it and it'll always be done that way. 

When's that belief is translated into a data flow system and into software supporting that data flow a day to flow that is hard coded to the one and only workflow it makes it near impossible to innovate in the system. New smart software will change the workflow it will require information about the product at times and places where that information is not today available. 

> fixme dictation garbling

The a4w system and the concept of apart addresses that problem. 

The part is the software equivalent of the tote. The part is where any of the operations can find information about the product that's being developed and the part is where they put the information about the product that's being developed so that the next operation that needs it knows where to find it. this is just like the way that the operator is in the machines in the manufacturing facility know that everything about the product they're making is in the tote and when they've done something to it or added something to it they put it in the tote.

To add an operation in the manufacturing facility is simply to Route the totes to the workstation where the machine and operator performs that operation. 

To perform an operation on a part the parts is handed to the algorithm for it to perform the operation and it returns apart with the added or enhanced products.

I'll Skillz optimization in the factory depends on having operators or machines dedicated and efficient at a particular operation. That reduces development expense the training cost of an operator the design of a machine.

Applications for work are software functions that perform a limited job they're good at doing one thing.

that reduces the development cost it simplifies the software it broadens their ability it's dramatically increases the return on investment.




























***
[Prev: Conveyor-Problems](Conveyor-Problems) \| Conveyor-Mistakes \| [Next: Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory)  
Referenced by  [_book](_book) | [Contents](Contents) | [Conveyor-Problems](Conveyor-Problems) | [Hardware-mindset](Hardware-mindset) | [How-Software-Works](How-Software-Works) | [Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory) | [index](index)  

