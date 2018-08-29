> fixme
including ref back to [Order Completion controller](Order-Consolidation) in {here](OPM-Ingestion-Process)

[Bill Barnes](Bill-Barnes), the veteran of the Ingram and LSI conveyor system, and the honcho for OPM's told me, emphatically that "Order Consolidation is always done by Humans".

I have a fairly deep education is physics, as slim education in law, and some experience in economics, but I can't find any law of physics, law, or economics that says "Order Consolidation must be done by Humans".

But there is a law (or should be) "Don't ignore the advice who have been doing something successfully for years and not got fired". .... at least until you have figured out what they are talking about.

So, naturally, I ignored his advice. I twisted Kirby's arm to build a conveyor system capable of doing automated order consolidation.  
I also built an emulator of the conveyor system so that I find out whether it worked. And I did find out. And it didn't work.

Unfortunately Kirby didn't wait for emulator before building the real thing. 
(And, anyway, he wanted an emulator that would show CGI of the working system; 
I wanted an emulator that would do math and prove something.)

My emulator deadlocked some after I first ran it, which was just a few days before the real system deadlocked for exactly the same reason.

## Deadlocking
A simple example of a deadlock would be circulation totes on the [brain](OPM-Terminology---Naming the beast) being prevented by totes entering the brain. It deadlock because it cant get rid of totes. This is why roundabouts in europe
give precedence to cars that are already on the roundabout over those trying to enter. 

One of Bill Barnes skills is designing conveyor systems that don't deadlock. Obviously that simple brain deadlock is handled like a roundabout. But the complex interconnecting conveyors create far more, and more subtle, opportunities for deadlock, all of which are prevented by Bill's design and [Michael's](Tribute-to-Michael) PLC programming. (Thank you, Bill and Michael).

## So Why did it deadlock?
The core problem is that the totes aren't independent of each other. As far as Bill's engineering and Michael's programming is concerned each tote is independent and should flow around the conveyors to their determine destinations with deadlocking, or crashing.

But totes are part of an order, and an order isn't complete until all of the parts are complete.

The problem was Order Consolidation: accumulating all the totes that make up an order, before sending the whole order, and nothing but the order, to shipping.
My clever automated order consolidation deadlocked the factory.

Except that it didn't, but it looked like it did.

It looked like the problem was in order consolidatioin. It looked like we had bungled the calculation of the number of totes we needed to store that were for incomplete orders. From which I deduce a few things:

1. Any problem in the factory can be apparently solved by getting more totes.
1. Whenever the factory operations staff are calling for more totes, they aren't solving the problem.
1. The reason that "Order Consolidation is always done by Humans" is that humans don't have a hard limit on the number of totes that they can store. They can always find a nook or cranny to stuff another tote in. Whereas the automated system had a hard limit. It can store N totes; it can't handle N+1.
1. The one problem that getting more totes does not solve, is actually finishing and shipping orders. MOre tote just let's increase the amount of unfinished orders. With an automated work dispatching system the system produce more and more incomplete orders for ever ... just like my emulator did when I gave it an infinite supply of totes.





***
[Prev: OPM-Ingestion-Process](OPM-Ingestion-Process) \| Order-Consolidation \| [Next: Chapter-6-The-Part-Interface](Chapter-6-The-Part-Interface)  
Referenced by  [Contents](Contents) | [index](index) | [OPM-Ingestion-Process](OPM-Ingestion-Process) | [Order-Consolidation](Order-Consolidation)  

