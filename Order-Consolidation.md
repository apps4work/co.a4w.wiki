
[Bill Barnes](Bill-Barnes), the veteran of the Ingram and LSI conveyor system, and the honcho for OPM's hardware engineering told me, emphatically, that "Order Consolidation is always done by Humans".

I have a fairly deep education is physics, a slim education in law, and some in economics, but I can't find any law of physics, law, or economics that says "Order Consolidation must be done by Humans".

But there is a law (or there should be) "Don't ignore the advice of people who have been doing something successfully for years and not got fired". .... at least not until you have figured out what they are talking about.

So, naturally, I ignored his advice. I twisted Kirby's arm to build a conveyor system capable of doing automated order consolidation.  
I also built an emulator of the conveyor system so that I could find out whether it worked. And I did find out. And it didn't work.

Unfortunately Kirby didn't wait for emulator before building the real thing. 
(And, anyway, he wanted an emulator that would show CGI of the working system; 
I wanted an emulator that would do math and prove something.)

My emulator deadlocked soon after I first ran it, which was just a few days before the real system deadlocked for in exactly the same way.

## Deadlocking
![deadlock](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQbimCwysYL20VFu2voqcN6L-iNk59-k-NnC0q6ZUmKprigY8lb)
A simple example of a deadlock would be circulation totes on the [brain](OPM-Terminology---Naming the beast) being prevented by totes entering the brain. It deadlock because it cant get rid of totes. This is why roundabouts in Europe
give precedence to cars that are already on the roundabout over those trying to enter. 

One of Bill Barnes skills is designing conveyor systems that don't deadlock. Obviously that simple brain deadlock is handled like a roundabout. But the complex interconnecting conveyors create far more, and more subtle, opportunities for deadlock, all of which are prevented by Bill's design and [Michael's](Tribute-to-Michael) PLC programming. (Thank you, Bill and Michael).

## So Why did it deadlock?
The core problem is that the totes aren't independent of each other. As far as Bill's engineering and Michael's programming is concerned each tote is independent and should flow around the conveyors to their server-determined destinations without deadlocking, or crashing.

But totes are part of an order, and an order isn't complete until all of the parts are complete.

The problem was Order Consolidation: accumulating all the totes that make up an order, before sending the order, the whole order, and nothing but the order, to shipping.
My clever automated order consolidation deadlocked the factory.

Except that it didn't, but it looked like it did.

It looked like the problem was in order consolidation. It looked like we had bungled the calculation of the number of totes we needed to store that were for incomplete orders. 
From which I deduced a few things:

1. Almost any problem in the factory can be apparently solved by getting more totes.

1. Whenever the factory operations staff are calling for more totes, they usually aren't solving the problem.

1. The reason that _"Order Consolidation is always done by Humans"_ is that humans don't have a hard limit on the number of totes that they can store. They can always find a nook or cranny to stuff another tote in. Whereas the automated system had a hard limit. It can store N totes; it can't handle N+1.

1. The one problem that getting more totes does not solve, is actually finishing and shipping orders. More totes just increases the amount of unfinished orders. With an automated work dispatching system the system produce more and more incomplete orders for ever ... just like my emulator did when I gave it an infinite supply of totes.

I have noticed a pattern of behavior of the factory operations staff: They look at problems. They study problems. They try to figure what is causing the problem. This is not always the right thing to do.

An example:
> fixme sidebar the example

Totes that were on the brain and supposed to be diverted on to a rib, were either not being diverted or crashing into another tote and blocking the conveyor. The staff studied the divert device in detail. They looked for obstructions preventing the smooth flow of the totes. They found everything apparently operating as it should. They were baffled.

I looked at the problem differently. There were two totes crashing into each other (and jamming the flow) because there were two totes close enough to crash into each other (Well Duh!). Being too close together would prevent the divert accurately sending the right tote down the rib. It can't see the difference between two totes.

So I why are the two totes too close together, or more usefully, what mechanism is supposed to keep them apart. So I look back in the process to find a problem that is causing the symptom. The staff's natural inclination is to intensely study the symptom.  The preceding process is the bar-code reader, but it can't function on totes that are too close together. A closely following tote can hide in the laser-shadow of the tote in front. There is a failure mode in conveyor systems called "Mule Training" where an unlimited number of totes can successively hide in the shadow of the one in front.

So the bar-code reader wasn't the cause of the problem, it was a victim of it. 
So I look back in the process to find the mechanism that keeps the totes apart for the benefit if the bar-code reader. This is an accumulator that is controlled by the PLC to release totes at no less that a certain fixed interval so that the reader can see each tote as a distinct bar-code. It was letting two totes go together. So it was the problem? No, it was letting totes go because the waiting tote got hit by an incoming tote. The meant the accumulator behind the wait point was not working correctly, which turned out to be because it had a stuck mechanical part that was not stopping the totes when it should.

> fixme end side bar

So instead of looking the failure in the Order Consolidation process, I looked back up the factory process to find what is giving order consolidation a hard time. 
And I found the real problem.  
And like all problems the answer is completely obvious, once you have found it.

> fixme sidebar. I once lost my wristwatch. I found it six months later in the weeds by a gate, most likely having been knocked off by the lead-line of one of the handful of horses I regular lead through that gate. Of course my wife asks "Why didn't you look there first?"
> end sidebar

And the problem is that orders obey the rule of pipeline. "What goes in, is what comes out", or in this case, what does not go in, does not come out. What was not coming out is "completed orders", and that was because completed orders weren't going in.

Picture this, for example. We have a backlog of orders some of which contain garments in different colors (different fabrics), say Blue and Red. The cutting is most efficient in fabric utilization if it does lots of same fabric together. The cutter throughput is better if it avoids fabric changes (mounting a different roll of fabric takes time). Sewing machines throughput is better if we avoid thread changes.
So all the factory throughput optimizations favor keeping doing blues and delaying reds until later. Even "promised dates" don't break the optimization if they are all the same.
So the manufacturing part of factory works at maxmimum speed spitting out blue garments into order consolidation, who is getting drowned in blue garments while  hoping that some day someone will send a red garment so that it can finish an order.

Therefore the factory planner (software!) has sometimes to put aside some or all its optimization in favor of scheduling work simply to finish orders.

The [Order Consolation Controller in the OPM Ingestion Process](OPM-Ingestion-Process) monitors plans predicting how many incomplete orders are "in play", and, when necessary alerts the plan, overriding all other considerations including human direction, in order to prevent Order Consolidation being overwhelmed and the factory deadlocking. 

And so we actually ship orders.
































***
[Prev: OPM-Ingestion-Process](OPM-Ingestion-Process) \| Order-Consolidation \| [Next: Chapter-x-On-Demand-in-the-Book-Industry](Chapter-x-On-Demand-in-the-Book-Industry)  
Referenced by  [Contents](Contents) | [Conveyor-Mistakes](Conveyor-Mistakes) | [index](index) | [Levels-of-Automation](Levels-of-Automation) | [OPM-Ingestion-Process](OPM-Ingestion-Process)  

