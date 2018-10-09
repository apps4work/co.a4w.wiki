It's commonly believed that the great innovation that spurred the computer industry was the invention of The Computer.

Yet surprisingly, that's not true.

[Charles Babbage](https://en.wikipedia.org/wiki/Charles_Babbage) (26 December 1791 – 18 October 1871) invented the computer and many  of the concepts of software programming.
Folks like [John Von Neumann](https://en.wikipedia.org/wiki/John_von_Neumann) and [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) did a lot with the theory of computer. But Charles Babbage made his computers out of wood and they didn't work very well. 

It was the multi-million-dollar, building-sized monstrosities that manifested an actual real computer that kick-started the computer industry.

And even then, programming was almost irrelevant.

I picture the early computers as the Colossus in [The Hitchhiker's Guide to the Galaxy](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy) with the white robed servants being the programmers, who programmed the Colossus with a single question which (spoiler alert) had a bug in it.

This was undoubtedly the right perspective of the early computers. As an undergraduate, I stayed up at night to get the opportunity to feed my punch cards to the computer in order to consume my daily allowance of 5 seconds of computer time. My programs had bugs in them too. I would fix my bugs or change them into new bugs and in the small hours of the next day get another 5 seconds of computer time to make a second attempt.

We served the Colossus.

***

But at the same time something different happened to my life.

As a graduating theoretical physicist, I had listened to the head of the Cavendish Laboratory Professor, Sir Brian Pippard, who made it clear that a PhD was a stupid career move. Yet the Chief Examiner for the theoretical physics finals, Professor[^realtitle] Richard Eden, cherry-picked from the graduating class and sold the idea that those who study complex systems should apply the skills to more real life situations. Not that the beginning of the universe isn't part of real life, it's just a not a part of everyday life for most people.

[^realtitle]: Professor Eden was not his correct title. In British universities and most particularly the older ones like Cambridge, 'Professor' was the term used for the guy in charge. At that time, Brian Pippard. The top researchers had the title 'Reader', a significance completely lost on all Americans as American universities use the term Professor for more or less anyone who's not an undergraduate or a janitor. So Richard Eden was only Professor Richard Eden when we were meeting with Americans.


So I joined Professor Eden and two other new graduates as a Founder member of the Cambridge Energy Research group, energy being the part of real life we chose to study because the first major worldwide energy crisis had just happened. 

My PhD is entitled The Structuring of Energy Systems, and I have come to think of systems "holistically". 

As such, it was perfectly natural to me to just think of the OnPointManufacturing Factory as a system. A giant robot controlled by a computer that manufactured clothes. I conceived it as a single whole, in which software was the overarching controller taking action by controlling the appropriate piece of hardware.

Bill and Michael had a holistic view of the parts they were doing. Bills' conveyors are an integrated whole. They take care of themselves. They avoid deadlocks, for example.

The PLC may be an archaic a piece of hardware but Michael's programming of it had no choice but to look at the combination of the conveyors and the control mechanisms as a whole system. 

The cutter vendor and the laser vendor look at their products holistically. 

But each one of them created a _programmed_ system. A hard-wired system. A system that for all practical purposes could be just hardware. They did not create _programmable_ systems. Each system operated in its own scope, but had no view of -- no connection to -- the rest of the parts. For example, Bill's conveyors avoid deadlocks, but will quite happily have totes go around forever without ever completing an order.

And Kirby's view of the role of software was the glue between each of these pieces.  Kirby's view was that given these pieces of what are essentially "hardware", software was the after-thought that wired them together.

That's not how you build systems.
Our problem showed that the approach to systems is wrong.

No-one in their right mind would populate a factory with a collection of machines and operators and hope they organized themselves into a production system.

You'd design how the parts would fit together, and probably hard-wire many design decisions.
You'd add managers and supervisors to organize and monitor the production, and deal with inevitable variations, problems, and changes. 

Those humans are the software that build the hard-wired devices into a system.

In the On-Demand Business, human software isn't good enough. The decisions that those humans make are too frequent, too difficult, and too insignificant for humans to make. And humans are too expensive to do it, even if they could.

The decisions are too frequent because On-Demand implies high degrees of variation and volume.
They are too difficult because they are based on vast amounts of real-time data.
They are too insignificant because each decision affects only a tiny part of the production capacity, although in aggregate they determine the cost effectiveness of the production facility.

Therefore, for an On Demand Factory, the software that composes the parts of the factory must be actual software. Humans can't handle it.

But it cannot just be software that hard-wires the parts of the factory together.
***

Having hardware guys make things they think software will find useful, or things they think software can't do, is a disaster ...

In 1977, I read an IBM research paper on the problems with the S/370 Principles of Operation because hardware guys were driving it. 

The famous Edit & Mark operation: very expensive implementation in hardware, completely useless to software.
Reading between the lines, a hardware engineer saw printed on his bank statement a number like "$1,234.58". Knowing that that's not how a computer stores a number, he designed a single machine instruction - Edit & Mark - that would convert the internal representation into that printed form - insert commas, period, and dollar sign in the right places. The problem, as the Paper explained, was that he did not understand how machine instructions were used. No programmer wrote a banking application in machine instructions (or a symbolic assembler). They wrote it in COBOL, and the COBOL compiler _generated_ the machine instructions. There was COBOL language to compose a number in the required printed form, but no language to tell the compiler to generate an Edit & Mark instruction, and it was essentially impossible for the compiler to deduce from the use of the COBOL language that it should.

The paper proposed designing hardware using actual knowledge of how software is written; to make machine instructions that software needed and could use, rather than something hardware guys thought might be useful.
The essence of what they proposed is that a Computer should be programmable, not programmed.
They proposed RISC (Reduced Instruction Set Computer) architecture, which IBM put in a drawer, and SUN then made billions out of the concept, making IBM an also-ran in yet another sector.

When I criticize [The OPM Factory Design](Conveyor-Mistakes) Kirby ribs me, quite correctly, that I am rewriting history: 
"there was never a need to worry about XXX when the RBT concept was being designed - all we were doing was YYY" and  "hindsight is always so wonderful".  

The latter is what you get to say when you didn't have foresight. 
But foresight is really hard. The foresight that a good programming prospective brings is not that we know what we will need to do in the future, it is that we know that we don't know.
So good system design avoids hard-wiring decisions that may be regretted, and enables - with varying degrees of pain - the system to be programmed to accommodate needs that we have not predicted.
It means we need a set "hardware" that is programmable, not programmed. Soft-wired, not hard-wired.

The On Demand Business - where the consumer will be much more closely connected to the product development; and where consumer needs or whims and the technology that might deliver them will be changing faster, by orders of magnitude, than the old Long-Run business - needs that "program-ability" more than ever.









