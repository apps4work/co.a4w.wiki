Whole file automatically generated on Thu Oct  4 16:02:04 EDT 2018. Do not edit it
# FILE:[Home](Home) 
<center style='page-break-before:always'>
<h1>The On-Demand Business</h1>

_How Apps For Work revolutionize Physical Product Development_

by

[Dave Pullin](Dave-Pullin)

and

[Kirby Best](Kirby-Best)


![lets get in a consultant](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvCcOGX5zd3jEq-FSpd-6ZMWZenYJxTzveVKbnCzdnAH-nco3ktw)
</center style='page-break-after:always'>

***

## Start Here; Read This First: How do you take your book?[^1]
[^1]:comment The point of this section is to address Kirby's issue that there are many different audiences interest in different aspects of what we are doing and don't care about other aspects. So this section is to steer them as fast as possible to the right part of the book, rather than have them read it as a novel, and get disinterested. The web page version uses links; the physical needs some other clear mechanism. (page references, and other ways of making it easy to find. Big Pictures, Big Titles, page colors, Tabs ...), and the links we have should be automatically translated into the content (each page numbers) for the physical book. It is really important that once we have triggered someone into opening the book, that they find what triggered them easily, and find that it is consistent with what triggered them.

This is an On Demand Business book so we intend to deliver _What you want, How you Want it, When you want it_.

You can read the book from beginning to the end following to prev/next links a the bottom of the page in the online version, swipe the page on your e-book, or use a manual page turner for the dead tree edition.

Or you can follow the links [page references] so that you can quickly get to the bits that interest you. If you are a link follower, you might find the on-line version easier. 
It is at [http://apps4work.info/book](http://apps4work.info/book). 

If you get the wikipedia-problem, come back and read it in the sequence we hope makes most sense. You can see that [here](Contents). 

Or you can take it [a la carte](index).

Or just [read on](The-Story-in-One-Page) ...


>sidebar 
>## The Style of This Book
>![The style of this book](http://stayviolation.typepad.com/.a/6a00d834515bc269e20133f48f98a4970b-pi)
>
>***
>![](http://news.blr.com/app/uploads/sites/3/2011/08/Dilbert1.jpg)




















































# FILE:[The-Story-in-One-Page](The-Story-in-One-Page) 
This page is the best one-page version of the whole story that we can write. It links to the chapters for more detail, and each chapter starts with the best one page version of that chapter, with links to the content of the chapter for detail. And each detail page links back to the big picture pages for someone who dips into the book and finds the content without a context.

### [The Problem](Chapter-1-The-Problem)

We had a problem with automating manufacturing. Even though we used the best tools in the industry, it was nearly impossible to get them to do the automated manufacturing we wanted. 

We discovered this was not because the tools weren't suitable for their customers' business but that we are in a different business.

We are in the On-Demand Business - high-volume unique products, and not the long run business of high volumes of identical products - and the On-Demand Business demands a degree of automation that isn't necessary in the long run business. But not only does the on-demand business demand the automation, the automation of manufacturing requires the value that On-Demand Business brings to justify economically of the cost the automation.

Our problem is how to get the existing industry to grasp the On-Demand Business opportunity and to retool to be able to take advantage of it. That may not be _your_ problem. Just because there is a problem does not mean you have to solve it. 

### [The Opportunity](Chapter-x-The-On-Demand-Business)
Just because there is a hole in the market doesn't mean there is a market in the hole.
Is there a market for on demand products? Is there a market for on-demand garments?

Is the American Consumer patient and willing to put off gratification to a future date? Does the appearance of clothes matter to the wearer? Does it matter if they fit? Do humans really come in just a small set of sizes, defined by a single word or number? Does one-size really fit all? 
Are people okay with wearing the same style outfit every day? Is it okay for a woman to be wearing the same outfit as another woman in the same party, meeting, or wedding? Is last year's fashion okay this year? Does the consumer want today's fashion today?

Yes, emphatically, there is an opportunity for On-Demand garments. And we suspect it is true of many other segments. This is an opportunity worth pursuing and, therefore, the problem is worth solving.

This creates a dilemma for the incumbent tool providers. They can ignore the On-Demand Business, they can do economically unjustifiable automation for the long run business, they can hope to stem the wave of algorithms or they can lead the way into it, or just come along for the ride. Our solution gives them the best chance of not being left behind.

### [The Solution](Chapter-2-The-Solution)

The solution we choose is an open, competitive Marketplace for tools. This is in contrast to the current closed, limited marketplace for tools which cannot keep up with the technology's advancement, and cannot embrace and exploit the power of algorithm writers nor support the needs of the  with the algorithm writers, or for them to prosper.



We show how existing software technology can be used to the benefit of both the existing tool providers and new algorithm providers, to the benefits of product developers and manufacturers and retailers, and ultimately to the benefit of the consumer.

### [The Project](Chapter-3-The-Project)



The Project is the means by which we can bring this to fruition. At its core it depends on the network effect, and in particular the benefits that algorithm providers can bring to the product Brands who are the data providers and data consumers. Making data available for algorithm writers to experiment with to develop successful algorithms and to prove them, is the best way for data providers and consumers to have better products. 

### Technical Details

The technical details involve a relatively simple programming interface in a singular programming environment (JVM/WAS) that abstracts away the problem of where the data is coming from and the formatting of that data at the primitive level. it is a programming interface that speaks the same data structures as are in a JSON string.

It is a programming interface, and not a file format, because the problem is programs talking to programs, and the solution to problems, including those inherent in Data File formats, is programs talking programs.
But the program can be manifested as file which makes did easy for people and systems to evolve from current practice to the future systems. 

Our system is essentially the wrapping of data sources in an abstraction analogous to JSON, which is a sufficiently comprehensive data structure to handle any current or future data format. 

Our solution is not Magic. It does not instantly make any program be able to speak to any other program.  
In particular programs can only work on data for which they understand  the semantics. Not just the values of primitives but the schema in which primitives are compounded into higher sematic objects.
This schema problem is potentially an infinite problem, since there is always more semantics that could be understood. 

Our solution breaks down the infinite schema problem into a series of finite schema problems starting at the most primitive JSON data types, through to any level of high semantics in the form of what we call typed JSON, which means schema names at any level of the hierarchy within the JSON.  It breaks down the infinite problem into a series of finite problems that we can be solved independently by interested participants, and where conflicts exist it can be solved in the only way that computers can solve complex which is with a program to translate one to the other.

We chose infrastructure so that putting together these various programs that achieve schema transforms and algorithmic results can be made as simple as I've got an app for it.
The same core technology that runs apps on Android is used to run Apps for Work. The difference is that Apps For Work primarily run on a work computers/servers with an interface to a human, when necessary, using is a browser. 

In the same way that having Apps work on the phone was not an accident but requires the design of some rules to make it work, we propose rules to make Apps for Work work. There is no huge invention: little more than drawing the lines on a existing road to establish Lanes so that they can be used efficiently and effectively and avoid head-on collisions.  The technology demands that the Apps for Work makes would be very challenging but it's all been done, and is supported by major software organizations; it is battle-tested over the last 20 years, and, if it matters, it is available in versions that are free and open source.

We have a new way for software, specifically for algorithms that add value to physical products specifications, to appropriate value  for their software, and for that software and other products in the supply-chain traditionally hidden from the consumer, to enter a vigorous, value-based, consumer-centric marketplace.

We explain [the Part Interface](Chapter-x-The-Part-Interface) and [Apps For Work](Chapter-x-Apps-For-Work) in simple language for you to explain to your boss, and in the details you need to evaluate it and even write code.



### [The Garment Industry](Chapter-4-Apps-For-Work-in-the-Garment-Industry)
Our initial focus is the [Garment Industry](The-Garment-Industry), since we built our own [On Demand Garment Manufacturing Factory](Chapter-5-The-OnPointManufacturing-Factory), but we have good reason to believe both that it's a good place to start and that the problems and solutions we discuss are applicable to wider industries, and to the physical product development and manufacturing industries in general.

## Conclusion
This is an opportunity for product developers and for those who provide the tools for product developers and for software creators. It is an opportunity that is well suited to the state of the technology and to the desires of the consumers. It is an opportunity just begging to be taken.

We describe how early adopters are making contributions to the creation of the network effect, be they data providers, tool providers, or algorithm providers. This is a value-feedback loop among those players, but also one that will offer significant first-mover advantages.

There are the opportunities for software, for a [better utilization software talent](Utilization-of-Programming-Talent), and better way for [software to make money](Getting-Paid-for-Software), have no specific dependence on the Garment industry, since [the Part Interface](Chapter-x-The-Part-Interface) and [Apps For Work](Chapter-x-Apps-For-Work) do not. There are many opportunities for software to get a leg up that are 
[Garment specific](How-to-write-Software-To-Design-Clothes-in-3D), 
or [general purpose](Priming-The-Pump), 
into open physical product development where the generality of the Part Interface will returns on investment across all industries.
# FILE:[Chapter-1-The-Problem](Chapter-1-The-Problem) 
We hit a problem in automating some manufacturing; a small problem in the grand scheme of things, but [a big problem for us](Our-Small-Problem).
We cobbled together a solution, while wondering why everyone else in Automated Manufacturing wasn't having the same problem.

Kirby's expansion of his small garment business into a US-based automated manufacturing facility showed problems in the available tools for automating manufacturing, and that the market was not ready for the business Kirby had in mind. It seemed that a generation of software innovation had by-passed by the garment industry, possibly because it didn't need it. But industry is aware of the problem and debate disruptors - maybe Blockchain or IoT - but we diagnose the problem as the lack of systems approach to holistic problem of garment design and manufacturing.

When we looked at the bigger picture, our place in it, and the problem we had, we found many more problems in the industry, and a great opportunity - for [the On Demand Business](Chapter-x-The-On-Demand-Business) 
and for [Software Engineers - The Billion Dollar App](The-Billion-Dollar-App) - provided we could solve that same problem.

At the core the problem is that the industry isn't doing Automated Manufacturing right, in spite of much talk about [The Digital Product](The-Digital-Product); it isn't addressing [the right problem](The-Big-Problem) the right way; 

It is an industry that thinks in terms of the "first round" of technology introduction - [the hardware mindset](Hardware-mindset) - and has yet to grasp the software revolution.

Software is different. It has [different economics](Economics-of-Software) in that it scales better than anything else while its development costs suffer from vicious dis-economies of scale.

The absence of software centric systems approach means industry is [way behind in its product development process](We-Can-Do-Better). 
It optimizes it's supply-chain, rather than supplying what the customer wants.
It conceals [value in the supply chain](Value-in-the-Supply-Chain), and as a result the industry is [leaving money on the table and consumers unsatisfied](Leaving-Money-on-the-Table).

But software has it's problems too. We have an inefficient, unsociable, awful  [utilization of programming talent](Utilization-of-Programming-Talent), 
and [terrible tricks for software value appropriation](Getting-Paid-for-Software).

And 
[IMHO The Industry Garment designs clothes the Wrong Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way).

And solving these problems creates a new problem: [The Incumbent Dilemma](The-Incumbent-Dilemma)







































































# FILE:[Our-Small-Problem](Our-Small-Problem) 
We hit a problem in automating some manufacturing; a small problem in the grand scheme of things, but a [big problem for us](The-Big-Problem). 

[Kirby](Kirby-Best) and I had been working together for ages, so when he decided to turn his little cottage industry manufacturing company into a serious manufacturing plant, he asked if I would 'do the software'. No big deal. He had purchased the industry-leading automation hardware and he just wanted me to do the software to join it together. I didn't think it could be much of a problem given the best working tools.

Prior to this, I had written Kirby's website that accepted customer orders, organized them, and delivered them to the production ladies as a list of work orders. Each work order contained a list of which patterns the cutter (a person with scissors and a stack of cardboard patterns) should cut from a particular color of cloth, and a checklist of the operations that sewers had to do to construct each garment in the work order.

So I had already automated customer-order through to entry of the production system, but from then on it was humans following instructions.

Now we had a fancy top-of-the-line high-speed numerically-controlled cutter, and the guy with scissors was out of a job, (or so we thought). And we had a fancy laser for the [pick problem](The-Picking-Problem).  Kirb just needed me to give the cutter the instructions as what to cut, like I had for the person with the scissors; and to give the laser the instructions to drive the picking. Of course the numerically-controlled cutter didn't use cardboard patterns; it required numbers.  So he bought the cutter vendor's pattern software and his designers recreated the cardboard patterns as digital patterns.

And the big innovation of Kirby's factory - [the RBT system](The-RBT-System) - just needed to know where to send totes.

So my job was simply to join the parts together. All but the RBT system being bought from the same vendor, the leading integrated Automation company.

That was the small problem. It should have been a weekend job; maybe a week.

It turned out to be a big problem. It took thousands of hours of programming to make it work. 

And it took several years of swearing at the vendor.
 
I could not fathom why the top vendor manufacturing automation in the industry had neither the products nor the expertise to support our manufacturing automation. Why they didn't understand the needs of their customers or the business they were in?

It turned out that they did.

They understood the needs of their customers and the business they were in, and had products and expertise to support them.

But it turned out that we weren't in **that** business.

From the very outset, we were in the the **On Demand Business**. Our customers ordered garments from one of our websites, choosing among millions of "SKUs" and then we made the product for them, the way they wanted, when they wanted it, after they had purchased it.

I use quotes around "SKUs" because the term means "Stock Keeping Unit" but we never had any stock. We had tens of millions of "SKUs", the majority of which had never been made, but not a single item in stock. 

While the steps you go through to actually make a garment in On Demand Garment Manufacturing are the same as in Long-Run Manufacturing, and even are the same as in 1-Off Garment Manufacturing, the _cardinality_ is very different. And that means the automation needs are very different also.

I'm not talking about the obvious cardinality differences  with 1-Off manufacturing. My Mom was in the 1-Off garment manufacturing business. A Singer sewing machine was all the automation she needed. These days, there are $15,000 PFAPF sewing machines for the hobby 1-off garment makers. And there's a recent fashion trend to put numerically-controlled cutters in 1-Off "micro-manufacturing facilities", which is great business for the machine salesmen, and, no doubt, a write-off or marketing expense for the purchaser. We are not talking about 1-Off.

We are talking about the difference between manufacturing 100,000 copies of the same garment and manufacturing 100,000 unique garments. We are talking about a serious, high-volume, on-demand business; not a toy or a hobby.

So when I was shocked to find that getting the numerical instructions into the cutter required a unique human action and was not simply programs talking to programs, it was because I didn't recognize that in our business that unique human action needed to be performed 100,000 times; but in the long-run manufacturing business, perhaps only once. That's the huge cardinality difference.

I'm pretty thick, so it took me even longer to understand 'cardinality' caused the [Picking Problem](The-Picking-Problem).















# FILE:[The-Picking-Problem](The-Picking-Problem) 

What happens to the pieces of cloth on the table once the Cutter has cut up a sheet of cloth? We pick up them and sew them back together again. The "Picking Problem" is the "picking up" part of that answer. Why is it a problem?

> sidebar
If the process of making a garment is to chop up a sheet of cloth and then sew the pieces back together again, why not miss out both steps? See [The Role of 3D](The-Role-Of-3D).

In Long-Run manufacturing, it isn't. The cutter cuts maybe 10, maybe as many as 250 plies (layers) of cloth, using a layout that has been optimized to jam in as many left-leg pieces as can be fitted on the table. The Picker (a person) simply picks up a few of these piles and takes them to the sewers. Nothing complicated. 

If the layout (the Marker, as it is called) contains left legs and right legs, it's not hard for the Picker to distinguish the piles of one from the other, and, having learnt, then be able to cut and pick up 10 or hundreds of copies of the same cut, with the left and right piles in the same place.

In On-Demand manufacturing, we never do the same thing twice. The Marker is made for a single use of one-ply cut. The layout of the left leg and right leg pieces are unique for this one cut, and so is the position of all the rest of the pieces of that garment; and they may be mixed in with pieces from a dozen other garments, including perhaps slight variations in sizes of the same garment. The Picker cannot learn the position of the pieces because it is a one-off marker. What she might learn is the shape of frequent pieces but even then it is dangerous if she actually uses that knowledge because pieces with slight variations may appear the same when they are not.

Therefore, our picking must be done by something that knows which pieces are where - specifically which piece of which garment is where on the table.

This is an obvious task for a robot, but we could not find a suitable robot at the time 
(See [Levels of Automation](Levels-of-Automation) ). Fortunately, we were not unique in having this type of picking requirement. We bought a laser device that would direct a human through the picking process, identifying the pieces to be picked up, in a specified order, in defined groups of pieces. The lady who operates this is named Angel, so we say that picking is done by a "Laser-Controlled Angel".

We bought the laser from the same company as the cutter, so I didn't expect the data to control the laser to be any issue.
 
Surprisingly, the salesman told me that I had to do the work to provide it with the data, because how else would the laser know where the piece of cloth is to pick up?

"Why do I need to tell it?" I asked. "Surely it obeys the dog-with-no-legs rule? (i.e. where do you find a dog with no legs? Where you put it.). Your cutter just cut the piece; it knows exactly where it cut; it has no legs; pick it up from there!"
  
But cardinality got me again. I suppose I should not have been surprised to discover that in order to get the information from the cutter into the laser required a human to load a file, rather than a program to program communication, neither from my manufacturing supervision program nor the vendor's Cutter control software. And I had written the crappiest, most unprofessional piece of software I had ever (yet) produced, to fake the actions of a human, to make their GUI work with a human.

But that wasn't the big problem. The file needed by the laser isn't the same file that is sent to the cutter. It is a completely different file. It is a dxf file. DXF being a Documented Standard File Format. But, happily, the pattern software could export a dxf file; what's more a "Standard dxf file".

I guess I should not have been surprised to discover that it would only export the file if a human told it to. And it was a different GUI. So yes, that was when I got to write the absolutely crappiest piece of software I have ever written, that operates like a blind person feeling around a screen trying to find the button to press.

But that still wasn't the big problem. That was when I learnt that "Documented DXF Standard File Format" and  exported "Standard dxf file" are two completely different things. It wasn't that the file format wasn't a PITA (that's a programming term; it stands for Pain In The Neck); it was, but that's a few days of work to overcome. It was that the exported "standard data file" did not contain the information that was needed to direct the laser. It contained the position and shapes of the pieces, but did not contain, in a program-reliable way, the identity of the pieces. It wasn't that the source program didn't know the data. In fact, it "labelled" the pieces in the sense that if you printed the file, a human could tell you 95% of the time which piece went with which label. So I ended up writing a program equivalent to a blind man reading a print out. The program found the right association easily 90% of the time; with a lot more programming, it got to 95% to match the human; and, like a human, the remaining 5% was a toss up so it got 2 to 3% wrong. That's unprofessional programming, but the best that could be done even with 100 of hours of work.

Why is that a cardinality problem? Why don't other users of cutters with laser pickers have the same problem? Because their markers are used over and over again, thousands of times, manufacturing the same parts (typically not cloth parts) and so they can afford to create -- by hand if necessary -- a unique file to drive the laser.

We use a Marker once. It has to be created automatically; to have the matching laser-control file created automatically; and to furnish the cutter and laser files correctly and in sync to the devices. We do this over and over again, every few minutes. Long-Run manufacturers that use the laser picker do it very rarely - typically when they reconfigure their manufacturing production line.









































# FILE:[The-Big-Problem](The-Big-Problem) 
The Big Problem for us is the feature - and not necessarily a bug - of the Garment Industry that 

1. The industry is optimized for Long Run manufacturing, which means the cardinality of actions differs widely. We *must* optimize actions there is litte incentive to optimize for long run manaufacturing.

2. The software that supports the industry is not structured to enabling programming to make them do anything that they do not already do. There are exactly zero APIs, data formats are obscure, often proprietary, and data flows are limited to the minimum required for fixed workflow.

The first problem means that we have a unique incentive to do something, and the second means that it is nearly impossible to do it.

The Big Problem - for the industry - is that this is an archaic approach to information systems.

The industry looks to the future and sees technology like BlockChain and IoT, yet have as little clue as to what they will do with them as most other industries. They wonder which technology will be the most disruptive. 
And they so this navel gazing while the real answer is staring them in the face. 
![blockchain](https://248qms3nhmvl15d4ne1i4pxl-wpengine.netdna-ssl.com/wp-content/uploads/2018/04/dilbert-april20.gif)



If the answer is Blockchain (which most likely isn't) then for an establish player in the garment industry the question isn't "how do I become a BlockChain company", or "How do I make my garment company software engineers the leaders in BlockChain?" because
1. You aren't going to be able to do those things.
2. If you want to do those things you don't need to be, and wont be, a garment industry player.
3. It is not going to be BlockChain.

You can repeat the above replacing "BlockChain" with whatever your favorite technology is. 
 
What is more is that you can be certain that almost all proponents of "favorite most disrupting technology" are goig to be wrong. If not "almost all", then "all". Like Gods. Because they can't all be right, but they can all be wrong.

As an established player in the Garment Industry your problem isn't picking the disruptive technology. Your problem is living with it, or to be more precise, not dying from it.

Your problem is avoiding being the one who **can't** work with it. The problem of your competitor being able to do it, while you are still struggling with your archaic information systems.

To make an absurd analogy, do you remember "Silly Bands"? For a few months wiggly elastic bands, where _the thing_ every child _had to have_. They sold a profit margins with more nines than you ever seen before. 
Now I'm sure fashion industry is much more sane and stable and would never shot off on something as intrinsically silly as Silly Bands, such as pre-torn jeans, so let;s just pretend that there's a sudden fashion for pre-torn jeans sewn up with a silly band in the shape of your initials. So for 3 months you can't sell jeans unless they are like that. 
As a jean manufacturer who couldn't do it, would that affect your quarterly results? As a Jeans Brand, would you be changing manufacturers? As a jeans retailer, would you be inclined to change your supply to one who could do it?

Of course that's not going to happen, is it? It's not going to be silly bands sewn into pre-torn jeans. It is not going to be anything like that. May be it will be [catsuits engineered to prevent blood clots](https://www.glamour.com/story/serena-williams-response-catsuit-ban).
But how big a bet to do you want to place on it not being anything at all?

I am absolutely certain that algorithms are going to working on product data to produce products that are better. 
The question in doubt is whether it is going to be **your** data. Whether the data that you have, or that can be produced by your software, can be the input to the algorithms, and whether the results produced by the algorithms can be consumed by your software and used by your processes, and whether your processes are open to the execution of algorithms. For you, it is a question of whether you can carry forward the established position you have and the value you bring to your customers, before they abandon you.

And that is largely a question about [how software works](How-Software-Works).
































# FILE:[How-Software-Works](How-Software-Works) 
The great innovation that spurred the computer industry what's the invention of the computer.

Surprisingly that's not true.

[Charles Babbage](https://en.wikipedia.org/wiki/Charles_Babbage) (26 December 1791 – 18 October 1871) invented the computer and many  of the concepts of software programming.
Folk like [John Von Neumann](https://en.wikipedia.org/wiki/John_von_Neumann) and [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) did a lot with the theory of computer. But Charles Babbage made his computers out of wood and they didn't work very well. 

It was the multimillion-dollar building sized monstrosities that manifested an actual real computer that kick-started the computer industry.

Programming was almost irelevant.

I picture the early computers as the Colossus in [The Hitchhiker's Guide to the Galaxy](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy) with the white robed servants being the programmers, who programmed the Colossus with a single question which (spoiler alert) had a bug in it.

This was undoubtedly the right perspective of the early computers. As an undergraduate I stayed up at night to get the opportunity to feed my Punch Cards to the computer in order to consume my daily allowance of 5 Seconds of computer time. My programs had bugs in too. I would fix my bugs or change them into new bikes and next day get another 5 Seconds of computer time to make a second attempt.

We served the Colossus.

***

But at the same time something different happened to my life.

Has a graduating theoretical physicist I had listened to the head of the Cavendish Laboratory Professor Sir Brian Pippard, who made it clear that a PhD was a stupid career move, yet the chief Examiner for the theoretical physics finals, Professor Richard Eden, Cherry Picked from the graduating class and sold the idea that who study complex systems should apply the skills two more real life situations. Not that the beginning of the universe isn't the part of real life it's just a not a part of everyday life for my people.

Sidebar: Professor Eden was not his correct title. In British universities and most particularly the older ones like Cambridge, professor was a term used for the guy in charge. Brian Pippard. The top researchers had the title 'reader' a significance completely lost all Americans, American universities use the term Professor form or less anyone who's not an undergraduate or a janitor. So Richard Aiden was only Professor Richard Eaton when we were meeting with Americans.

End side bar

So I joined Professor Eden and two other new graduates, as a Founder member of the Cambridge Energy Research group, energy being the part of real life we chose to study because the first major worldwide energy crisis that just happened. 

My PhD is entitled The structuring of Energy Systems, and I have come to think of systems "holistically". 

It was perfectly natural to me just think all the OnPoint Manufacturing Factory as a system. A giant robot controlled by a computer that manufactured clothes. I conceived it as a single whole, in which software was the overarching controller taking action by controlling the appropriate piece of Hardware.

Bill and Michael had a holistic View of the parts they were doing. Bills' Conveyors are an integrated whole. They take care of themselves. They avoid Deadlocks for example.

The PLC maybe an archaic a piece of hardware but Michael's programming of it had no choice but to look at the combination of the conveyors and the control mechanisms as a whole system. 

The Cutter vendor and the laser Vendor look at their products holistically. 

But each one of them created a _programmed_ system. A hardwired system. A system that for all practical purposes could be just hardware. They did not create _programmable_ systems. Each system operated in its own scope, but had new view -- no connection to -- the rest of the parts. For example, Bill's conveyors avoid deadlocks, but will quite happily have totes go around forever without ever completing an order.

And Kirby's view of the role of software was the glue between each of these pieces.  Kirby's View was, that given these pieces of what are essentially "hardware", software was the after-thought that wired them together.

That's not how you build systems.
Our problem showed that the approach to systems is wrong.

No one in their right mind would populate a factory with a collection of machines and operators and hope they organized themselves into a production system.

You'd design how the parts would fit together, and probably hardwire many design decisions.

You'd add managers and supervisors to organize and monitor the production, and seal with inevitable variations, problems, and changes. 

Those Humans are the software that builds the hardwired devices into a system.

In the On Demand Business, human software isn't good enough. The decisions that those humans make are too frequent, too difficult, and too insignificant for humans to make. And humans are too expensive to so, it even if they could.

The decisions are too frequent because On Demand implies high degrees of variation and volume. They too difficult because they are based on another of real-time data. They are insignificant because each decision effects only a tiny part of the production capacity, although in aggregate they determine the cost effectiveness of the production facility.

Therefore for an On Demand Factory the software that composes the parts of the factory must be actual software. Humans can't handle it.

But it cannot just be software that hardwires the parts of the factory together.
***

Having hardware guys make things they think software will find useful, or things they think software cant do, is a disaster ...

In 1977 I read an IBM research paper on the problems with the S/370 Principles of Operation because hardware guys were driving it. 

The famous Edit & Mark operation: very expensive implementation in hardware, completely useless to software.
Reading between the lines, a hardware engineer saw printed on his bank statement a number like "$1,234.58". Knowing that that's not how a computer stores a number, he designed a single machine instruction - Edit & Mark - that would convert the internal representation into that printed form - insert commas, period, and dollar sign in the right places. The problem, as the Paper explained, was that he did not understand how machine instructions were used. No programmer wrote a banking application in machine instructions (or a symbolic assembler). They wrote it in COBOL, and the COBOL compiler _generated_ the machine instructions. There was COBOL language to compose a number in the required printed form, but no language to tell the compiler to generate an Edit & Mark instruction, and essentially impossible for the Compiler to deduce from the use of the COBOL language that it should.

The paper proposed designing hardware using actual knowledge of how software is written; to make machine instructions that software needed and could use, rather than something hardware guys thought might be useful.
The essence of what they proposed is that a Computer should be programmable, not programmed.
They proposed RISC (Reduced Instruction Set Computer) architecture, which IBM put in a drawer, and SUN then made billions out of the concept, making IBM an also-ran in yet another sector.

When I criticize [The OPM Factory Design](Conveyor-Mistakes) Kirby ribs me, quite correctly, that I am rewriting history: 
"there was never a need to worry about XXX when the RBT concept was being designed - all we were doing was YYY" and  "hindsight is always so wonderful".  

The latter is what you get to say when you didn't have foresight. 
But foresight is really hard. The foresight that a good programming prospective brings is not that we know what we will need to do in the future, it is that we know that we don't know. So good system design avoids hard-wiring decisions that may be regretted, and enables - with varying degrees of pain - the system to be programmed to accommodate need that we have not predicted. It means we needs a set "hardware" that is programmable, not programmed. Soft-wired, not hard-wired.

The On Demand Business - where the consumer will be much more closely connected to the product development, where consumer needs, or whims, and technology that might deliver them, will be changing faster, by orders of magnitude, than the old long-run business - needs that "program-ability" more than ever.









# FILE:[Hardware-mindset](Hardware-mindset) 
![](https://i.redditmedia.com/Mzh_x4rsmkno7AQikAVguzosm7LgKQply0BDTfL17Nw.jpg?fit=crop&crop=faces%2Centropy&arh=2&w=960&s=301a378550de4982ab8cf17eac821ba7)

The great moment in the history of automation of the Garment Industry was the invention of the Numerically Controlled Cutter. Precise, repeatable, reliable cutting to replace a pair of scissors. And multi-layer cutting replaced many many pairs of scissors and the hands wielding them.

This colossus required feeding. It could not cut around cardboard patterns, nor trace lines on paper, but needed digital specification of lines. So software was created to help get lines into a computer instead of drawn on paper.

The colossus consumed fabric - lots of it - so the layout polygons of on the multi-layers of cloth needed to optimized, so nesting software was created, that worked long hours to save a few percent of cloth -- well worth it for the volume of pieces that would be cut.

And groups of colossi needed to be efficiently deployed to, so Cut Room Optimization software proposed operation plans for the best schedule and costs.

On the other hand, post-cutting optimization was "low cost labor". It's fairly easy for a person to pick from the cutter bed a stack  of left leg pieces and a stack of right leg pieces and take them to the lady who sewed left legs to right legs.

Further back in the production process, software was enhanced to provide more information for the colossus, or the software that fed it - notches to cut, permitted orientations of pieces to optimize placement. But the software remains to this day relatively "dumb".  25 years ago $50 house design software understood the semantics of a "wall" and a "window".  Walls joined together. Windows can be place in walls, but not where there are no walls. Windows cannot be placed across the junction of two walls. Walls are three dimensional objects, that can be viewed in elevation, and a window in the wall in elevation can be seen through, and enables you to see the wall on the other side.   There are no equivalent semantics in garment design software. The software does not know that the designer is designing a collar; she is merely drawing lines that look like a collar. Or rather that are shapes of pieces of cloth that can be sewn into a shape that is a collar. The software does not understand "zipper". It does not understand that a zipper can be placed into fabric, and not where there is no fabric. It does not understand that a seam cannot run across a zipper. It is merely drawing lines, that designer might annotate as "zipper".  Generally only semantics are recorded when the colossus needs to know - such as the distinction between a fold line and a cut line, because cutting a fold line messes things up.

Throughout the product design and manufacturing process is it self-evident that "CAD/CAM" is an accurate name. Computer Aided Design / Computer Aided Manufacturing. It is Design done by a human, Aided by a Computer. It is Manufacturing done by a human, Aided by a Computer.

The information flow is human oriented. Humans are typically involved in every data flow. Much of the data is human oriented. A sketch, a photo, a spreadsheet, textual notes. The more advanced form is an information flow that is machine readable, rather than on paper, and communication by a shared file system or an email attachment, rather than sneaker net. Comparatively recent software development is the Product Line Manager (PLM), which is a manager of the disparate data and human interactions that comprise the product development process.

A net of all this is that while a technical designer in Product Development House ought to be worrying about the application of Machine Learning, AI and Big Data to the develop better, more profitable, more customer responsive product to the market place, she's actually more bothered about how difficult it is to export her data from her product design system and get in imported into her manufacturer's product system.

















































































# FILE:[We-Can-Do-Better](We-Can-Do-Better) 

30 years ago the State of The Art for the Software Development Life Cycle (SDLC) was 2 years between versions.
It involved a series of consecutive process, in we called a "Water Fall", something like
1. * requirements
1. * specifications
1. * high-level design
1. * low-level design
1. * Coding
1. * Inspections
1. * Unit Test
1. * Function Test
1. * Build
1. * Packaging 
1. * System Test
1. * Release

For example "Build" was performed by the Build Group, led by the Build Manager, and the process took perhaps a week in the schedule.

Today a programmer can open his Integrate Development Environment (IDE), create a new project, give it a name, choose a type, perhaps make a few choices, click the "Run" button, and he has a fully working product. It may not do much; it may only say "Hello World", but all the paraphernalia for getting the product built happened automatically. And the word in Nerdville is that if it takes more than 15 seconds, you should get a new employer. (And the employer should know that if it takes more than 15 seconds, your programmer is now on Reddit or LinkedIn.). 

The task of programming isn't concerned with that paraphernalia; it is concerned the adding value to the "Hello World" to make the project do something useful.

Product development life cycles for garments are measured in Quarters, several of them, sometimes more than 4. "Princess Michelle creates a new sensation with the dress she wore to the Royal Wedding; we'll have a dress like that in our store, _in less than a year and half_."

A high-end fashion website grabs the latest fashion from Paris and advertises to it customers, so that they can purchase a skirt, seen yesterday in Paris, for $1300, if the put 50% down and wait 6 to 12 months. "Yesterday's fashion, Next Year".

Everybody knows that in the future everything will be made by robots and computers and machines. Although about 80% of people are sure _their job_ [will be much the same in fifty years](https://youtu.be/y3uuX8Jtqxw?t=254).

Skilled professionals in the Garment industry are firmly in that 80%. And they are just as wrong as most of the rest of the 80%.

There is no question whether new innovative software will break into the garment industry. The questions are when will it happen, and which existing players, if any, will survive it, and, may be, whether any existing player will lead it.

We need an Integrated **Dress/Design** Environment in which the paraphenalia of the development process is taken care of by the software. In which the process of creating a dress is little more than giving it a name and choosing the type. Where the dress is always a complete garment, complete, for example, with [construction information](Construction-Information), and always just one button click away from something that can be worn, on an avatar or a human, even if it starts only as the "Hello World" of dresses (a shift dress?). We need software that understands the semantics of the product being designed, so that it cares care of the human-mind-numbing details.
We need human time to be consumed adding value to the product specification, and the associated elapsed time to be a choice we make in exchange for the value we get, not the unavoidable delay while we crank the wheels of an archaic process.

And just like the Programmer's IDE, the Integrated **Dress/Design** Environment isn't, and can't, one monolithic program; it must be a set of programs working together, open to new function, and advancing with the needs of its users.

















































































# FILE:[Leaving-Money-on-the-Table](Leaving-Money-on-the-Table) 

The Apparel Industry is intensely focused on costs. Product developers and manufacturers are irked by Retailers taking 50% of the retail price, while retailers are going bankrupt with that 100% markup.

Even though the actual manufacturing costs represent a small proportion of the retail price, and have been squeezed by off-shoring to low-labor-cost countries, margins are tight, and it's always seen as worth squeezing another cent out of the manufacturing cost. And the lowest cost manufacturing goes hand in hand with the highest volumes. The quality and efficiency of manufacturing, specially in low-labor-cost countries depends at lot on doing the same thing over and over again.

Yet the customer, especially the American female customer, wouldn't be seen dead wearing the same garment over and over gain. Showing up at a wedding wearing the same outfit as the Mother of The Bride is a fate worse than death. The customer does not want to wear what any other lady in the room is wearing, and she will not wear what she wore yesterday, or what she wore last year (unless it's still fashionable - but there is an industry - the Fashion Industry - dedicated to making sure that what she wore last year isn't fashionable.)

The Apparel Industry acts as if their customers' size and shape can be described by one single integer number in a small range, and not even use the odd integers. With the recent trend in vanity sizes, it would appear that the industry are more concerned about what a size is called, than what size a customer is.

There are good commercial reasons for this 'size blindness': the size of the Shelf (or rack or warehouse), and, somewhat, the manufacturing run length. More sizes means more inventory, more working capital, more risk, more errors in forecasting, more discounting, higher production costs, and lower net margins.

>Sidebar
>
>### Cell Size Matters
>If you guess - sorry, forecast - a number you will get it wrong to some degree. For example if you estimate the voting pattern by phoning 1000 people you get an error (a confidence range) of about +/- 3%.
>If you guess whether a 1000 people will buy red caps or blues caps, your confidence range will be about 3% - about 30.
>
>If you divide the population into smaller cells, say men who buy blue caps, your error bar is a larger percentage of your smaller cell. 
>For example it might be 5% of the 500 men - which is 25 (which is less that 30!), but there two of them - so the total error is 50. 
>The more cells there are, the smaller population in each cell, the bigger the total error is. 
>
>In the garment industry "Error bar" is spelled "remainders" or "markdown" or "lost margin".
>
>But it is worse than that. 
>One side of the "error bar"  is how many you had left over, which translates into  markdowns,. The other side of the error bar is how many you didn't have to sell, because you didn't have enough.
>Your retail-to-cost ratio ought to lead you to prefer leftovers to lost sales. You should bias production to have more stock than you can sell, rather making sure you can sell that you produce, (like [books]>(Misunderstanding-Book-Returns)) More, smaller, cells, means bigger error bars, which means more over-production, which means more markdowns.


## But Size Matters

Anecdotal evidence from discussions with ladies is clear that that "fit" is the number one requirement for clothes. Asking how much more they would pay for clothes that fit, versus clothes that don't fit, gets a weird look. They would not buy clothes that do not fit. Or if they did it, it would only be if the discount was sufficient was pay for the cost and/or effort to alter the clothes to make them fit. They are not going to _wear_ clothes that don't fit. 
But  reality is worse. 
They buy clothes that don't fit all the time.
They pay full price for clothes that don't fit and then pay more to make it fit. "I paid $80 for prom dress for my daughter, and $120 for the alterations to make it fit."

And it's not only fit. "I pay $40 to have the pockets removed from each pair of pants I buy", "I'd buy that dress if I could add a slit".

Therefore we have a customer set that craves uniqueness that is served by an industry optimized to one-size-fits (well, almost one size). 

For a moment, let's pretend that the cost of manufacturing a garment is actually zero (rather than just just very close to zero). The first things that changes is accounting practice. Accountants like to take the cost of a product and add prorated SG&A and profit margin to get to the selling price,; it is not a good idea to scale up a from a zero cost to get to your selling price. You have to price the product to its _value_, not its manufacturing cost. Apple does not sell an iPhone based on what it costs to manufacture; Apple prices it at what the market will bear. 
You have to design the product, and the development and manufacturing process,  to maximize the value, not minimize the cost.

Is possible to start a business based on the principle that your product will be priced five times higher than the current market, and cost two or three times more to manufacture? Yes: Starbucks.

The market and the technology exists to do this for apparel. [The On Demand Business](Chapter-x-The-On-Demand-Business). If the industry doesn't do it, it is leaving money on the table.
And by 'industry' I don't mean just the Brands, I mean the [entire supply chain](Value-in-the-Supply-Chain).
# FILE:[Value-in-the-Supply-Chain](Value-in-the-Supply-Chain) 
I talked to the guy selling ribbons. I thought of _Ribbons for Your Hair_, and _Yellow Ribbons_, but I was educated that ribbons are parts used in the construction of garments, or the construction of parts, such as a zipper, that are used in the construction of garments.

And then I got to understand that there is a long supply chain of value.

Brands understand their customer and may sell the value of their Brand and might sell greater value if they went into the On-demand business. But the supply chain sells to the next step in the supply chain. The Ribbon guy has to sell the value of his ribbon to the zipper manufacturer, who has to sell the value of his zipper to the garment manufacturer, or may be the garment designer.

I even found the guy who manufacturers thread. In particular, thread that he claims has extra-ordinary value - carbon fiber-based thread. He sells to the guy who makes ribbon, who sells to the guy who makes zippers, who sell to the guy who makes garments, who sells to the customer.

I feel for the guy who makes carbon-fiber-based thread. I presume that his claims that the thread makes a better garment are correct and his skills in determining the right carbon content for a given application are valued. But it's not my job or my skills to determine the validity of his claims.

I feel for him because the process of getting his value to be appreciated by, and therefore paid for by, the customer who benefits from it is so tortuous and indirect.
Each step in the supply chain is guarded by someone who primary question will be "is it cheaper?". By someone whose connection to the customer's valuation of the benefit is only slightly less remote that the supplier, and who, honestly and reasonably, doesn't know, and will most likely not take the risk.

In this information world, we can do better. In the On-Demand Business we can connect the supplier directly with the consumer, taking out the risk, leaving the supplier and the consumer to strike a deal on the value vs cost.










# FILE:[The-Billion-Dollar-App](The-Billion-Dollar-App) 

Consider this problem (and bear with me if this makes no sense to you):

> Create an algorithm that given an fine-grained irregular polyhedron, and a large grain more regular polyhedron obeying certain specified geometric rules, such as bilateral symmetry, adjusts the latter such that the latter encloses the former, maintaining those rules as invariants.

That's a wet-dream for the nerdiest nerd, that he might solve as a PhD thesis, or just to show off on Reddit r/DataIsBeautiful. It is harder that solving Tic-Tac-Toe and easier than an algorithm that beats Grand-masters at Chess (which is old-hat). It is quite soluble for a good programmer who knows his geometry.

Consider this problem: 
> Fit a dress pattern to a specific woman to make her look as attractive as possible.

That's a dream for many women, and a nightmare for the garment industry.

**But they are the same problem.** The first one is simply the mathematical expression of the second problem. 

It's a nightmare for the garment industry because it can't be done by their existing product development and manufacturing process. And it's worse than that, because it is just one example of how algorithms could be applied to the industry. Any good Software Engineer seeing the state of the industry,  could come up with dozens of algorithms that would change the industry - to make better products - what the customers want - or make products better - such as faster and more responsive to changing customer desires - what the industry must do to be more profitable.

The technology that can deliver a dress customized to make a specific women look as attractive as possible (given that algorithm) is, of course, [On Demand Manufacturing](Chapter-5-The-OnPointManufacturing-Factory).

If you are an incumbent in the industry, then may be the opportunity for your company is to be the creator and owner of that Billion Dollar App, assuming you beat the best Software Engineers that choose to tackle product industry problems, and assuming that this one turns out to be the right Billion Dollar app, and that it's the only one, or that you can keep up with all the Software Engineers that getting into new billion dollar apps.

Or you could be skeptical. 
You might feel that garment industry problems aren't amenable to algorithms. 
Your gut might tell you that the problem I described is impossible to solve; you don't need to worry about them. 
You would have plenty of supporters for this view. 
In fact, while [surveys](https://youtu.be/y3uuX8Jtqxw?t=254) show that the majority of people beleive that almost everything will be done by robots and computers, they also are confident that there will be an exception. 
There's even consensus on what that exception is: it is "My Job". 
Everyone feels other peoples job can be replaced by algorithms but _their_ job can't; it's too hard, too subtle, too something for a computer to do.  

I have been assured, by professionals in the garment industry, who are absolutely certain that while a computer can win at Jeopardy, can drive a car with a large multiple of safety over a human driver, or a land a rover on Mars, 
an algorithm will never be able to turn a pattern for Medium sized skirt into a Large sized skirt.

>sidebar
>## Attractive Math, Bi-lateral Symmetry, etc.
>If you think this problem can't be solved because "_attractive_" can't be defined in Math, you are wrong.
>
>A common myth in the fashion industry is that the result of their work is strictly in the eye of the beholder, and therefore cannot be defined such that algorithms can be applied to it. It turns out that humans >are much more predictable than that.
>
>Humans have been subject to countless generations of [sexual selection](https://en.wikipedia.org/wiki/Sexual_selection), and we are pretty clear about what we consider "attractive" and, surprisingly, it is >"average". Not "normal", but "average". Most humans deviate from the average of many humans, but the average of many (even a relatively small number of) humans is what we consider attractive. 
>![average faces](http://1.bp.blogspot.com/-nVYbLa7aTyY/UlSmgq0hTmI/AAAAAAAABJo/ZMjFZ-_peTc/s320/average+male+faces.png)
>You can check this out for yourself [here](http://faceresearch.org/demos/average).
>
>The most obvious mathematical characteristic we look for is 
>[bilateral symmetry](https://en.wikipedia.org/wiki/Symmetry_in_biology#Bilateral_symmetry)
>aka [reflection symmetry](https://en.wikipedia.org/wiki/Reflection_symmetry).
>
>This is clearly true not only of faces but bodies. Including the fact that "attractive" means symmetric, and that most humans aren't actually perfectly symmetric. Dressmakers and Tailors know this, and they >adjust clothing to create bilateral symmetry where it did not quite exist.



Or you may be comfortable with the position that it can be done, but it _wont_ be done.

You are wrong. It can be done and it is being done. Your strategic choice to whether to oppose it or lead it. You can be the bleeding edge, or the [early adopter](Early-Adopters), or just part of the herd that follows, as long as you don't become the Johnny-come-lately who is likely to find Johnny doesn't have a business left or a job.



If you are not going to be Johnny-come-lately and you aren't going to bet your business on being the creator of all the Billion dollar apps that will come along, your best bet is to make sure that you can take advantage of all that come along that you might need.

If you are going to be the Software Engineering company that makes the Billion Dollar Apps, or one of them, you are going to want as many ways for your algorithm to be exploited as possible.

These two needs are the motivation for [Apps For Work](Apps-For-Work).





















































































# FILE:[Utilization-of-Programming-Talent](Utilization-of-Programming-Talent) 

The world has more programming talent than is being usefully deployed.

Good programming talent should be seen as one the most valuable assets that humanity has. The key differentiation between humans and other animals is our brains. Good Software is brains on steroids. Good software multiplies the value of human thinking. For example, a programmer thinks though how to use NAND operations to perform a floating point multiplication and embodies that thinking in an algorithm, that then does floating-point multiplication trillions of times, without anyone else having to think it through. A programmer can figure out how to use a map to find the shortest  road journey between two points, and then millions of people don't have to.

A programmer can write code that will figure out that a certain pattern of small movements in stock prices often predicts a specific subsequent change, so that bankers can bet a billions dollars on that prediction and be right often enough so that his bank can snatch unearned profits out of the hands of another bank, and fail so rarely and so spectacularly the government will be  bail them out. 
_That's where the big money is for programmers, but how is that a useful deployment of programming talent?_

Malware is often an incredible feat of programming, but how is that a useful deployment of programming talent?

Yet we know from our own experience, and from the experiences of others, that deploying programming in garment industry is really hard, and have good reason to believe that other physical product industries are equally impenetrable. If we made it possible, or even easy, for Software to be made to help the physical product industries, how better off would consumers be, how much better would the products be - better in fit to the customers needs, or more sustainable in the manufacturing, or resource consumption or better in ways that cannot be enumerated until somebody does it?



















































































# FILE:[Getting-Paid-for-Software](Getting-Paid-for-Software) 
I am older than software. At least I am older than the word 'software', if not the concept.
So I have the dubious benefit of having seen it all.

It's a manifestly obvious that software can create, and has created, enormous value. A large proportion of the wealth created during my lifetime is a result of what software has done. Which means what programmers have done. Software is 'Brains on steroids'. Good software is a multiplier of brain power. It could be the most valuable commodity mankind as every produced.

![company values](http://2oqz471sa19h3vbwa53m33yj.wpengine.netdna-cdn.com/wp-content/uploads/2017/11/top-10-companies-100-years.jpg)

But creating value and appropriating value are two different issues.
The ability for the producers of this commodity to appropriate a reasonable share of the value it has, through the entire history of software, depended on tricks. The financial return on the programming investment depended not on the value of the software, but on how successful a trick could be found get people to play for it.


## Free
In the beginning, software was free marketing support for hardware. Computers cost multiple millions of dollars and did (by today's standards) almost nothing. Programming was entirely specific to the computer being sold, and it was tossed in for free.

## Monopoly
Then Lawyers fixed the problem. The Justice department thought IBM was getting too big for it's boots, and decided to create a market for software, by forcing IBM to charge for the software it provided. Since lawyers are experts at everything, including computers and market economics, it failed. But it created a handy, highly profitable, revenue stream for IBM that lasted longer than it's hardware profits: the software monopoly. For all practical purposes customer of IBM computer hardware had no choice but to buy the software, and as soon as he used that software to join with programming or data that ran his business, he had no choice but to continue paying for the IBM software.

At one point in my career it was my job to explain to customers why we had increased the price of the software. The reasons we showed had the inflation rate and the cost of electricity and the wage rate and all sorts of nonsense. The real reason we put the price up was "because we can and you have no choice but to pay it". (This is the strategy discussed [here](The-Billion-Dollar-App)). Ironically IBM accidentally chose to make the charge for charging of software a monthly  licence charge (rental) rather than one-time-charge (purchase). It was "an accident" because they just copied what they were doing for Hardware (because "Hardware Mindset"). The irony is because IBM stopped renting hardware (see [how to screw your company and retire rich](How-to-screw-Your-Company-and-Retire) ) and learnt the hard way, before they did it to software (which was always second to hardware in IBM).

## Lock In
"Lock In" is where the customer can't stop using your product. They are captive customers. This is the aspect of computing that the lawyers didn't get, and it works for software vendors even if they aren't hardware vendors.

As soon as customer uses your software they are building an asset that they own, but you control. At least for software built in the twentieth century. They might write programs, in which case their programs are dependent on your Application Programming Interface. (btw "API"s aren't a new thing; they have been around since the beginning of computing. But the Computing Industry excels at "discovering" things have existed for ages. If the Auto industry followed the lead, we would see cars advertised with slogans like "Now With Wheels").

Even they did not write programs, they used your software to create, or at least store, data. Their data is valuable to them; their data is their property, but without your software they can't get at it, and without your API (and especially if you don't have one), they can't use it.  We didn't call it "Ransonware" back then, but that's what it was.

## Maintenance Fees
Ah, but why it matter that the customer is locked in to your software if the customer has bought your software for a one-time-charge? The answer is "maintenance fees" - which is just the software company equivalent to IBM's Monthly Licence Charge, but it works better (for the software company, not the customer). (Can you tell IBM was not a software company?).

Under this trick, not only did the customer pay the software company a one-time-charge to buy the software, he also had to pay a recurring charge for "maintenance". 
The charge was typically a fixed percentage of the one time charge. 
Not the one time charge that this customer paid, but the current list price. 
Salesmen made full advantage of this, engaging in hard, but mock,  negotiations over the one time charge, ending with giving the customer a huge discount, because the software company made almost all of its money from the maintenance fees. 
And there was no discussion to be had about the increase in the maintenance fees: it said it right there in the contract you signed: it is a fixed percentage of the number in our current price list. (A number that we can make anything we want, because nobody is actually paying it).

![selling customers](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT0ImjZdn_RecJ-9KNgZ6ZfNP0dTV-ogVloSFb0KlQsas5OeazJ)

This was the entire strategy of Computer Associates. They bought up companies with locked-in customers and maintenance contracts, and screwed them.


... for maintenance of a commodity that never wears out and costs nothing to make a new copy.

## Dongles
Because it doesn't cost anything to make a copy of software, and you can't charge one-time-charge or maintenance fees on boot-leg copies, pirated software is a problem for software companies.
(Notice that Software companies have a problem with other people pulling tricks that prevent software companies' tricks working)..

When the PC industry flourished and software became something that ordinary consumers bought for tens of dollars rather than only big companies for thousands of dollars, pirating software flourished too.

This was the days of "Shrink-wrap" software. So-called because it came in a big box, mostly containing air, that was shrink wrapped in cellophane. [And a "manual", which, for younger readers,  is a dead-tree edition of a website]

The industry became briefly infatuated with "Dongles". A dongle is a piece of hardware whose soles purpose that was required to be attached to your computer for the software to run. If it wasn't there, the software refused to work. This meant that you could not run a pirated copy of software without a dongle, and it was hard, expensive, and perhaps impossible, to copy the dongle, or at least harder than it was worth. 

This worked ok for Shrink-wrap software since the dongle was included in the box. IT was unpopular with consumers for various reasons: it is an extra hassle, sometimes it didn't work, and why can I run my software (that I have paid for) on both of my computers?  It wasn't that great for software companies either: it was a cost, and it was not foul proof, more significantly it's not hacker proof since the dongle can be spoofed.

In the consumer shrinkage-wrap software business, dongles went out of fashion quickly, and well before The Internet, which would have wiped them out were they not already extinct. The Internet brings easy cost-free distribution of software (and a whole bunch of new tricks), for which Dongles are obviously not going to work.

Dongles are still popular with high-priced industry software - that is still in the process of discovering The Internet. Hardware-wise they are usually just USB attached devices looking like USB flash drives, but actually with processors that do encryption. They have become much more sophisticated in their communication with the software, allowing for example, the verification of a specific copy of a the software to work only with a specific instance of the dongle. The software companies believe they are fool proof. Their customers know they are still a huge hassle. And hackers knows that they still aren't hacker proof. But they do destroy many of the benefits of The Internet for this particular software product.

## Open Source
Before delving into the Software Tricks of The Internet, we should consider Open Source. The Open Source movement started a few years before The Internet became Big. This is not a coincidence because without open source the internet would unlikely to have become big, or at least not the Internet as we know it.

The Internet is overwhelmingly operated on open source software. Open source software has made a huge but uncounted contribution to the life style of humans.

But why should the creators of this wealth be obliged to give their creation for free?

Richard Stallman, one of the founders of the open source movement vigorously distinguishes between "free" as in "Free Beer" and "Free" as in "Free Speech". Or in French, between gratuite and liberte. He asserts that Open Source -- Free software - is free like free speech. 
Programmers are at liberty to do what the like with it.
He is right in theory, but he's not living in reality.
In reality, open source software is free, as in free beer; you dont pay for it.

So if you a software company creating open source software, you have to come up with your trick to appropriate a share of the value you create.
Services is the trick most commonly used by open source software companies.

## Services
You get our software for free but you pay us for services to help you use it.

This is an awful trick. If the software is good software you should be able to use it wihout buying services to help you. 
The trick incents the software company to write bad software. In a proper market the value of the software should standalone from the value of services.

## Advertising
The early Internet was all about eyes.  Get people to visit your website and you can monetarize them by advertising to them. And now this has translated in Apps and any form of information services.

Assisting people to find the products and services that they need or want, and assisting suppliers to find people who want or need what they supply is a valuable service to both consumer and supplier. 
Poking people in the face with advertisements at any and every opportunity is a scourge on humanity. 
It is most certainly not the way a valuable product should determine its value in the marketplace. 

It is anti-market. 
The consumer is paying a cost for the product he wants, but he does not know what that cost is before he pays it, and often not afterwards. 
The cost of advertising is Attention and the costs associated with loosing that attention. 
I have something I need to do or want to do, and I am not helped, and actively hurt by ,advertisement intentionally, and often successfully, distracting my attention to something else. 
I have a limited supply of attention; I value the resource. 
Why should anyone be free to snatch that resource from me at any opportunity they can, any more that they should be free to snatch my wallet?

The relative ability to steal peoples attention is certainly no way to establish the value of a software product.

## You Are The Product, not the customer
Advertising is just the beginning of extracting a cost from you that has nothing to do with the value of the product; a cost that you don't know before or after you 'buy' it. 
It is not a process where you buy something for the price that it is worth to you. 
It is the company buying you for an undisclosed price, and selling selling you to whomever they can for whatever they can get.

Facebook is a company worth hundreds of billions whose market value is built largely on its ability to sell the private property of the people dumb enough to entrust it to them. 
It is analogous to a parking lot company whose small print says that your car becomes their property. Or if the Post Office opened your mail and sold off the contents. 
Or if banks bet the money in your bank account at the local casino. (They don't; it's not a local casino that they bet your money in).
![banks](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRz219D5PsPwfkweC8kdL7A_1yJbA3EPTmcYzdTYmiaDZCpKWbAMw)

Again, the price you pay for the use of FaceBook software has no bearing on the value you get.

## Freeware and Malware
Malware is clearly the limiting case of "undisclosed cost". You are getting software that has no value to you, but it steals value from you.
I put Freeware in the same group because you can't tell the difference.

## Trialware, Limited Use, and Free for personal use
Trialware is a half decent way of allowing the consumer to see the value of what they are getting before they pay for it.

It fails  for the consumer when the Trail version doesn't do everything that the full version does (so the consumer has to guess the value of that), and it fails for the software company when it does do everything the consumer wants (because he doesn't have to pay anything). 
Free for personal use (charged for commercial use), or any other form of customer set distinction is hard to enforce,  but also tends to cause price distortions and perverse incentives.

Customers who 'buy' into something 'for free', typically do not understand the costs. 
They are surrendering to ransonware, because they are coming dependent. 
No company has a business model that is "give all our products for free forever". 
Some customers, at some time, are going to be converted from free to paid, at a point that the company controls and the consumer probably does not know or understand. 
For example check out Amazon's AWS terms and conditions and try to figure out when you will hit the boundary of the "free" level and what it will cost you when you do. Good luck.

## Subscriptions
The latest fashion in charging for software is software-by-subscription. Adobe, Microsoft, Quicken are at it. This is just 'lock-in' re-buzzworded. They have your data, either in their cloud, or on your computer in their format, and unless you keep paying us a subscription you can't get at it. Legal ransomware.

Intuit did this with Quicken for more than 20 years; a de facto subscription service but not called that. 
Every couple of years you had to pay 100% of the purchase price to get a product that is essentially the same s, but sometimes worse than, the previous version, just so that you can continue to download transactions from your bank (a service not provided by Intuit). 
The consumer must keep paying Intuit for software they have already bought for a service provided for free by a bank. Legal ransomware. 

Note that Quicken keeps your data in a impenetrable private binary format with no API, and crappy GUI-driven import/export functions. Sound familiar?

## A Proper market for Software
It has been said that Black & Decker had an Ah Ah moment when they realized their customers don't want drills, they want holes, although I still haven't found the shelf of holes for sale in Home Depot.

Kirby stands in a bookstore and admires the structure integrity of the binding of a book.

Programming admire the elegance of the structure of a program (may be just how few characters it can be squashed into)

But normal people buy drills for the holes they make, books for the words they contain, and software for what it does.


In particular, the consumer of software that helps make a better product, is buying the product, not the software. More specifically he is buying the added-value of the product that the software adds. 
That is the real measure of the value of the software. 
A real market for software would display (ideally, literally) what the software does for that product, to the consumer who also sees the price for that value-add, and gives her the choice to buy or not.

I mean the consumer. 
Almost all software associated with product development is consumed by people in the development process, not the consumer of the product.
The software sales pitch is probably to a procurement professional measured on keeping to budget, who must be convinced that the cost of the software will be handsomely returned, as increases product margin, by the use of it by some professional in the CAD/CAM. 

It likely that neither the procurement professional nor the CAD/CAM professional has heard the VP of Sales pulling her hair out because it takes 14 months to get a product from concept to the retail shelf, nor, even if they have, would be able to relate what the software did to but a tiny proportion of that 14 month cycle.

This is not only true of Software but also true of most of the supplies that go into the garment product. 
See [The benefits to The Supply Chain](Benefits-to-The-Supply-Chain).

But imagine instead that the Software presents it's results to the Lady who is buying the dress. "H_ere's is what you look like in the standard dress_" vs "_here is what you look like wearing the Pattern enhanced by our make-you-look-cute software_".

The question is not which one she is going to buy. It is how much more she it willing to pay. And 100% of extra goes to the software creator.

No procurement officer risked his career. No Brand had to gamble on whether the software does what it claims, nor discount in its evaluation of the software the 90% of cases where it might not be perceived as working.

It was a straightforward bargain between the person who adds the value and the person who gets the benefit. 

Like a market is supposed to be.







































































# FILE:[Economics-of-Software](Economics-of-Software) 

It has been said that the business of Amazon is "scale", and has been pretty successful at doing that.
For the sake of argument let's assume that that statement is correct.

The entity that has the best scaling parameters of anything in existence is software. The cost of running a program once and the cost of running it n times is the same. It has zero incremental cost. Even for , perhaps especially for, very large n.

Ironically programming is the exact opposite. the cost of writing a program compared to the cost of writing a program that is n times more complicated is vastly more than n times.

The act of programming exhibits fierce diseconomies of scale. Diseconomies come from communications. A program that can be written by one person requires him to talk to nobody. 
 Add a second person and now they must spend some time communicating what each other is doing to the other one. Even if the communication was always perfect it takes time. In practice it's far from perfect and there's many communication errors. Add a third person and it gets exponentially worse. And a sufficient number of people and the project takes longer not shorter. Even with two people you're lucky if the programing task doesn't take twice as long.

Software designers solve that problem either deliberately or accidentally by making a lot of small programs instead of one large program. The Accidental part comes from evolution. Those who tackle really large programming problems are still doing it. Those who tackle relatively small programs eventually get to the end. And then they evolve their Small Program into larger program. It is a truism of computer science that a complex program that works evolved from a simple program that works. Complex programs that are written from scratch don't work.
 

This is the stove pipe problem because the small program written by A eventually gets to evolve into a big program. B's small program also gets to evolve into a big program but A's program and B's program bear little resemblance to each other and don't talk to each other, as a fairly direct consequence of A & B not talking to each other.

But person A's program and person B's program can work together when A and B have some givens that they take for granted. Nowadays if  a program consumes or produces a text value that text value would be recognizable by essentially any other program that consumes or produces a text value. It will most most likely be a utf-8 string and no program will confuse an a with a different character or even an e acute with a different funny French character.

The [`Part interface`](The-Part-Interface) is a 
[higher level form of data](Canonicalization-of-Data#everything-is-an-nvh) that programmers will take as a given. It is essentially taking the JSON data format which is pretty much a given and putting it into an API. It is taking a [programming environment](Programming-System) that is pretty much a given ... the jvm ... and uses it as the common place where programs talk to each other. It is using the web application server structure for programs that aren't just programs but have their own collection of data in things approximating to files.

Unfortunately the environment lacks actual data particularly when it comes to product specifications data. One could argue that product specification data is too commercially sensitive to be made available. In the same way that one can argue that personal information is too private to make available on the internet which is why Facebook never took off.

The interesting thing about programs is that they don't care what the data it is as long as it data they can understand.

Facebook programs can draw interesting conclusions from private and personal data that is anonymized. It only gets dangerous when it's connected to people.

Programs that work on data that was commercially useful 10 years ago may produce answers  that would have been useful  9 years ago, that are of no use now. The same programs will work on current data and produce answers that are current. The value comes jointly from having the program and having the data.

Just because programs know data does not mean that everyone that knows the data. People have put commercially sensitive numbers in spreadsheets and written secrets in Word documents using spreadsheet programs and word processing programs that are publicly available without the necessary implication that they are commercially sensitive numbers or Secrets become public. 

A program that ran on the Amazon website to help an Amazon retail customer reconfigure some parameters of a commercially sensitive product design does not mean that the authors of the program or indeed anybody else or even the retail customer have access to the commercially sensitive product design.

The bringing together of a lot of programs to do clever things to make products that are more valuable combined with the ability to make such products On Demand has to be the ultimate form all product value scaling.


















































































# FILE:[Economics-of-Robots](Economics-of-Robots) 


Everyone "knows" that soon everything will be made by robots machines and computers (hereinafter "robots"), but there's a problem with that prediction.

Robots may deliver zero labor costs, which may mean zero unit cost over raw material, and those zero labor costs can compete against human labor, but

1. Human labor costs are already pretty low in low labor cost countries. And there's no reason to assume that labor in those countries will choose to starve rather than work for even lower rates if those are the only choices.

2. Robots will have ton of capital cost to recover. Robots are expensive to develop. Programmers are expensive, and programming is hard.

So Robot based manufacturing will be competing on volume against established competitors that have optimized on volume, in the hope of winning the war on cost, weighed down by the amortized cost of expensive developers, against low cost labor without a floor price.

I suspect Robot's will eventually win, but it is far from a slam-dunk. Perhaps the effect of robots will only be to drive labor costs into the floor, possibly leaving expensive equipment looking for a real job.

The real job is to raise the value of the product.

Human labor is efficient and high quality when humans do the same thing over and over again. Robots are not so constrained. A numerically controlled cutter can accurately cut a piece that it has never cut before. They are optimizations like multi-ply cutting, the basic cost is much the same whether the cutter cuts the same thing over and over gain, or cuts a different thing each. Software costs nothing to run, and with good programming, can handle a different set of parameters every time it runs.

Robots can produce the same product over and over again, but they don't have to. And because they don't have to, they wont.

This is well-worn evolutionary path. A website is a technological replacement for a Company Brochure, or for a TV station. And that's how they started. The early websites were "brochureware". An online version of the company's brochure, or sales brochure. The web server had to do no more than read a HTML file for it's disks an send it to each browser instance that asked for it.
But it didn't _have to_ deliver the same content for each user, and today almost no website does so. The content delivered is customized for each use - may be a completely different experience for each user, or may be just a cookie to facilitate selling the users private information to he highest bidder.









# FILE:[IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way) 
>sidebar
>
>IMHO = _In My Humble Opinion_ where "humble" is used in the internet sense of "I am being an arrogant prick".
>
>My excuse for this is that sometimes incredibly useful to have someone looks a problem from farther away, and to look >at it from a different prospective, especially if armed with a pile of tools that might useful.
>
>But the real reason is that I can't help it. I question everything. I wonder why I do that?

What is wrong with the way that the industry designs clothes is that they don't design clothes.

A technical pattern designer does not design clothes. She designs shapes of pieces of cloth that can be assembled (or might be able to be assembled) into a [3D shape](The-Role-Of-3D) (according some rules that may never have been defined, but someone "just knows") that matches what the designer desires. 

Depending on the pattern design software, she not may be even doing that. She may be defining pieces that if certain edges are folded over then they might be assembled into that 3D shape. She's doing this because she, and the software she is using, is serving the Colossus that only cares about what to cut. Seam allowances - the parts that should be folded over - are of no interest to the colossus, they are just for the low-cost labor, and so they are an afterthought.

But a little thought shows that it is the cutting line that should be the afterthought. Here is a piece I defined with appropriate size and shape - with the required wiggly edges to create the pleasing 3D effect. Now I want to manufacture it and since I have decided to join the edges together with sewing and not super-glue, I need some extra fabric for the seamstress to work with - the seam allowance added to the piece to get to the cut line.

But really the piece shouldn't be the starting point, either.

It is analogous to designing a house by drawing a plan marking the positions of nails and 2x4s. 
You can't build house without knowing where the nails and 2x4s go, but you don't design a house that way.
The design of house gets turned into "where that nails and 2x4s go", not the other way around.

An analogy for programmers: it is like you writing ones and zeroes and having a compiler turn it into Java. 
Yes I know we have programs that can do that (why wouldn't we? - we are nerds), but that's not how we do programming.

A designer of clothes should design clothes using a 3D representation of the clothes adjusting the 3D image to get the desired pleasing effect. The problem of determining the pieces and how to assemble them is job for a computer. Since we know this can't be done, I have written a chapter on [how do it](How-to-write-Software-To-Design-Clothes-in-3D).


















# FILE:[The-Incumbent-Dilemma](The-Incumbent-Dilemma) 

Imagine you're an IBM salesman in the 1970s. You are very close to your one and only customer, a bank. You have an office  in his headquarters and an entire floor of dedicated systems engineers in his data center. Your job is as much to represent your customers needs to the company as it is to sell the company's products to the customer. 

And you know what the customers needs are. He wants a bigger one. The bank is making money hand-over-fist replacing green eye shades with computers. They could make so much more money if they had a bigger computer. 

Your job is to explain to the customer why IBM is investing research and development money - fueled by the massive profits made from the bank - into a new product line of smaller computers. Less powerful, more expensive per unit, less profitable for the company and a smaller bonus for the salesman.

You avoid that conversation. The customer doesn't care that IBM is investing to try to catch up in the Mini-computer market - that's not the customer's problem. And because IBM's current customers don't care, IBM's venture into that market is halfhearted and fails, creating an corporate emotional scar that will cause it to fumble and lose the next generation: micro-computer, and ultimately to exit the computer hardware business.

***


A company with an established customer base is an incumbent in a market position. Would-be entrants to that market are typically jealous of the power wielded by the incumbent. 

In reality there isn't anywhere near as much power as it appears, particularly when there is a significant change in that market. 

The advantage the incumbent has is a predictable Revenue stream. Plenty of income to spend. The problem is that that income is spoken for. It is already allocated either to serve investors or to serve customers. 

If the market has seen an opportunity to extract extraordinary profit then it has priced into the company's value dividends reaped from that profit. If the company doesn't pay them it has, at best, some difficult conversations with its shareholders.

Customers have expectations also. They expect the company to make investments in better products to suit their needs. If a company does not, it has at best a difficult conversation with his customers.

Given Wall Streets very short-term attitude and high discounting of future income, an incumbent company is forced to some degree or another to take advantage of the established customer base in a way that will tend to cause defections. Recall, for example, how AT&T maintain high prices for long distance services while incoming competition sucked their customers away with much lower prices. AT&T only tried to win back their customers (by matching the competitors prices, and bribing the customer), only after the customer defected. The income from gouging the customers who hadn't noticed AT&Ts uncompetitive prices exceeded bribes to win back the customers who did and the value of the loss of customers who didn't take the bribe.

Consider the dilemma facing such a company when it has to choose the level of the reward it delivers to its shareholders and the acceptable level of defections, when the alternative is investing in emerging opportunity to serve a somewhat different customer set. 

The likely net revenue from the emerging opportunity is going to be negative for some time and rise slowly. The  value of that net revenue discounted for time and risk can easily be much less than the net present value of the revenue from the established customers even allowing for defections. This is particularly true if a high time and or risk discounting rate is applied. As the scarred old women of Wall Street do.

It's easy for an accountant to come to a clear decision that they should do no more than pay lip service to the emerging opportunity.

![](images/incumbent_dilemma.png)

And every year the net present value of the establish customer base declines a little, and the net present value of the emerging opportunity increases a little. But for this company the former exceeds the latter for some time.

There is a point at which the curves cross. Except they don't. At time t in the chart the net present value of the remaining established customer base is equal to the net present value of the future opportunity. That would appeared to be the point at which the accountant flips the decision.

But it's not. The rising curve of Net Present Value of the future opportunity is the rising curve that it would have been had it being invested in. The company that followed the accountants advice and stuck to the established customer base didn't invest in it. Switching over at time t would be switching over to the 'Johny-Come-Lately' curve which is just starting off at that point. It doesn't crossover the 'OLD' curve until time T2. but that's only if the company started investing at time t which it wasn't because at time t established customer path was better then the them comparable new opportunity path, and so on.

The point at which the company would decide to change moves out forever, until the company and its established customer base is no more.

RIP IBM, Kodak, Etc. This is the same conclusion, although represented in economics, as in [The Innovators Dilemma](https://www.amazon.com/Innovators-Dilemma-Revolutionary-Change-Business/dp/0062060244).

If you're a customer that is part of that established customer base of such a company, you have to wonder when *you* should take the leap, and become a defector. 

If you are a customer developing garments or retailing garments or manufacturing garments, the rise of Apps For Work is an opportunity. 

If you're an established provider of software in the Garment industry it is an opportunity, but also a threat.


***
 

BUT ... that death spiral of delayed investment decision "works" only if the investment in the new opportunity does not benefit the existing customer base. The structure of Apps For Works and the Part Interface is enables a established player to add value to their existing customer base and to their existing products. 

An existing data store can be made available to new algorithms, and existing programs can add value to data produced by those algorithms, and the static, manual, interactions in the existing workflow can for into flexible automated workflows,  by implementing a [Part Interface](The-Part-Interface) as the adapter between the existing and the new, as well as between existing and other existing data and software.






































# FILE:[Chapter-x-The-On-Demand-Business](Chapter-x-The-On-Demand-Business) 
The On-Demand Opportunity is possible because there is now [manufacturing technology](Technology-Driven-Opportunity)
that makes it possible
but it's not the only technology that needs to be present to capture the on-demand garment business.
[Technology is needed](Making-the-On-Demand-Business) for the entire development process: design, selling and ordering On Demand garments.

We do understand that we are optimizing for value, not cost. 
[On Demand Manufacturing Costs More](On-Demand-Manufacturing-Costs-More)
and [On-Demand is not for Everything](On-Demand-is-not-for-Everything).
# FILE:[Technology-Driven-Opportunity](Technology-Driven-Opportunity) 
The word _manufactured_ has an interesting etymology. It comes from the Latin _Manus Factum_ which means handmade. Only with the Industrial Revolution did manufactured come to mean machine made. 

The Industrial Revolution introduced "dumb machines" that were really good at making the same thing over and over again. Machines were dumb; that's all they could do.

Things changed when machines got smarter - they were essentially computers with control over mechanical parts.(Which is a description that applies to a Manufacturing Robot, but also to an entire 
[On Demand Manufacturing Factory](On-Demand-Manufacturing-Factory)) And once a computer controls the moving parts it no longer has to move them in a way that is the same over and over again. 

Once Upon a Time printing was performed by a printing press. It made repeated impressions of the same lead master. It's very cheap to produce single impression if you're making thousands of them. It's really expensive to use a printing press to make a single copy. But the printer that's attached to your PC can make a single copy but one that is far more expensive then one millionth of the cost of producing a million copies on a printing press but far cheaper than printing a single copy on a printing press.

But if you're going to use your PC printer to print a page the cost per page are the same whether it prints the same page over and over again or whether it prints different pages.

## The Adoption of Technology

The adoption of Technology has an interesting pattern. The first thing that people use new technology for is doing old thing in some better way.  And then someone reconceives what it is you were trying to do and creates a new way of achieving it that can only be achieved with a new technology.
Often the first form of adoption is a minor transform whereas the second form is the major transformation.

For example there was a time when programmers used typewriters connected to computers. A programmer would type a line command, press enter, and the computer would type a line or two of response. A day's computing would leave a mess of paper on the floor. 

Then came visual display units. TVs with keyboards attached. And so the line command entered by the programmer would show on the TV and the lines that computer outputs would be printed underneath them as the lines moved up the screen until they eventually appeared to fall off the top. Just like paper moving through the typewriter. You can see this in today's Linux terminal emulators or in the C prompt in Windows. 

And then someone asked "what are we really trying to do here?" We are trying to make a human and a computer communicate. We're not trying to emulate a typewriter. So given that the TV screen is a two-dimensional area into which letters can be placed at any position the technology can do more than a typewriter can. And so was born the graphics user interface which led to PCs and computer is becoming accessible to normal people.

Movies are expensive things to make. That they can be experience by moviegoers at a price of a few dollars is because the same experience can be delivered to millions and millions of movie goers. TV production is similarly expensive to make but even cheaper to distribute since broadcasting technology broadcasts the same thing to an unlimited number of TV receivers. When websites were invented they were initially emulators of Broadcasting. They served the same content to every browser. But the actual technology was required to make the content served for each browser individually for each browser request. And it cost more to serve up a web page than it would have cost to show the same web page on a TV screen, the cost per TV screen would be a lot less. 

The initial use of that technology was to serve the same thing to everyone. Nowadays a web server never serves the same thing twice. Even if the only difference is a cookie there to help it spy on you, every web page is different. And we have compute  games which are essentially movies made up on the spot for individual circumstances.

## Book Industry
In the book industry, Kirby at Lightning Source set up [the ability to print books](Chapter-x-On-Demand-in-the-Book-Industry) using what are essentially glorified PC printers. Printers that print each letter (actually each dot of each letter) of each word of each page individually Under Computer control.  The natural inclination of everyone involved was to emulate printing presses. I recall how proudly  an LSI employee told me that they now had a six weeks back log - showing how successful they were at generating business. I saw that as a problem. They were going for the printing press business. The problem with that is that they are a really expensive printing press. The company had invested a ton of money in these giant PC printers and wanted a return on its investment. It gets the best return they thought by maximizing the utilization. They could not afford to have this expensive equipment standing Idle. So they set out to find customers for their printing. Printing almost anything was better than having their printers standing Idle. And so they regarded as an achievement that they had sold sufficient to keep them busy for the next 6 weeks giving them 6 weeks to find more customers.

In handling the Big Data LSI the most common question I was asked was which books should they print speculatively for stock in the event that they had no customers to print for. This was not only the most common question, it was also the most stupid question. It showed a complete lack of the understanding  of the core value of their technology.

The value of their technology is its the ability to print a book in 6 seconds. The corresponding weakness was that the book printed in 6 seconds cost considerably more to print then one millionth of the cost of printing a million books on a printing press. But a printing press can't print a book in 6 seconds. It needs hours to prepare for printing the book and then it can print one copy in one second. And, just like any business, the owner wants his capital investment to be fully utilized and so the printing business runs with a six-week backlog. So a printing press can print one copy of a book 6 weeks after you asked for it plus a few hours and 1 second. While you're at it you might as well print a few hundred or thousand or million copies because they cost very little more. LSI could print you one copy 6 weeks and 6 seconds after you asked for it. At a cost for the one copy that was far less than the printing press cost for one copy but where the second copy would cost just as much as the first.

The unique capability that LSI had what's the ability to print a copy 6 seconds after you asked for it. Their business depended on finding customers for whom that was valuable. The answer, of course, was the long tail in the customer demand curve where there are huge numbers of titles, each of which sells relatively infrequently but which, in aggregate, make up a significant chunk of Book Sales. 

The traditional approach to those titles was not to print them. They just weren't available unless some vanity publisher was paid by a vanity author. They were not commercial.

If they were worth printing then it was a highly speculative business because printing one copy was too expensive and too slow and while printing 'the minimum economic quantity' lead to warehousing costs and typically to many copies that got destroyed.
LSI, with its ability to print a book faster than you can pick a copy off the shelf, opened up a whole new business area which enabled titles to be economically printed. As well as eating into the lower the volume and all titles that would have been printed by conventional printing prices and stored in warehouses.

## Garment Manufacturing

Clothes manufactured not just by machines but by machines controlled by computers are obviously analogous to printing books.  But there is an important difference. The consumer wants to read the same book as other people are reading if it's supposed to be the same book. Clothes consumers either don't care whether they're wearing similar clothes to somebody else but they care that their clothes fits their unique body, or they actively don't want to be wearing clothes that look like the same clothes as someone else. 

Ladies are horrified to show up at a wedding wearing the same outfit as the bride's mother. There is a cultural desire to wear something different from every other lady in the room and also something different from what you wore yesterday. And it's only acceptable to wear what you wore last year if it is still fashionable, and there is an entire industry the fashion industry whose main commercial purpose is to make sure that what you wore last year is not fashionable.

But, regardless of appearance of uniqueness, it's always important that clothes fit, and that makes for uniqueness if your body shape happens to be unique. And the industry maintains a fiction that women can be described by a single integer and not even use odd integers. If a woman cannot decide between a size 12 and a size 14 and perhaps returns both or she returns one then she returns the wrong one, according to some expert, then she is deemed stupid. The possibility that this is because she is not a size 12 nor size 14, but in fact a size 13 doesn't seem to occur to us. 

So a large part of the clothes market is inherently a demand for unique product. Unique in appearance and/or in size. And it only requires one thing to be unique to make the garment unique. Women spend an enormous amount of money having brand new products altered to be what they want.

Yet we have a supply chain that is built entirely on the basis of producing a large quantity of exactly the same thing. Whether it is machine manufactured or production line manufactured using low-cost labor the process is optimized (both for production quality and cost) to producing the same thing over and over again. 

The **value** of producing _exactly what the customer wants_ is money left on the table by the industry. No one wants to pay more for a product that is necessary but every single time I've asked a lady whether she would pay more for clothes that fit she says yes. And asked whether her she will pay more for clothes that are unique in the way that she wants she always says yes.

There is an on-demand garment business waiting to be had. 

Now, [What does it take to make the On Demand Business?](Making-the-On-Demand-Business)















































































# FILE:[Making-the-On-Demand-Business](Making-the-On-Demand-Business) 

On-demand Manufacturing is the enabling technology but it's not the only technology that needs to be present to capture the on-demand garment business. 

People are not ordering On Demand garments. They're not ordering them because no one is selling them and no one is selling them because no one is designing them and no one is designing them because no one is producing the software that will enable designers to design them.

And noone is producing the software because it's too hard. It's not hard to produce software or at least there are Legions of programmers quite capable of producing very sophisticated software but it's hard for those programmers to get into the Garment industry. It's much easier for them to go make money providing Slicker algorithms for banks to steal each other people's money more easily, than it is to make software that will make a better Garment. Or indeed most other physical products. 

This is not because the product design and Manufacturing industry does not have computers or software. It's because the computers and software in the industry are first generation. They are computers and programs that do what we used to do, but do it in some way better. 

We have replaced a man with a pair of scissors with a computer-controlled cutting blade. But they're still an operator they're controlling the cutter. The cutter requires digital input and so we replaced a pattern maker who draws lines on paper with a pattern maker who draws lines on a screen and so the lines can be passed to the cutter machine. On the whole We have replaced and human doing a job with a human using a computer to do the job. We have built computer aided design and computer-aided Manufacturing. Humans added by computers.

We need the second generation implementation of computers and programs for making products. 

To get to that we need to look at the whole picture differently. Let us imagine that there will be a computer with a program that will make a product. It will take the idea in the mind of the designer or a consumer of something that they want or need and produce the physical thing.

And then let's ask what points in that process does the computer need help from a human.

And then, as a practical implementation, think about how we want to break up that single computer and that single program into many programs and possibly many computers.

So instead of conceiving of a process which is essentially humans working together with some help from computers, where humans tie together the parts of the process, we see it as an integrated computer process where humans intervene or assist where it seems useful for them to do so.

In this new vision it is obvious that there is a single digital representation of the product being worked on it. It is obvious that programs dip into that representation to find out facts that it needs and put into that representation the facts that it creates... Its work products.

It's obvious that humans do not need to be involved in telling a program where some data is or in moving data from one computer to another. These are things that computer and programs should be able to take care of themselves. Human might be involved in a decision to use a particular program to achieve some desired result and a human might be involved in a decision as to when to perform a particular step, but no human needs to be involved and how a program makes a program work or when it works when there is no human decision required.

In the current process we tolerate a lot of unnecessary human involvement. It is tolerable because it happens relatively infrequently and it is arguably necessary because humans are essentially controlling the process. For example our supplier of our nesting software emphasized how we might run the software over the weekend to save 1% of fabric utilization. The vendor was unconcerned that a cut file needed to be transferred to the cutter operator or that the operator needed to choose which cut file to cut next.

This is more than reasonable if you're about to cut a hundred thousand instances of the product. A 1% saving in fabric is a significant amount of money. And humans typically needs to be involved readying the factory for a run length of 100,000. And the decision that we are all ready to do it with the latest and best and correct cut file is a sensible human decision point.

On the other hand the on-demand business we can't spend the weekend optimizing the cut file because we can only spend five minutes making the entire product and there is very little point in optimizing the last 1% saving a fabric if we delay the production by 2 days. And the decision to cut one instance of that product isn't important enough to involve a human, and isn't really a decision at all, and happens every minute or so and would be an incredible waste of a human.

So a single vision of a computer that's controlling the manufacturing is obvious when the business is the on-demand business.

When you expand the vision to the complete design and Manufacturing the same notion applies. There is necessarily a process of going from an idea of what someone wants through the creative process of making the specification of a physical object that represents the idea and to all of the manufacturing rules that will cause the manufacturing machinery to make the product, and there is also human decision as to whether the product is something they want to be made, but the necessary involvement of humans and the order in which the involvement might happen becomes more variable. 

The most obvious variation of order is the reversal of Manufacturing and the retail purchase decision. In the on-demand business we're not going to make it until it's sold. We are not going to speculatively stock shelves or warehouses with product that we  hope someone will buy. We will not guess what size fit that someone or what combinations of options they might want or what fabric they might want the clothes made with. And we will not constrain the possible combinations of options, sizes, fabrics and so forth to what we have space to fit in the warehouse or on the Shelf in a retail store or in our working capital allowance. Nor will we markdown the products. I asked an assistant in Target how much a pair of jeans were the answer was "they are still $29.99". I was struck by the "still" because of the implication that a markdown was inevitable.

Less obvious reversals of sequence is the creative decision. A designer makes certain decisions. A designer obviously has in mind something that is the essence of their design. But somewhere prior to manufacturing every decision has to be made, since the retail purchaser it's only choosing among product that has already being made. In the on-demand business any decision is potentially deferrable to the retail customer. The designer may have ideas as to what fabric the garment should be made out of but if the product is going to be on-demand-manufactured it's pretty straightforward to allow a retail customer to choose a different fabric. That creates a whole new Route To Market for fabric manufacturers. Instead of selling into the product development cycle they have the opportunity to sell directly to the end-user. This obviously creates opportunity for simple variation such as the same fabric in a vastly larger collection of alternative colors. This can be handled straightforwardly by On Demand retail software that can present a garment in a color that it's never been made in, as easy as it can present the garment in another color that has never being made in. 

But the concept can be extended given the ever-increasing capabilities of representational software. We should expect to be able to show the benefits of fabric that differ in more physical aspects. For example fabrics stretch differently or are semi-transparent or bend differently. We should expect the state-of-the-art representation of a garment to be three-dimensional photo-realistic movie of the potential customer wearing the Garment in a realistic usage scenario. Nobody will buy a wet-suit if they can't see themselves swim through the water in the wet-suit. And the manufacturer of a fancy zipper, I'm sorry Aqua closure, will want to sell his product on the basis of the appearance and function of the aqua closure in real live action.

Therefore it the design decision as to whether to include a better but more expensive Aqua closure or a bigger or smaller one or whatever else might be reasonable variations in the wet suit May in fact become part of the purchase decision rather than a design decision. 

I am not saying that every person will Design every garment from scratch. Some garments, like my socks, are going to have no purchaser input into them they're going to continue to be made in their millions of identical socks. And they're still going to cost a few cents to be manufactured and sold for less than a dollar. But the consumer will come to expect to be able to make choices in Greater variety then they can now. To add or remove a pocket, or some other feature that makes it special for them. Software will become capable a varying the design in ways the customer wants but doesn't know how to do. Visual feedback by being able to show the customer in the dress that she wants being the primary determinant of whether she's going to buy it. Unlike the decision to manufacture a hundred thousand copies of the dress, the decision to purchase 1 copy of the dress is going to involve less professional decision makers. Just the purchaser. 

It is easy to see the American Consumer come to regard the Garments shown on an On Demand Retail site in the same way that Americans view menus in Restaurants. Menus are merely suggestions from which to compose what you really want. "Hold the mayo" and "Hold the pockets" become equally viewed as entitlements.

Garments are well-positioned in price for the on-demand business. I designed my own house starting with a blank sheet of paper and $50 house design software but I used a professional to draw out the construction plans and he used an engineer to ensure that the structure would stay up. There's no way anyone is going to bet hundreds of thousands of dollars on their own design without professional approval. (But, incidentally, that $50 software, 20 years ago, had far more 'intelligence' built in to it, about designing a house, than the best $100,000 software today for Dress design has intelligence built in to it for designing a dress).

But spending a few tens of dollars to make dress that you designed doesn't seem like a prohibitive risk. 

Even Manufacturing dresses On Demand where the manufacturer or the software designer was underwriting the accuracy of the translation of the idea into a physical product is not that big a deal. Consider Starbucks. If you order a fancy coffee and then tell them that the coffee they made wasn't consistent with the long list of instructions you gave, they'll throw the coffee away and make another one. 

Shifting design decisions to the retail purchaser creates a whole new opportunity for making money. Today all the decisions that affect the price of the product are made prior to the involvement of the actual consumer of the product. She is left with a take-it-or-leave decision (or may be leave it until it gets marked-down). The decisions are made with a heavy bias towards lowest cost. Other things being equal, the right commercial decision is always "lowest cost". But those decisions are made without knowing whether other things are equal. Is it worth paying a few cents extra for a "better" thread? That's a hard decision because you don't know whether it is "better" enough to justify the extra few cents, but what you know, for certain, is that the extra cents will increase the cost, and the cost is clear and obvious for everyone else to see. It is easier for you to be seen to be successful keeping your costs down. You may never been seen contributing the "better" thread to the product. So the production system is biased to towards cost. (Even in an industry in which the actual production cost is a small fraction of the retail price - like Books and Garments and PCs).

If you move the decision to the purchaser, it's a whole new ball game. "$1 extra for Carbon Fiber reinforced thread", as an actual proposition to the purchaser that pays the $1 and is aware that the threads broke on her last wet-suit, may be a far better business.  "$10 extra if you buy the dress 'optimized to make you look cute'" is a better proposition made to the person who would look cute, and who sees herself looking cute, and can decide if it is worth $10 to look cute, than a software proposition to a production designer to make the dresses she designs look "better".

And $10 times the number of people that you can make look cuter, is probably a lot more money than the software licence the designer will pay, because "cuter" is in the eye of the beholder and the $10 is in her wallet, but "better" is debatable. The margin on the "$1 extra for Carbon Fiber reinforced thread" is probably close to 100%, versus the margin you get if you can sell the idea to the designer.  

The On Demand Business will not take over the entire garment business. There will always be a Long Run garment business. My socks and my tee shirts will continue be made in Long Runs of millions. Harry Potter novels will be printed in Long Runs, not On Demand. Broadcast TV isn't going away in favor or personalized On Demand content (although look at the effect of Facebook on TV consumption).  You-Tube hasn't replaced movies or cable TV -- but look at how they interact. (Take John Oliver's HBO show and its YouTube channel as an example).

The On Demand sector of the garment industry will have similarly interesting  interactions with the tradition garment industry. The ability have just exactly what you want will attract the crazies and the extremists, and the trendsetters and the early adopters. If you are invest a million unit run, to populate the shelves for the coming fall collations, you might wanted to pay attention to the On Demand Garment business as the place were trends that might jeopardize your investment or help you tune it, would show first.






# FILE:[On-Demand-Manufacturing-Costs-More](On-Demand-Manufacturing-Costs-More) 
### I’m sure you are thinking producing in the US has to be more expensive and therefore not something they can entertain. What I am missing with that assumption?

What you are missing is the money you are [leaving on the table](Leaving-Money-on-the-Table).

Yes absolutely, it costs more. It costs more to make it in the US and it will cost more to make it on demand. It will cost more to ship it individually  to your customer by FedEx then it would to shipped to a distribution center in a big truck with a thousand other garments. 

It costs more to make a coffee in Starbucks than it did to make that brown stuff people used to sell as coffee for a dollar. But Starbucks sells the coffee for 5 to ten times the price.

Starbucks gets that they are in the business of making and selling value.
If your coffee in Starbucks is not exactly wanted they will throw it away and make you a new one. They don't sell it at a discount to someone else.  The Garment industry needs to get into the business of creating and selling value. 


Nobody wants to pay more for anything than they have to. But you should do Market surveys to find out how much people are willing to pay full clothes that fit. How much are people willing to pay for dress that they know for certain is unique? How much are they willing to pay to get what they want, the way they want it, when they wanted it?

They are Americans after all!

![coffee cup](images/coffee-cup.jpg)

Commonly consumers pay for full price for brand new clothes and then pay 50%  to  150% more to have those garments made to fit them. The difference in the cost of On Demand Manufacturing in the US compared to Long Run Manufacturing in Asia is _tiny_ compared to the value that this industry is [leaving on the table](Leaving-Money-on-the-Table).

The majority of the Garment industry is *not* a low margin business. Outside of the bulk socks and underwear business the actual manufacturing cost is a small percentage of the Retail Price. It's like books, and the [Misunderstanding of Book Returns](Misunderstanding-Book-Returns). 

Low-margin businesses have no choice but to focus on costs. If you buy for 99 cents and sell for a dollar, a ten-percent decrease in costs is a 10 fold increase in profit. If you buy for 1 cent and sell for a dollar, a 100% decrease in costs is a 1% increase in profits.

High-margin businesses should focus on volume. If you buy for 1 cent and sell for a dollar,  a change in product that increases your costs by 10 times increases profits if it increases your sales by more thaa 10%.

An important means making your product high margin is Branding. Talking to many consumers - particularly ladies - and experts in the industry suggests that much of the Brand loyalty is sizing. "I always buy Brand X, because their size 14 fits me, but brand Y's size 14 does not."

If that's true, the company that makes a size that actually fits the customer - which means On Demand - inevitably at higher cost - it will be the company that appropriates the high margin, not "The Brand".



































# FILE:[On-Demand-is-not-for-Everything](On-Demand-is-not-for-Everything) 
### On-demand is not really about moving entire production runs out of Asia to the U.S. How should we be thinking about this model?

You should recognize that:
* Cable TV didn't replace broadcast TV.
* Websites didn't replace Cable TV.
* You-Tube videos have not, and will not, replace the movie industry, or TV content development.

and

* On Demand wont replace Long Run

My socks and t-shirts will always be made by long-run manufacturing, possibly in Asia. But the dress that only fits me that makes me look very uniquely cute cannot be made by long-run Manufacturing. It's worth more to me. And typically I want it now. It never will be left on the shelf because it wasn't made until I bought it. It will never be discounted.

Long Run manufacturing will have to adapt to [the digital product](The-Digital-Product), but On Demand will lead the way.

Starbucks is an On-Demand Business. But not every cup of coffee is made by a Starbuck's barista. But the quality of coffee you can by in McDonalds is far better now than it was before Starbucks. My office coffee machine makes better coffee, whether or not the K-Cups are Starbucks. A motorway service station in the UK went from offering black swill to having three Starbucks outlets within 100 ft of each other. Starbucks advanced the whole retail coffee industry.

When Princess Michelle wears a striking new dress that "everyone wants", everyone will go to an On Demand Business to get it, because that's what they want, and they want it now.  

Major design houses will watch for trends in the On-Demand business, and will shorten cycle times - using many of the same Apps For Work that drive the On-Demand business - and will be forced to increase customer choice including the number of sizes, and Long Run manufacturers will increase flexibility to be able to serve them. Some of the industry will turn from cost minimization to value maximization, because opportunities will exist and because On Demand competition will force it.

Some bright, creative, unheard of, design student will become the next Ralph Lauren because their design got visibility in an On Demand retail outlet, and manufactured in a On Demand Manufacturing factory, and went viral.

Garment Component suppliers, with direct access to consumers in On-Demand retail outlets, will see trends first in On-Demand, and will establish credibility, evidence, and data supporting their business value, that will be applied in the Long Run business.

The technology -- the Apps For Work -- that On-Demand Retailers have available to promote, present, select, and customize On-Demand Products will migrate to off-the-shelf, long-run, products, even if in somewhat less flexible forms.

The On Demand business will advance the whole industry.




































# FILE:[Introduction-To-The-On-Demand-Business](Introduction-To-The-On-Demand-Business) 
>comment Kirby's words. Dave's problem: If this is the intro of the book it starts with "This is the solution" (ie on demand) not "what is the problem?". We decided "what is the problem comes" first.

# Introduction
To us the world is broken into two models – “on-demand” or  “on the shelf”.
You are either producing for your customer what they want and getting it to them quickly or you are producing to put it on a shelf in the hopes it will sell someday. 

And although on-demand is often referred to as on-demand manufacturing, that is only the middle of the equation. A small but critical part of the equation.  Its just one step in the process between creation and customer – the more that is done to streamline and automate on either side the more efficient it is for everybody.  Its not just about manufacturing or the makers space its about so much more!

## In the Beginning….

On-demand has been around for long time. Its not new in the apparel industry, the book industry and particularly in the restaurant business, but it is changing and changing at a very rapid pace, and everything digital is driving it at light speed.  The concept and definition of on-demand is getting more and more refined, connected and end to end.  There is no question that the digital and on-line world are critical influencers and without them the progress would be difficult or impossible.

Just think of restaurants, they have been serving food primarily “on demand” for a long long time. One of the first to really streamline and simply food product and service was McDonalds.  Although other had done it before, McDonalds took it to a whole new level…and took it further up and down the supply chain.    It is very important to note the words “streamline” and “up and down the supple chain” as these are two important aspects of understanding the on-demand sector and we will come back that that many times during the book.

The next step was adding value or customization – Timothy’s Coffees of the world and Starbucks took it to a whole new level of speed and customization, and the customer received exactly what they wanted fast and efficiently and they paid for it.  And if Starbucks didn’t make it to your satisfaction they would make it again! 
Speed, and value – exactly what you wanted when you wanted it….and you paid for it.

What is not quite clear is that everything was aligned to make this happen – it was not luck at all. They have the ingredients, they knew how to mix them in any combination, they had the staff to make them quickly and the ability to serve them equally quickly.  This concept of and is very important. We can’t look at on-demand and isolate manufacturing without realizing there’s much more to the story and the more that’s connected then people realize up and down the supply chain.

The on-demand sector is complicated and the further it reaches out from manufacturing the more efficient it becomes ... FIXME


















































# FILE:[The-On-Demand-Sectors](The-On-Demand-Sectors) 

We visualize the on-demand business as four equal segments of a circle.  

The first quarter in the design world is the “creative” this is where the Tommy Hilfiger’s,  Ralph Lorean’s, Ann Klein’s  reside   they do the creative drawings, the pen and ink, watercolor sketches, mood boards etc. They’re the brains behind thinking differently in creating a garment in a way slightly differently  then any competitor 
The second quadrant holds the technical geniuses of the industry. They translate the creative design into into a set of instructions that can be manufactured into the garment included in the set of instructions other grading I Someone sample the order of operations etc.

The third quadrant is the best-known and that is the on-demand manufacturing Martian portion is where these instructions are sent to create one garment

The third and final quadrant is the retail Space the Amazons of the world

The reason we divided into the four quadrants it is because you can clearly see that although in each quadrant can run independently and beasts very successful on on its own but you can quickly visualize that if the information can flow from one quadrant to the next with little or no human intervention or put it went another way with just the option of human intervention you can start to see everything becomes more efficient period

# FILE:[Chapter-2-The-Solution](Chapter-2-The-Solution) 
[The Problems](Chapter-1-The-Problem) that we described need to be solved to address the [Opportunity](Chapter-x-The-On-Demand-Business) that we have laid out.

[Our chosen Strategy](Strategy#our-strategy) is called "Apps For Work". 
It is an open, competitive Marketplace for tools. A single [eco system](eco-systems) based on mutual benefit, recognizing that payload that the eco-system brings is [algorithms](Algorithms).  

Staring from our original thoughts on [Tech Packs](Tech-Packs,-STPs-and-Apps-For-Work) we derived our proposed manifestation of the concept of [The Digital Product](The-Digital-Product) as a defined computer entity: an [App For Work](Apps-For-Work). 
[It is an App, and it is data; it is an Object, it is a program; and itis a file.](Data-Files,-Programs,-Classes,-Objects), that loads into [Programming System](Programming-System) - one that already widely exists and is the backbone of most Internet Servers.

We picture [how this would look](The-Production-Process-diagram), 

Existing software technology can be used to the benefit of both the existing tool providers and new algorithm providers, to the benefits of product developers and manufacturers and retailers, and ultimately to the benefit of the consumer. 

The marketplace we are targeting enables us to use the fact that people expect to pay for physical products to [pay for software](How-To-Get-Paid) that helps created the products.

We use copyright law to protect the value of Intellect Property both as data, such a garments design specifications, and as algorithms,using our [Open Product Licence](Open-Product-Licence).

With a new incentive of getting paid, and some hints such as [How to write Software To Design Clothes in 3D](How-to-write-Software-To-Design-Clothes-in-3D), algorithm writers will be able to get started on adding value to physical products. 
We describe a specific example where algorithms can add-value to establish players in 3D rendering of garments, by canonicalizing [Construction Information](Construction-Information) and get a leg up on writing the [billion dollar app](The-Billion-Dollar-App). 
# FILE:[Strategy](Strategy) 

In my career, I learnt three things about [strategy](http://dilbert.com/strip/2016-12-22)

1. Everybody wants to talk about strategy.

2. Almost nobody knows what a strategy is.

3. Any one with a fancy job title including the word "Strategy" is about to retire just as soon his stock options vest.

Dilbert knows what a strategy is.
![we dont do that](images/we-dont-do-that.jpg)
>sidebar 
>![cups](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS_ThDXl7Rpr4_ka4R45qb5_K82PAnKFRCCjtzcfLydbhQrt_y6)

A strategy is a decision **not** to do something.
Anyone who lists everything they can think possibly doing as their strategy does not have a strategy. As best they have a brainstorm.

>sidebar 
>### what a brainstorm isn't. ref de Bono (the following isn't the best)
>![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ3zMH2_tcSMIqQ1frE-zs5s3zICkzOt8-AkAsgAB7IdpRKUYTt)

## Strengths and Weakness
"Strengths and Weakness" is the typical start of a strategy brainstorm, particularly when looking at then opposition.
The information is good, but that's not how to make a strategy.

Attacking the opposition's Strength is suicidal. It's the Charge of The Light Brigade. It;s frontal attack.
[Sun Tzu]( https://en.wikipedia.org/wiki/Sun_Tzu)'s [Art Of War](https://en.wikipedia.org/wiki/The_Art_of_War) says that winning a frontal attack requires overwhelming -- three times -- the resources of the enemy.
For a current events illustration on how much people don't understand this look a [Move To Amend](https://movetoamend.org/) whose "strategy" to bet "Big Money buying elections" is to win elections (and in particular ratification of an constitutional amendent, which requires them not only to their opponent but to beat them by a margin of more that 3 to 1. Suicidal.

Attacking the opposition's Weakness is also suicidal. To explain this, I have to tell a story:

Back in the old days it was fashionable for Kings to invade a neighboring Kingdom.
Exploiting the technology of the times, the defending King would his valuables - his Gold, his Daughter - into the Keep at the center of his Castle, which contained the his soldiers, weapons, and his wife (or wives).

The Castle was build with the strongest walls it was possible to be build, and the attacking King who do everything he could to  breach those walls. 
"Everything he could" - that means he didn't have a strategy.

### The Ugly strategy
His Strengths and Weakness's brainstorm would rapidly determine that the Strengths are the walls, and would eventually figure out that weaknesses where the doors. Doors are, by definition, breaches in the walls. Placed designed for doing exactly what the attacking King wants to do: enter the Castle.

So his strategy might be, not to attack the walls, but to attack the doors - the weaknesses. See: it is now a strategy because it contains "not". It is just not a good strategy.

### The Good strategy
It is not a good strategy because the defending King can do "Strengths and Weaknesses" and come up with the same conclusion.
And he can do something about it: he puts extra defenses on the Doors. Draw bridges, portculless, boiling oil, and extra soldiers.

If he is really smart, he'd create fake doors. Parts of the wall that looked like doors, had the extra punishment for anyone who attached there, but not the weakness of having an actual breach in the wall.
When the attacking King attacks a fake door he is attacking something that is extra strong.

The problem with attacking the oppositions weakness is that you are making "knowledge" as the weapon of choice, specifically "knowledge of the opposition".  The opposition is capable of knowing itself better than you can know them. You think it is a door, and therefore a weakness. They know it isn't. They win because choose to fight with a weapon that they have the better one.

So what should you do?

You should attack the opposition's backside. 
Specifically the "back side of their strengths".
The Kings strength is the impenetrable walls. The back side of the impenetrable walls is that they are impenetrable. You can get through them. Nor can anyone else. Including the people inside the Castle.

And so the strategy that defeated the Castle technology was the siege. 
The attacking King stopped attacking the walls, or the doors, but instead used them to imprison the defenders.
And then they just waited for the defenders to give up or starve to death.
A much tidier strategy.

## The Better Strategy
At least that strategy won, but it is not the best.

All action planning should start with the one same question "What am I trying to do?"
If you dont know what you are trying to do it is extremely unlikely you will come up with the best way to do it.

(Of course not knowing, or declaring, what you are trying to do is an excellent way of hiding, from yourself or others,  that fact that you don't know how to do it. See [Human decision making](Humans-in-Automation))
>sidebar
>![clear strategy](http://pix.makestrides.org/cartoons/Dilbert_Clear-Strategy.jpg)

The Attacking King is trying to take ownership of all the wealth of the Kingdom. So he should observe that some of it - the King's gold and daughter - is in the keep. Almost none of it - just just soldiers and wives - is in the Castle outside of the keep, but the vast majority of it is outside of the Castle. It is the wealth of, or the wealth generating capability of, the people, land and other resources of the country.
While the gold and daughter are fiercely defended, or, imprisoned by the Seige, the bulk of the wealth is largely undefended, and up for grabs.

So the Attacking King grabs them, and the Defending King fires his Defense Strategy Consultant. (The purpose of Consultants is to agree with the client until the client turns out to be wrong and then be fired because it was "his idea")

## The Best strategy

Even a casual observation of the history of humanity shows that wars are unproductive at best and almost always vastly destructive. 
The Attacking King should realize that the vast majority of the wealth at stake is the wealth has yet to be created. 

His best strategy is to get together with the Defending King, organize the country to do science, develop knowledge and technology, and set up free and fair markets, regulated to prevents its intrinsic self-destructive behavior, so that the people can do what they do best - take care of their own interests - in a way that generates more wealth for everybody - including the Kings.


That's our strategy.

It has one of the most important attributes of a successful strategy: it doesn't matter if other players know what your strategy is.

A strategy that depends on secrecy of the strategy is inherently vulnerable. The obvious vulnerability is breach in the secrecy, but the equally dangerous one is that if you can work out what the best strategy ought to be, then so can someone else. Much better if it does not matter if they do; better still is a strategy that benefits by broadcasting it.

When Microsoft was busy cementing it's dumb luck into a unassailable monopoly it's future victims (at least smart ones) knew exactly what trap they were walking into, but could do nothing about it. Worse, doing things that leant against the Microsoft strategy actually hurt them, but had no effect in preventing the establishment of the monopoly, or on the log term negative effects. Their choice was to loose in the short run *and* loose in the wrong run, or just loose in the long run.

## Our Strategy



Our strategy is an open competitive Marketplace for tools - a single [eco system](eco-systems) based on mutual benefit.  The current closed limited marketplace for tools, which cannot keep up with the technology advancement, cannot embrace and exploit the power of algorithm writers nor support the needs of the with the algorithm writers, or for them to prosper.

Our chosen Strategy is called "Apps For Work". 

Our's is a real strategy. We decided **not** to do a lots of things:

1. NOT to attempt to capture the On Demand Garment Opportunity as unique new end-to-end provider.
1. NOT to make the OnPointManufacturing Factories the unique provider on On Demand Garment Manufacturing.
1. NOT to invest in competing against, displacing or purchasing any established Garment tools supplier.
1. NOT to invest in algorithms or tools in the Creative/Technical/Retail segments, other than demonstrations or "prime-the-pump".
1. NOT to invest in algorithms or tools in the Manufacturing segment, other than the required for our OnPointManufacturing Factories.
1. NOT to charge for, or seek profit from, interfaces or specifications or licences or programming that we invest in to define the solution or demonstrations or "prime-the-pump".

Our strategy has potential dis-benefits to the established Garment Industry tools providers, and confronts them with a [dilemma](The-Incumbent-Dilemma). However our solution offers them the best way out of the dilemma, whereas powerfully fighting back against the trend wont stop it happening and may make it a worse solution.

>sidebar![great plan](https://www.fourquadrant.com/wp-content/uploads/2016/02/Sales-Planning-The-Sales-Strategy-Template.jpg)



























# FILE:[eco-systems](eco-systems) 

_"Let's create an eco-system in which lots of programmers invest their time in making my product line better"_ 

That is much easier said than done. 

_"We are open; we have an API; we have documented a file format"._ 

Good things to be, to do, and to say, but not the whole story.

Open-source - a magnificently powerful movement than can reasonably take credit of much of that which is the Internet and the web, and therefore seismic changes in the human experience. 
But tell me again, why software should be free? 

[Richard Stallman](https://en.wikipedia.org/wiki/Richard_Stallman) famously differentiates between "free" as a in "free Speech" and "free" as in "free beer", and holds that open source is the former and not the latter. The reality is that it is both. Open source is free; the appropriation of value is just a different set of tricks. (Typically charging for services and support).

Much  good software is open source. Much good software is written by programmers in their spare time, without the expectation of making money out of it, or written because their projects needed it and they made it available as Open Source because "why not?". 
Much Open Source software builds on existing open source and the contagious attribute of Open Source licences require the derivative product be open source. 
This creates headaches for proprietary software companies but seeming not for the general open source community.

But question should not be how do we "take advantage of" the Open Source community -- because they are not going to be taken advantage of. 
They have as much right to a reasonable reward for the value that they add as anyone else.
Actors, and artists, and inventors and designers get paid for the value of their creation, but programmers should be expected to give their value for free? 

The eco-system we envisage will have a lot of open source software. The software we have invested in to start the ball rolling will be be open source. 
We hope that the "utility" Apps for Work that are obviously necessary will be open source, even if we dont write them. We hope that the open community will make better version of the ones we do make. 

But if you want to create an eco-system around your product line, you need to think about the needs of the people and companies who make up that eco-system. They are not interested in your bottom-line. They are not interested in hacking your obscure, perhaps undocumented, data formats or communication protocols. Their bottom line (whether it is dollars or nerd-points) depends on having the best bang for their buck. If you make it hard, you can expect them to be in the eco-system for your competitors, not yours. 
If you expect your eco-system to be your differentiator in the market place, you don't understand the dynamics of eco-systems.
If you don't care about their bottom-line, you wont have an eco-system to not care about.

Apps For Work is an eco-system for everyone. One in which players succeed by being good at what they do. One of the reasons [we might succeed](Why-we-Might-Succeed) is that PAAT is a nobody. PAAT is not an established player. Apps For Work and the Part Interface aren't the property of somebody who is big who might be the competitor of somebody else.

The operational Apps For Work system will be mixture of open source and proprietary software, as well as open source and proprietary product data. We reuse the concept of ["copy left"](https://www.gnu.org/licenses/copyleft.en.html), exploited by Open Source licences to keep people playing by the rules, to keep people playing by the [Apps for Work rules](Open-Product-Licence), so that software and product producers can appropriate a fair share of the value they add, and we use a open market system to ensure they get no more than their fair share. This is called the [Open Product Licence](Open-Product-Licence).

















































































# FILE:[Algorithms](Algorithms) 

Consider these two numbers, stored in a computer, (let's pretend computers use decimal; and, techies, tolerate my slight simplification):
```
  1000000
  0000001
```

Which one represents a million, and which one represents 1?

The answer is "it depends". It depends on the computer you are using. 
Banks typically use computers for the first number is a Million.
PCs and phones use computers for which first number is 1 and the second is a one Million.

THis is why when you use your phone to transfer $1, your bank's computer often confuses the request and transfers a $1,000,000 instead.

**No it doesn't!**

***
There are so called "little Endian" computers and "Big Endian" computers.
Back in the day this was a big problem (ironically, in the transfer of data from IBM PCs to IBM Mainframes). 

It is no longer a problem. Not because either "little Endian" computers or "Big Endian" computers have been abolished.

Instead when a number is transferred between computers the numbers are, in effect, labelled "little Endian" or "Big Endian" and some tiny little program will swop the order of the bytes so the recipient program does not get confused.

That little program is an "algorithm" - a very simple algorithm, but a very important one. You will notice that it is a useless algorithm unless it is provided with input: the number, it's endianness label, and the endianness of the recipient; and it's output must be used by the recipient, instead of the original number; and to do anything at all it must get control. (Execute!).

Imagine you had to do that manually. Not the swapping of the bytes, but telling a computer that the output file you retrieved from the LIttle Endian computer, needs to be operated on by the byte-swap-algorithm get it ready for the Big Endian computer. There was a day, you would have had to do that. But you don't want to be involved. You want the whole thing taken care of by programs talking to programs. Then, and only then, is the problem no longer a problem.

***

FaceBook, Cambridge Analytica, and the Russians, have Machine Learning algorithms. These are more complicated algorithms. They also require input (stolen personal information); they produce output (placing and content of provocative ads) that must be used; and we have to be stupid enough to give them control.

***
An algorithm might be as simple as swapping the Human Solutions representation of a pattern piece [which represents the Cut lines as polygon a certain distance (seam-allowance) outside of the piece to a Gerber representation of the piece [which represents the seams as a polygon a certain distance (seam-allowance) inside of the cut lines.
Of course we could just agree that one or the other is right, but that isn't going to happen, at least not for every possible set of alternatives, or we could just fix it with an algorithm.

As long as we have a system that allows that (even that rather simple) algorithm to get its input, the piece polygon  and the label (HS or Gerber) and what the recipient expects; that causes the recipient to use the output; and it gets control in the work flow, it is far more practical to solve the problem with a program, that to reach a universal agreement of a single form of everything.

***
A Machine Learning Algorithm might be applied to discovering better products. 
Target is renowned for it's "Big Data" ability, to shake out nuggets from it's sales and demographic data, to "target" customers with surgical precision. It is slightly less well known that they are a major apparel design and manufacturing operation. 
Given canonicalised product specification, such as all the dresses designed, manufactured and sold by Target, and the corresponding sales and demographic data, Machine Learning Algorithms should come up with predictions on dress designs that would be prefered by the customers and therefore sell better.

> if the idea that an algorithm can design dresses seems impossible to you, remember that it's just a bunch of numbers. As long it is semantically sensible numbers (not just a bunch of 1s and 0s), discovering correlations between the numbers that present dress and the number that represent sales is no different from using numbers to influence elections.

***

Automation is all about Algorithms. Simple or complex algorithms. It is about using software to replace tedious human actions, or actions that require the processing of too much data, too fast, and too much precision for a human to handle.

Creating an automated system is about connecting algorithms together. Programs talking to Programs. Whether the algorithms are fixing historical accidents (like endians and Seam allowance), or future accidents (Version 2 of something), or enabling a granularity of control - as needed by On Demand Manufacturing - or producing product designs and specifications that can be customized to customer requirements with surgical precision, to create higher value products, it is all about algorithms and our ability to efficiently and effective deploy them, and the ability of algorithm creators to appropriate their share of the value created.




# FILE:[Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work) 

We started by worrying about automated manufacturing. It is obvious that automated manufacturing requires a completely digital, computer processable, definition of the thing that needs to be manufactured.

The collection of information that connects to the CAD to CAM in CAD-CAM - that is sent from the "design" (as in CAD) process to the manufacturer (as in CAM) - is traditionally called a "Tech Pack" and consists of anything from a pile of paper to a set of computer files that can be sent in email,  or a zip file of computer files that can be sent in an email - particularly when you need to distinguish files about one product from the files of another product - one zip file per product.

So the Zip file of files about one product was our starting of the digital definition of the input to automated manufacturing.

This is where we went perversely wrong. We thought we were doing automation just like everyone else in the industry was doing automation, but we were wrong. Everyone is automating the traditional manufacturing industry - which acutely cost-focused, very low-cost (by using low cost labor), and optimized to long run manufacturing. Very large quantities of identical products. We were automating On Demand Products. On Demand Products are quantity-of-one products. On Demand Products sell on their uniqueness and immediacy - What the customer wants, how they want them, when they want them. On Demand Product manufacturing competes a long run manufacturing not on cost but on value.

But On Demand Products require that the "Tech Pack" be handled entirely by computers without help from humans. The help is not affordable, and should be unnecessary. We envisaged that the Tech Pack Pack zip file would contain exactly as it does now, but, in addition,  sufficient information to identify its parts without human intervention. The zip file must contain some form of "directory" and there must be some convention where the directory is to be found. We call such a zip file a "Super Tech Pack". It might contain, for example, an ASTM DXF file of the pattern pieces, and the directory would identify the file and that is was an ASTM dxf. It might contain a JPEG picturing the fabric, and a JPEG of the final product, and the directory which was which.

We observed that the kind of information and the possible formats of the information is very board and varied, and would increase over time. We observed that data formats such as the DXF have been a constraint of the information that can be contained. We observed that any need to include information that was pre-planned would present a problem. Therefore the directory itself - which just another data file - will itself become a constraint. Therefore we determined that the directory should be a Program, rather than a data file. The directory would be a program that knew where things were kept and what format they were in and could mediate between the content and the program that consumes the content. We called such a tech pack a Smart Tech Pack (STP) reflecting that fact that it had "smarts" in it.

Being a ZIP file that contains data and programming isn't good enough. A program is no use unless it can be run. Given that we are trying to automate the entire process we don't want the process of installing or running a program to be manual, or at least no more manual that desired human intervention for control.

There is a model of a complex computer system into which programs can be introduced and become operation trivially easily: Apps on a Smart Phone. A lay person can find (from the Play Store or iTunes) an App, choose it, install it, grant permissions and run it, and it has been done more a quarter trillion times. (Google reporting, for example of the order 100 billion App downloads per year). A lay person doesn't know what is happening and may think that a App is something trivial and a Smart phone a simple computer system. If is not. It is a complex operation of a sophiscated program on a powerful and complicated computer.  It is easy to have an "App for it" because it has been made easy.

Our goal is to make it as easy as that for Apps for work and as it is for Apps on your phone, and therefore adopted the term _**"Apps For Work"**_ to convey that notion.

Those readers who have been on this journey with us for a while, and have heard the term STP, should understand that the success of this venture depends generating a [network effect](Network-Effect). And that means getting the message effectively and efficiently to a wide audience. While you have an inherent interest in the topic, and we get to spend an appreciable time explaining what this is about, there are many many others for whom we may only get a sound-bite with which to communicate our message. Our chosen sound bite is 

**You can have "Apps For Work for your work computers as easily as you can have Apps for your phone."**





















































































# FILE:[The-Digital-Product](The-Digital-Product) 
## The Digital Product - Stranger than Fact.

Nowadays everybody knows how to do computing. Everybody knows how to click on a button with a mouse and make a window open. They understand that a window can be partially obscured if  another window is on top of it.

The problem with all this understanding and knowledge is that it is complete fiction.

There is no button to click with a mouse and a mouse can't click anything. And the window on the screen does not exist and cannot be obscured by another window that also doesn't exist.

There are just dots on the screen that are changed by a program.

These are fictions in the mind of programs. Everything in computing is fictitious. Even ones and zeros. At one time in the ancient history of computing a 0 was a hole in a punch card that hadn't been made and a one was a piece of paper that wasn't in a roll of paper tape.

These are very useful fictions. They create a world view for users who are unconcerned about and don't know about the realities that are underneath them. They are really fictions in the mind of people, deliberately placed there by cunning programmers.

We suppose the existence of a thing that is "the digital product". We have called it the STP, but now we call it an A4W (App For Work).

An A4W is the fiction that there exists a digital product. The `Part interface` is the programming mechanics that enable programmers to create that fiction.

You might be aware that you can print your document by draging it and dropping it on your printer icon. Of course your document the dragging the dropping and your printer icon are all fictions. Why can't I drag and drop my shirt on a cutter icon and have it cut by Shirt?[^1]

>sidebar[^1]: One of the answers is because it's a big deal. In traditional Manufacturing nobody cuts a shirt. they cut 10, 000 shirts. Which is a big deal.
>
>You can't drag and drop your movie script onto a Production Studio icon and have them make a movie. Making a movie is a big deal.
>
>But you can drag the video you took on your phone and drop it on the YouTube icon and publish your video to potentially millions of people. Publishing a video on YouTube is not a big deal. 
>
> The on-demand business changes the product development model towards a one at a time Manufacturing. Making a shirt becomes not a big deal.

If an A4W is the fiction that there exists a digital product, what is an actual digital product? It is of course anything the A4W wants it to be.

Is it a set of traditional files .... Some dxf files, a bill of material, and obj and an MTL file, and some control information Expressed in XML? Yes, it could be, as long as it also includes a part interface program that represents all of those things in the parts interface, so that a program consuming that digital product doesn't care about or need to know about the way this particular digital product is composed in ones and zeros.

Is it a product completely expressed in JSON? It could be as long as it includes a part interface program that reads the JSON and presents it at the part interface.

Is the real data in a SQL database? Yes it could be as long as there's a program in the a4w that exposes the real data at the part interface.

Is it solely a program, where the only data is a URL and access information to PLM that exposes a RESTful interface to provide the information about a product? Yes, as long as the program presents the answer at the part interface, no one cares.

Is it a program that husbands a bunch of standard data files in formats defined by committees over 5 years delivering an answer 4 years after it was needed and obsolete the day it was written? Probably not but it could be. Probably not because it's simply not practical to define those formats. By having a program instead of the formats we don't need the formats; we don't need the five years of committee. We can handle the inherent obsolescence of data formats.

Is the Part Interface magic?

It sounds like Part Interface is a piece of magic that allows any program to talk to any their program. It sounds like it is the [Babel fish](https://en.wikipedia.org/wiki/Babel_fish_(The_Hitchhiker%27s_Guide_to_the_Galaxy)). It sounds like science fiction. It sounds like it is the ultimate solution to obsolescence. 

It is not. And it's not Magic. The magic, if there is any, is that we can write programs in the future to fix problems that we did not foresee just as we can write programs now that fix problems we have now.

Just as it is a reasonable proposition that we can represent any conceivable product as a JSON structure, we can equally represent any conceivable product at the Part Interface. The only difference is that the part interface being a programming interface allows a program to do something that's not just using JSON. It includes for example the possibility that we forgot something that should be expressed in JSON. And so we have to create JSON2. A program will then receive JSON2 and have the problem of dealing with it. If there ever exists JSON2, it has to be a _program_ that deals with it. The part interface and the A4W structure enables a program to deal with it. It does not write the program. It does not actually deal with the problem; it only creates a place where the problem can be dealt with in a reasonably practical and pragmatic fashion.

This is how we have come to deal with evolving data formats in the Internet. Web applications on servers and web browsers have the problem evolving versions of the capabilities of the browser and the data formats that web applications use to talk to browsers. The approach of "stop the internet"  while everybody converts from version 1 to version 2 does not work.  Browsers and servers have to live with the fact that there are new and old browsers and servers that have to work together. The problem is fixed with programs. For example a server may provide a Javascript program that detects the capability of the browser and operates differently for an old browser. Or the browser has programming that it determines it is working with an old server and makes accommodation for it. It's always a _program_ that has to solve the problem. So if we can't foresee the problem, we can foresee the solution. The solution is to make a place for the program that fixes the problem. 

In the Apps for Work world you might expect in the future to have an A4W that is run by the
[A4W Manager](A4W-Managers) when it receives an A4W so that it has an opportunity to upgrade it's representation of some data.

More specifically one should expect A4Ws that handle [schema](Types-and-Schemas) differences. I have one A4W that is expecting the old schema or maybe just the schema used by some part of the industry but I have a subject A4W that produces its data according to a different schema. So there would be a Schema Transformer A4W that would fix the differences. More likely that would be a Schema Broker A4W that will figure out what transform is needed and find and run the A4W that performs the appropriate transform.

These things become possible because the `Part Interface` creates the fiction that there exists such a thing as a digital product who's actual reality is hitting behind the part interface, and so programs can be written that perform operations on such data without caring about the complexities of the realities of the product digital representation.

It is not the solution to all problems,  it is an organization of data and programming that allows problems to be solved in practice.

It's not Rocket Science. But it is Computer Science!

















































































# FILE:[Apps-For-Work](Apps-For-Work) 
You might need to read [The Digital Product - Stranger than Fact](The-Digital-Product) first, or perhaps [The Big Picture](The-Production-Process-diagram).

Our technical objective is for third-party programming (which means any programmer) to be able to fill "gaps" (which means perform any part of the process) in the product design and manufacturing process, in a way that allows programming function to be "dropped into " a system as easily as adding a App to a phone. "Apps for Work" to get work done just like Apps for phones get play done.

A technical approach is first to get "data" in to "programming space". This means that a programmer can spend his efforts on doing something useful with the data, and not on locating/accessing/acquiring the data. It means that the [ROI](Economics-of-Software) on that effort can be very much greater because the data available to work on is much greater. It means that "third party programming" could be widely available in a market, rather than necessarily custom provided for a narrow circumstance; it could mean custom programming for a narrow circumstance without cost of education or programming for details of the data used. "Third Party" does not necessarily mean "another company"; it could mean "another dept" or "someone who doesn't have a decade of learning a legacy or specialized data system".

_get "data" in to "programming space"_ means getting "data" to be available a single API, which means a single program execution environment, for which we choose the JVM, because "run anywhere". That limits the programming language to languages compilable to JVM byte code, of which Java is the principle language, but there are dozens of others.

We call this API the _**[Part Interface](The-Part-Interface),**_ and it means the technically precise thing called a "`Java interface`". A program that uses the Part Interface is the functional part of a App For Work. 
[An A4W file](Chapter-x-Apps-For-Work) is a file containing such a program.

The intention of the [Part Interface](The-Part-Interface) is *not* to constrain the "data" that can be represented at the API. We do this using the accepted "Object" idea. (That everything can be represented as an "Object" which is really just a list of name/value pairs, whose values can be primitives, or Objects).  The Object in the Parts interface is called a PartObject, and it is made up of named sub-parts that are called Parts, which can be a PartObject, PartArray or a PartValue (a primitive such as a string, number, or boolean). and can be 

The next problem is to get "data" (created/changed/added by "program") to flow in the next part of the process. Since we have decided that all data is available "through the one API", the "output data" must be available through the same API. We do this by an "Object Wrapper".   The data is provided to a program as a Part Object. That programmer uses that data and changes and adds to it and presents that result as a Part object.  We say the program "wraps" the input Part object (or objects) to present the output as a Part Object. Clearly this can be repeated over and over again with different programs providing successive layers of "wrapping".

Part Wrapping also solves the third problem. A program must "get control" in order to do anything. An automated work flow process means a series of programs getting control successively to work on the data.  A particular work flow process comes about because humans make decisions: someone decides that to use program A, and then program B and then program C.  Programs may also make decisions; perhaps B decides that it is really B1 then B2.  A human may make a decision for a single instance or for instances in general. For example, a human (perhaps a consumer) may choose her Dress Part ("myDress"), and then ask the Thinnerizer program to apply itself to myDress, and now myDress is thinnerised. Or The design dept may decide that Make3Dpicture (program) is always applied after FinalizeDesign (program) and before SignoffDesign (program).

Human decisions are implemented using a program (a user agent program). That program manipulates functions (classes) that work on Parts (classes). The consumer who wants her dressed thinnerized asks the agent program to perform   "new ThinnerizerWrapper(mydress) ". The design depts asks its user agent program  to perform new Signoff(new Make3Dpicture(finalized_design_part)).

btw
These programs might be rigid in what order things must be done, for two reasons.
1. It is logically impossible. For example it might be impossible to do "C" after "A" without first doing "B" because B generates information that C requires,
2. It is accidentally impossible because of implementation decisions. For example, the output of A contains all the information that C needs, but C only accepts that information in the form that B outputs it.
The intention of the Part interface is to eliminate the second case. It cannot, by definition, eliminate the first case.

Note that getting data into and out of programming, and getting control to the program, is only part of the story. There's a largely separate story on "[how the programmer gets paid](How-To-Get-Paid)". And there's how programs understand semantics. Semantics is a potentially infinite hierarchy, that is opened up with the Parts interface, but not solved. The next part of that story is [Types and Schemas](Types-and-Schemas).

	






















































































# FILE:[Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects) 
## Data files
"Inter-operation" is traditionally defined as the interchange of information in a standardized data format - for example as a "file" or as a "wire format". In many cases implementations of such inter-operation are such that humans are necessarily involved in the process. A human must ask the source program to 'export' that file, must transport to to near the target program and ask the target program to 'import'.  Sometimes its possible to "automate" this human activity, and some systems are built with that automation intrinsically (You don't ask a Web Server to export an HTML and then ask a browser to import it - but that's what happens when you browse a webpage).

Standard Data files rapidly become throttles on the communication between the two programs. Even if the two programs have a mutual understanding on the semantics of some data, they can't express it in the Standard Data File - and so something breaks. Usually the notion the Standard Data File is "Standard".

This suggests that "data files" are not the definition of the problem, they are not a necessary or essential element of a solution, and in fact they are part of the problem.

## Programs
The problem this "two programs communicating". Because that's how work gets done. I have a program A that does part of what I need done, and Program B that does some more that I need done. In the general case I want them to work an a single "thing" so I get both A and B to do their things to it. If A and B get get on and do that completely automatically that's great, because automatic programs can always be turned in to manually controlled programs, but the reverse in not true.

Note that the example of HTML files between web server and browser has evolved into program-to-program communications. Modern web application serve minimal HTML whose primary function is to hand control to a javascript program. Then the JavaScript program takes care of everything else, including dealing with vagueries and incompatibilities of browsers, servers and content.

## Classes
In Java a program is a Class, plus more classes. It might, for example, be a Class "Shirt" - that represents a shirt; most likely that Class would be a subclass of the Class SewnProduct, which might be a subclass of Class Product.

## Objects
Actually Class Shirt does not represent **a** shirt, it's represents **all possible** Shirts. To represent a particular Shirt on Object has to be instantiated. An object has it behavior defined by the Class Shirt but the facts that make it a particular shirt contained in the Object. 

So when a user works with my program A to say he wants a Green Shirt, that program A creates an Object that has class Shirt and has data that says color=Green. So when I want my program B to take over and do its thing, I want it to work on my **Green Shirt** not just any shirt or the set of all possible Shirts. It is the **Object** that needs to be communicated not (just) the Class.

In reality there's a lot more to being a Shirt than its color. More realistically there would not be a Class Shirt; there would be a Class SewnProduct and everything that makes an instance of SewnProduct be your shirt - it's color, it's patterns, it's buttons, and so forth would be values set in the Object instance.

Therefore the goal of the Part Interface is to enable direct program-to-program communication of Objects. And the goal when the two programs are separated in space and/or time is to also to communicate Objects.

Communicating objects through space and time is a little tricky ... so we intend that we provide a mechanism that does it for the programmer, with the minimum necessary complexity visible to the programmer. The objective is simple: A Part Object that has been created in one programming environment, by any means that a Part can be created, can re-appear in another program as if it had been created there. The Part is encoded into a file or a wire format, moved to the other system, and created into the original Part.


















































































# FILE:[Programming-System](Programming-System) 
![Big Picture Schematic](images/big_picture_schematic.jpg)

1. Product data exists in all sorts of files such as DXF, OBJ, JPG. The normal way to send a bunch of files is to collect them into a ZIP file.

2. A program that tries to understand the semantics of those files, needs help to know what's what, for example a directory. But instead of a directory we have a Program P included in the ZIP that knows what's-what. That program makes the content of the zip part available to other programs using a standard interface, the `Part interface`. 

3. "What's What" is two questions. "what is the 'final_product' picture?" means which file is it (answer "/images/p12543_final.jpg") and "What kind of thing is it?" (answer a "jpeg picture"). The `Part Interface` exposes the "what kind of things is it?" by streching the notion is Schema, or Types. Everying is "Typed".

3. There's a standard format for a ZIP file that's and arbitrary collection of files, plus some well defined files including a Program. The format is a WAR (Web ARchive). 

3. A WAR file is a file so you can do things with it that you can do with files, like copy, and delete, or attach it to an email, or download or upload to a webpage (ie a server). It is our "interchange file".

4. There's a particular, very common, type of server, a Web Application Server (WAS), to which you can upload a WAR. When you upload and delpoy the WAR, the WAS runs it's programs in a Java Virtual Machine (JVM).

5. We have defined a simple, built-in way, of a program that is a `Part` to register it's existence within a WAS (if the owner of the WAS permits it, which means the owner made the WAS "Part Aware". Once one Part has found another Part they can talk to each other (ie one Part can find out what data the other Part has) using the `Part Interface`.

6. One of the requirements some Parts have is to talk to humans. Humans use browsers. Parts in WARs running is WAS can be asked to show itself in HTML, or, more generally, as JSON. This means it sends it's data hierarchy (NVH) to he browser and some javascript programming interacts with the user to show and, possibly, change the JSON.

7. We provide default mechanisms for handling the JSON. We add "schema/type" (T) to the JSON, and our default javascript (TBroker.js) divides up the Type-JSON according to the Type and passes it to Type-specific handlers (Thandlers) written in javascript, default versions of which we provide, but also we provide a plug-in mechanisms so that existing useful Javascript libraries can be used to handle Types.

















































































# FILE:[Why-Java](Why-Java) 

The programming language is an "implementation decision"? No!

Well, technically yes, because there are many languages that compiled to JVM bytecodes, and our requirement is that programs run on the JVM. A Bleeding Edge trendy language such as [Scala](https://www.scala-lang.org/) compiles to the JVM and Scala objects and Java objects can be used interchangeably.

So there is an implementation decision to choice among those languages, but it is not a choice among "any langanguare that is compilable to the JVM" .. it is programs that **are** compiled to the JVM.

The practical reality is that Java is the chosen language for Apps For Work, and it is not an implementation decision. 

The reason for this is that the problem is to get programs to talk to programs, because it is programs that produce data, it is programs consume data, and it  is programs that add-value to data. 

The value that program adds might be coming of out of the head of human, but it is a program that stores that value into data.

The consumer of the data might be a human looking at a visual representation of what the data means, but it is a program that deciphers the data into a that visual representation.

Humans do not look at, write, or change 1s and 0s. Programs do.

It is not a datafile, available for a program to parse into data that it can work with, because that creates two problems and solves none. Making it "available" and "parsing". Making it available introduces humans to the process. I don't want to have to "make available" the data to a program. It's the program's job to get it. And if a program has chosen to serialize the data, and, in doing so, imposes on another program the need to deserialize it (parse it), I - as the human using this system - don't care. That's the programs' job.

So Java is the language for Apps For Work and the Part Interface is how the language is used communicate the data, and Schemas are how programs understand the data to the extent that their understanding isn't hardwired.

Java is the best choice because

1. Java is [portable](A4W-is-a-Portable-Object). Billions of systems can run the JVM. Any that does not can be made to do so easily, or if not they need to be euthanized.

2. Java is a powerful "traffic cop", meaning that it connects to anything. It communicates natively over TCP/IP, and through the JNI to other programming environments. (See, for example, the OPM Software Structure](OPM-Software-Structure). This means that where the "real" data and/or algorithm is not in Java, a java language adapter can be written so that is "appears to" in the JVM, hiding the complexity for all other programs.

3. Java is now so firmly established in the programming industry that it isn't going away. Java, along with Javascript and SQL, are most common programming languages, meaning that skills are available (though not necessarily cheap).











# FILE:[The-Production-Process-diagram](The-Production-Process-diagram) 
> fixme. could use some pictures. may be a 'diagram'.

Imagine a fully automated product design and manufacturing process.

A human describes what they want, and  a series of robots and machines in a process orchestrated by computers turn the concept into a physical manifestation.

Draw that process on a screen.

A flowchart paradigm might be a good way to draw it. A series of processes with connections. Some processes go through does diamond shaped boxes which mean a choice of flow. In programming they represent if statements with a different flow depending on some condition.

The process boxes mean that the input is turned into a different output.

The data flow through these processes represents the digital product. Some processes would be enhancing the digital product specification, for example by determining the structure of the product in the way that a structural engineer adds to the designers plans beams to keep the house up or a technical designer adds darts to the creative designer's output to implement the appearance she wants.

In the manufacturing process the processes would be taking actions. The picture on the screen would represent a machine processing the physical product, such as sewing the dart.

fixme: add pictures of flowchart

A decision Diamond might represent a choice such as the decision to send the product to the buttonhole machine based on whether it has buttons. This might be a production planning decision since whether or not it has a button was known before the product started Manufacturing, or it might be a real-time decision such as which buttonhole machine is currently set up with the right thread color.

Each of those boxes in the drawing represents a piece of programming possibly connected to a piece of equipment. The box has inputs and the Box has outputs: they are the digital product and may represent also physical work-in-progress for the creation of the digital product.

For some boxes, there may be human input. For example the box in the design process that collects from a human wisdom on the appropriate Fabrics for this design. Another box maybe the quality assurance box which takes input in the manufacturing process from a human who decides whether the current work-in-progress meets the quality specifications. Or the input may be as simple as "yes I have done that", or "yes I approve that" for a process where the physical processor for this box is actually a human. 

Imagine instead of the drawing on the screen being an after-the-fact representation of what is happening, that the act of creating the drawing is the act of constructing the development and manufacturing process, and that changing the diagram is the act of changing, or at least planning a change, to the actual development and manufacturing process.

Adding a box to the diagram adds an app to the process. Connecting two boxes together define input and the output and the processing sequence for the apps.

This implies a digital product. A computer readable, computer processable, representation of the object that is being worked on. The object that starts as a representation of the concept, gets enhanced step by step by processes in the design stage, and gets interpreted into physical actions to create the physical product in the manufacturing stage.

And of course the digital product would be used to create the product offering that is represented at the retail stage.

The boxes are apps.
It implies a selection of apps. Apps that accept the input digital product and that recognize the relevant parts of that digital representation, and that produce new relevant parts of the digital representation that can be consumed by other apps.

To make this practical it requires the apps fit together like Lego bricks not like pieces of a jigsaw puzzle. Apps that are flexible in where they fit not apps that fit in the one and only place they were designed to fit. That doesn't mean magic. You will never able to fit the app that sews they seem before the app that cuts pieces to be sewn. You will be subject to the laws of logic and physics. But you should not be subjected to random restrictions caused by Data representation issues.

But nor will this require superhuman preciense. There will be Data representation issues, because history created them and imperfect foresight will continue to create them. But suppose these were just another app. If you needed to connect app A to app B but A and B were not quite compatible, then maybe you can find app C to place between to fix the problem.

You'd want a vigorous Marketplace for apps that solves problems automated specification enhancements, and controlled manufacturing steps. You would want new bright ideas on how the process can be made better or make better products or products to sell better. 

You would want apps that implemented a new bright idea to be dropped into your processing system faster than your competitor could drop it into his. Or least not be the one who doesn't have it.

You might not like the flowchart paradigm for describing the sequence of operations in your design manufacturing process. May be some programmer comes up with a different paradigm for manipulating those processes and decisions. You might want to use several of them in the same way that a house designer looks at two-dimensional plans and three-dimensional representations and animated fly-throughs, as different ways of looking at the same proposed house.

These processes are "[Apps For Work](Apps-For-Work)". 

The digital product specification is also an App For Work, although you may have a harder time conceiving of a "Shirt" as an App. See [Data Vs Function](Data-vs-Function) if that worries you.

"Apps For Work" that need to talk to humans do so by having a browser interface. All Apps for Work need to be able to show a human what they contain, and so are able to show themselves on a browser. Some Apps for Work will allow humans to change what they contain. 

Apps for Work that need to talk to other Apps For Work (which is likely to be all of them) do so by using the [Part Interface](The-Part-Interface). The Part Interface is a very generic mechanism that allows one App For Work to ask another App For Work a question and get the answer. The same interface, look at from the other direction, allows an App For Work to provide an answer to the App For Work that is further down the process. The answer may be direct repeat the answer it got, or additions answers, or answers to questions that prior App for Work didn't know. The answers can be stored in the App For Work, or acquired of the internet or computed on the fly. _**you don't care**_. Nor does the prior or successor App. This is how Apps fit together like Lego bricks, not jigsaw puzzle pieces.

Apps for Work that make Apps For Work into different Apps for Work use the "[Function Part Interface](Function-Parts-and-Apps-For-Work)". Apps For Work that orchestrate other Apps for Works are called [Apps For Works Managers](A4W-Managers). They need to be told what Apps for Work to work with, or better still find out for themselves. Apps For Work use the [Part Registration interface](Technical-details-for-A4W-registration) to announce that they are available to be worked with.

"Apps For Work" are things human's manipulate, in the same that humans manipulate files or emails or MicroSD cards. A MicroSD card is actually mostly plastic and copper connections. The "meat" of a MicroSD is a silicon chip that is almost too small to see, and far too small for human fingers to manipulate or connect. Nor would normal humans know what to with it, beyond plugging it into something that knows what to do with it.

The "meat" of an "App for Work" is called a "Part" which is a JVM programming Object that programmers makes and know what to do with. A "Part" can have the "plastic and connections" added to it to make it into an "App For Work". This can be done automatically using the default "plastic and connections", which take care of the housekeeping for a default display of the part and registering the Parts existence.  Except for Programmers who want to provide custom "plastic and connections", programming concentrate on the "meat": the Part.

















































































# FILE:[Canonicalization-of-Data](Canonicalization-of-Data) 
#### tl;dr
Any 'thing' can be represented in JSON. Add 'Types' so programs can understand what the 'thing' is. And we don't need syntax.
***

[Canonicalization](https://en.wikipedia.org/wiki/Canonicalization) is key to the development of Information Systems because it enables a program to work on more data, which raises the value of the program, which increases the likelihood that any given program will be written, which increases the value of presenting data in a canonical form.

The earliest computers stored 0's and 1's in forms that were entirely specific to a particular computer and program. A program (which would be entirely specific to that computer) would "know" that 0's and 1's at an entirely specific hardware physical location had significance "known" only to that program.

### 'Files' canonicalized collections of bits
The invention of "files" - named collections of bits - 0's and 1's - that separated the program from the knowledge of the physical location enabled programs to be written that manipulated the "files" in a general purpose way - for example to "move" or "copy" a file, or de-fragmenting disk space. Such programs are a core part of the "Operating System". This is canonicalization of 0's and 1's at a very primitive level. Important concepts are "opacity" and "description".
The content of the files is opaque to the operating system; it associates no meaning to the bits. But it can do the jobs of copying and moving and defragmentation because it has a description of the bits external to the bits themselves; specifically it knows the length - the number of bits that make up the file. On the other hand, the physical location of the bits is opaque to the program using the file. This implied a Programming Interface (API) so that program can read and write bits, without knowing where they are stored, and the program and operating system can maintain a common knoweldge of how may bits make up the file.

### 'Characters'
A convention that bits could be interpreted in groups of 6 (later 8, now up to 32) bits and deemed as representing characters such as "A" or "é" or "側" enabled programs to be written that maintained consistency between, for example, keyboard input, word manipulation, and printing. Unfortunately the conventions evolved erratically leading to confusion - perhaps between "é" and "側" - which is no longer a problem, having been resolved by description (the identification of a code page), and canonicalization (let's all use 'utf8'). Note that description and canonicalization work hand-in-hand. If data that described as "Ascii" needs to be passed to a program that requires 'utf8', a program can translate Ascii code points to the corresponding utf8 code points. This is not always perfect because the reverse case - a program expecting Ascii but reciveing utf8 can only be done if the utf8 charcaters contains only characters that are representable in Ascii. "A" yes,  "側" no, or "é" may be.

### 'Tables'
The success of [SQL](https://en.wikipedia.org/wiki/SQL) depended on the canonicalization of both the representation of data and the representation of a program.  The former being the idea that (all?) data could be represented as "tables" - set of columns and many rows. The latter being a specific language to express operation on such data. This enabled many programs to be written that did useful things with the data, so as to vastly improve the productivity of programmers for getting value out of data. A programmer can write SQL that says `SELECT sum(balance) from ACCOUNTS where customer_number=12345` without caring about how the data is stored, or how the relevant data is found. Another programmer can write indexing algorithms without caring what data it might index, and another can write access path optimization. None of them care about where the data files are kept by the hardware, or how an "A" is represented as bits. The programmers one line of SQL invokes use of thousands of lines of programs, and those same programs can get used by thousands of instances of one-of-of-SQL.

In spite of the intense desire of SQL fans, not all data fits comfortably in tables, and they have been forced to admit the existence of "unstructured" data. While this can mean a `Blob` of 0's and 1's that SQL does not understand, it has come to mean data that is structured, not in tables, but what programmers more generally call an `Object`.

### 'Objects'
The term `Object` is intentionally vague. It's merit is that it can represent "anything"[^1]. It's the Computer Science solution to the problem that programmers must represent "anything" that exists in 
the [real world](Canonicalization-of-Data#everything-is-an-nvh), or even an imaginary world. 
If someone can conceive of "it", some programmer must represent "it" on 0's and 1's if she is to do programming on "it".

>sidebar[^1]:
>## Everything is an NVH
>    A Name Value Hierarchy is how everyone - programmers and normal people - describe everything. It is the semantic content of [JSON](JSON-and-the-Parts-Interface) and XML and programming Objects.
>    ```
>    The Multiverse
>      /Our_universe
>        /The_milky_way   **Type="Galaxy"**
>           /our_sun
>             /earth
>               /usa
>                  /com
>                     /mydomain
>                        /myserver
>                          /myapplication  **Type="web application"**
>                            /my_garment_collection
>                              /my_shirt   **Type="sewn Product"**
>                                /left_sleeve
>                                   /patterns
>                                      /polygon
>                                          /line
>                                             /point
>                                                /x   **Type="coordinate"**
>                                                   /digits **Type="number"**
>                                                      /3
>                                                         /1 **Type="bit"**
>    ```
>    Unfortunately we make life gratuitously hard for ourselves when we make arbitrary distinctions in the hierarchy
>    ```
>    The Multiverse
>      /Our_universe
>        /The_milky_way   **Type="Galaxy"**
>           /our_sun
>             /earth
>               /usa
>                  /com
>                     /mydomain
>    ```
>    ```                 
>                        /myFILEserver **Type="file server"**
>                          /myapplication  **Type="file folder"**
>                            /my_garment_collection **="zip file"**
>                              /my_shirt   **Type="folder in zip file"**
>                                /left_sleeve  **Type="folder in zip file"**
>                                   /patterns    **Type="dxf file in zip file"**
>                                      /polygon    **Type="AutoCAD format Section"**
>    ```
>    ```
>                                          /line
>                                             /point
>                                                /x   **Type="coordinate"**
>                                                   /digits **Type="number"**
>                                                      /3
>                                                         /1 **Type="bit"**
>    ```
>    None of those distinctions in the middle section actually help anybody. The distinctions relate to physical manifestations of the hierarchy that should not concern functional programs, and waste programming and make people have to do things they shouldn't need to do. The approach for the `Part interface` is to canonicalize the entire hierarchy from end-to-end,so that everything is just a named thing inside of a named thing, and where the "types" that the program(mer) needs to consider are semantic "types", not physical manifestations. So that , actually, [everything is an NVTH](Types-and-Schemas).


Programming systems have many different realizations of `Object`, but many (most? all?) can be canonicalized as a Name/Value Hierarchy. That is to say an Object consists of a series of Named Values, where some of the Values are themselves Objects.

[JSON](https://www.json.org/) is a widely used syntax for expressing a Name/Value Hierarchy as a string of characters. JSON's evolution is a "modern day standard" story. It was created by one person, [Douglas Crockford](https://en.wikipedia.org/wiki/Douglas_Crockford), not a committee; it was adopted because of its usefulness not by edict. It became a standard by Douglas Crockford's declaration and a Standard by adoption as is by a Standards Body.

### Syntax
JOSN's wide adoption can reasonably be interpreted as an accepted form of canonicalization of Name/Value Hierarchies, _as a character string syntax_, and by implication Name/Value Hierarchies abstract of syntax. Most programs and programmers don't deal with syntax (except when swearing at compilers for "syntax error"). For example in javascript the typical involvement with JSON-as-a-string is
```
   var o = JSON.parse(json_as_a_string);
   ...// all interesting work is performed on javascript objects
   var json_as_a_string = JSON.stringify(o);
```
that is to say all the interesting work is done operating on the NVH in the form of a native (javascript) object. The manifestation as a string is only necessary when force to communicate _as a string_, which is introduces all the complexities of syntax necessary to to create a linear string out of a complex structure. The syntax describes the structure in ways that are unnecessary in the NVH's native object representation:
* [ represents beginning of the string representation of an array
* { represents beginning of the string representation of an object
* " represents beginning of the string representation of an string
* " represents end of the string representation of an string, unless it is preceded by \ in which case it doesn't end the string.
* etc.

In any decent programming system the length of a String is a known fact that is not determined looking for a " that is not preceded by a \\. Inserting a " in the middle of a string does not confuse the programming system into thinking the string stops at the ", nor change the meaning of what is "after" the string. These are problems caused by reducing the NVH to a string. There are non-decent programming languages, specifically C and C++, which have _exactly_ that problem but using the character whose byte value is zero, rather the quote character as the terminator, on the grounds that users can't type the character whose byte value is zero. However malicious programs can, so the result of the that idiotic programming idiom was "buffer overruns" and the birth of the multi-billion dollar disaster - the malware industry. The representation of complex structures as flat strings is an accident waiting to happen.

### Name/Value Hierarchy
Therefore the true ("should be") canonicalized form of data exchange between two programs is the NVH, *abstract of any syntax*. Representation as a String in JSON format should be no problem, when it is necessary, but should not be a necessary part of communication between the programs.

[The Part Interface](Chapter-x-The-Part-Interface) is defined with intention of being a convenient, uniform, and adequately powerful programming interface across which two programs can communicate an NVH.

### Types
NVH's on their own aren't enough to modularize the semantics of the data. We need [Types and Schemas](Types-and-Schemas).
























































































# FILE:[How-To-Get-Paid](How-To-Get-Paid) 
>sidebar 
> ## tl;dr;
> We use the fact that people expect to pay for physical products to pay for software that helps created the products.

The internet has become the place for free stuff. There is an expectation that you can get everything you want without paying anything. 

This is a problem for any product  that is essentially ones and zeros and that that can be copied for nothing and distributed to everybody.

Companies that make things that are essentially ones and zeros have come up with all sorts of tricks to try and get a return on their investment. It is more than reasonable that they can get a return on their investment but it's not reasonable that it depends on [how good a trick they have](Getting-Paid-for-Software). 

 

## The Solution
The marketplace we are targeting creates an interesting opportunity for a merit based way of making money.

Firstly it is assumes that you will be making money not just taking money. It's actually not difficult to make useful valuable software that is worth money the problem is appropriating some of that value so that you get a return on your investment. 

So we are referring specifically to software that adds value to the design and specification of a physical product. Rather like the idea of a dongle we are going to tie appropriation of value of software to a physical thing except that the physical thing is not only actually useful it's actually the only thing that the customer wants.

The customer doesn't want your software the customer doesn't even want the designer that yourself for produces. the customer wants the dress or whatever it is that you're software has helped her create.

Not only is the dress ultimately the only thing of value the customer wants the customer actually value is it and does not expect it to be free. She is willing to pay money for it and expect to pay money for it.

So our way of you appropriating money for your software has these few steps.

During the course of going from the idea of a physical product 2 the physical manifestation any software that is involved in that process becomes part of an audit Trail. That software my also include in the audit Trail the identity of people who are involved in that process. Think for example of some software that assists a creative designer to capture her creation the audit Trail can maintain the fact that the creative software was used but also the fact that that particular designer contributed her expertise.

Secondly for any given piece of software we suppose the existence of some data that isn't required in the purchase or customisation process but is required for the physical manifestation of the product. Search data is liable to be unique 4 any given piece of software but the general example would be a visualization of a dress is different from the instructions for how to Cut & Sew the dress. The visualization May well be used in the retail purchasers decision process the instructions are only required for the manufacturing process. So assume that the latter are capped in a Secure Vault associated with the product that's being visualized but not accessible to the customer or anybody sneaky software.

At some point you hope a retail customer will decide to buy a product into which your software has added value. At that point there is a Control process that takes the money and distributes it not only to The Entity that's going to manufacture the dress but also to each of the software contributors or there named operating in the process of creating the dress.

The price of the product offered at a retail platform is the sum of the price ask for by each of the contributing elements including the retail platform itself the manufacturer all the software all of the operators of that software including both their costs and their desired profit share. Conceptually this could be as simple as thearithmetic some of dollar values or of percentages of the retail price, or as complications set of rules that it's programmers are capable of coming up with.


When combined with suitable open retail platforms such as those that would allow arbitrary software to offer alterations enhancements and changes to the product, so that it can run your software and offer and improved product at an enhanced price, this puts the direct value of the software directory in front of the person who should most value it and who can decide if the value is worth what is being offered.

This strikes me as the most direct free market in software that could be made. You show the customer what you are software did how much you want for what it did and she decides whether it's worth it. 
Your software sits right next to anybody else is software who can offer a better result or a lower price or something that the customer would prefer to have. It doesn't guarantee you an income from your software but it gives you an opportunity to sell it.

In our view of an open system of product specifications you don't need to own an entire end-to-end product design and Manufacturing system you can slot into the system in the same way that you could make a plugin for your favorite IDE, or an add-on for your browser, or all of those things that we have learnt come from open source and open systems.
# FILE:[Open-Product-Licence](Open-Product-Licence) 
> fixme . This requires a version of OPL that is readable by normal people.

## Open Product License (“OPL”)

This is my pseudo-legalistic brain dump on what should be in the OPL. 

SHOULD/MUST/MAY are meant in the sense defined in RFC 2119 (https://www.ietf.org/rfc/rfc2119.txt) [and cross referencing might be a good idea)

See https://www.gnu.org/licenses/gpl.html. This is the granddaddy of copyleft licenses. I think we are more likely to be successful if we are as similar to that as possible, or, where we are necessarily different, be 100% clear on the difference and why.

note 
1) it is copyrighted!
2) it is “chatty” vs legalistic
3) it expresses intent [my IBM corporate lawyers eschewed expressions of intent in legal documents. I like them – it seems more likely that your intent will be achieved if you say what it is.
4) we need to understand the case law around these licenses
5) we should consider the use of  “or any later version” (Para 14 ibid)

### Draft OPL
#### Preamble
[tl;dr; everyone can benefit from sharing “product information”. we use copyright to get the law on the side of getting everyone to play by the rules so that each entity appropriates the appropriate benefit from what they do. ]


whereas
PAAT, its collaborators, contributors [etc] “PAAT” is the “owner” of copyright/IP in the A4W/Parts interface (“Works”)
Note: “Works” are “owned” by multiple contributors, (Paat, Gerber, HS, Rammi, MIT, ABC co, etc) [ie that should be our goal] and therefore this license  is also a mutual license/obligation among and between the contributors.

whereas 
such “Works” enable a program to create, read , modify, add to, an object “A4W” which is a programmatic container for descriptions of (things!).

And, in particular, without limitation, an instance of A4W   contains zero or more objects (“Attribution(s)”) which programmically describe ownership claims on content in the A4W.

“PAAT” licenses  YOU to use “Works” provided that

1. YOU MUST not create, read , modify, add to, an “A4W”, in any way other than by the use of “Works”

2. YOU MUST not [mess with] Attributions.
         Mess with: change delete, conceal, prevent access to, detach, falsify, counterfeit, mis-attribute, corrupt --- etc
  
 	[tl;dr; what comes in in an A4W goes out in a A4W ]

3. YOU MUST honor the terms and limitations imposed by, and expressed within, Attributions of STPs you or your tool use (modify, etc).
        [including (just for emphasis) a prohibition on manufacturing or supplying as a physical product
       and/or a quantity. [I envisage a rule (1) This A4W is not permitted to be manufactured or fulfilled (meaning payment is required before it can be (2) This A4W has been approved (paid for) for a Quantity of 1 (only) manufactured by XYZ. Inc.(only)]

4. YOU MUST NOT use information acquired from an A4W in any way unless permitted by the associated Attributions, including for example – unless the A4W attribution say that the material is public domain (or something like that!, which it normally would *not*) – you cannot use the information outside of the scope A4W. Example: you cant copy the pattern information (product design) out of an A4W and print it as a blueprint and make things using the blueprint.

	[tl;dr; what comes in in an A4W does not go anywhere else ]

5. YOU MUST  not construct a tool that enables a third party (eg a user directing your tool or a program directing your  tool or your tool operating autonomously) to do things that would be a breach if you did them.

	[tl;dr; if you aren't permitted to do it, you cant make a tool that does it, or helps anyone do it ]

6. YOU MAY include “attribution(s)” in A4W's created by you or your tools, provided they are in good faith.

	[tl;dr; you can claim credit for use of your tool ]

7. YOU MAY (SHOULD?) include “attribution(s)” in A4W's modified by you or your tools, provided they are in good faith, including limiting the claims to the modifications and additions.

	[tl;dr; you can claim credit for use of your tool – but only for the bit that it did]

8. YOU MAY (SHOULD?) include “attribution(s)” in A4W's created or modifed to your tools, operated at the behest of a person to claim that person's right in the IP created by them and put in the A4W.

	[tl;dr; you can help people claim credit for what they did ]

9.You SHOULD (are encouraged to?) mark A4W's that you /your tool creates/modifies with “Derived Works Permitted” and encourage users who operate the your tool to do so.

[tl;dr; you get benefit from people providing STPS, sso you should allow peope to get benefit from the STPs you create and/or your modifications ]

10. This should apply regardless of whether therefore exist any mechanism to prevent, or police, breach, or whether mechanisms that exist are “effective”.

	[tl;dr; it is not legal do illegal stuff just because we can't stop you ]

11. You MUST not (nor may any tool you make) circumvent or attempt to circumvent any mechanisms that protect the integrity of Attributions.

	[tl;dr; you cant break our locks, or help people break our locks (even if they are breakable) ]


















































































# FILE:[How-to-write-Software-To-Design-Clothes-in-3D](How-to-write-Software-To-Design-Clothes-in-3D) 


The state of the art for designing in 3D is
1. Design it in 2D
2. Add the [Construction Information](Construction-Information) - that some one "just knows", because the 3D software doesn't "just know". It has to be added by humans.
3. Draw it in 3D
4. Throw the construction information away and have someone in manufacturing who "just knows" recreate it.

If you dont like the result, go back to #1, rinse and repeat.

Show a millenial a 3D picture of a dress, that she's wants to be a bit shorter, and she will stick her finger on the screen at hem, swipe her finger up and wonder why the hem doesn't move with her finger.

It should. Obviously.

* Poke the side and make it tighter.
* Pull the side and make it looser.
* Pull the neck line and make it sluttier.

Why is this impossible?
It isn't!

The reasons given for why it is not done are:
1. It is impossibly complicated to deduce the altered 2D patterns from the altered 3D shape.
2. It takes too much computer power to rerender the 3D shape.

That's not how computers work. 
It is analogous to saying that we can't do WYSIWYG editing of documents (making change directly to the image of a document with all it's fancy fonts, kerning, and other visual effects), because we cant figure out how to turn the user's movement of some pixels into the changes in the source document.
And that we can't rerender the document with all it's fancy fonts, kerning, and visual effects at the speed that the user moves those pixels.

Those facts are true, but we can do WYSIWYG editing of documents.

The reason we can do it is that actions of the user do not move pixels. Actually they do not anything at all except send signals to software conveying the fact that user swiped her finger or moved the mouse (not thing on the screen, the thing in her hand). After that it is up to the software decide what that means.

The software does not change the pixels and try to figure what that move implies to the document. It changes the document and then rerenders it to find how the change to the document changes the pixels.

And it cheats. 
It only rerenders the pixels you can see, or even just the pixels you are focused on. 
And if all else fails, it changes what it renders to be something that it can render fast enough. 
Humans are easily fooled. 
The software can catch up on the rest of the rendering while the human is looking at something else.

You might ask "how does the programming know that the changes made to the 2D version of the dress are the changes that the user intended?"
The answer is: it doesn't.

The analogous question is how does the programming know that the users movement of the mouse (the thing in her hand) moves (with great precision) the thing on the screen the amount she intended. It doesn't. It just moves it a bit. If is not the amount she intended then she move it again,slower or faster, or in a difference direction. All of the precision is in the hand-eye coordination. The mouse hardware isn't very precise at all. 


The computer will train the human to feed it what it wants, and long as it doesn't make the relationship between what the human does and what effect is too complicated for humans.
What really helps though is predictability, which comes down repeatability. The same action gets the same result. Similar actions get similar results. 

So, dear Programmer Reader, go do that for a dress, or rather a garment, or rather any `Part` that has 2D  pieces and Construction Information. Make your Billion dollars.

Which get us to [How to fix the Construction Information Problem](How-to-fix-the-Construction-Information-Problem).




















# FILE:[Construction-Information](Construction-Information) 

## Making Clothes for Programmers[^1]

>sidebar[^1]:(Shortening sentences - like tweeting - is dangerous: I mean "Here is information for programmers about making clothes".
>Making clothes for programmers is much the same as making clothes for normal people).

Making clothes is the process of chopping up a sheet of cloth and then sewing the pieces get back together again.
I once led a team of people who involved in making nuclear submarines. It's basically the same process: you cut up steel into pieces and then you weld them back together again.

If you are a programmer reading this then you are asking the most obvious question "Why would we do that?"

And if you are a mathematician you would be happy with the statement "imagine that a woman was a sphere". 
So let's imagine that a woman is a naked sphere and our job, Mister programmer, is to put clothes on her.

If you are a programmer reading this then you are asking the most obvious question "Why would we do that?"

The problem is that the only material we have to make clothes out of is two dimensional and she isn't. We can cut a flat circle but the circle doesn't fit the woman, not even a spherical woman. On the other hand if you cut out a segment of the circle. That's like cutting a slice of pizza out of a pizza for you technical people and then join the pizza together along the cut lines, you have to bend the pizza into a cone - a 3D shape - in order to get the join to work.

Your pizza, made into a cone, will fit the woman who is a sphere the better than your flat cloth. Not much better; it would fit better if she were cone shaped.

If you cut your pizza with a wavy line and join the wavy lines together you can change how the pizza fits the woman. 

For example if you make the cuts so that they are convex to the piece of pizza that you are removing, then the join the cut edges you make a cone that is more rounded. This is particularly useful if you happen to be fitting to something that is a rounded cone shape.

tl;dr; we we cut pieces of cloth and join them back together again because we can turn to the 2D cloth into 3D shapes that fit the target 3D shape. 

So the skill of a technical dress designer is to figure out what 2D shapes will make the right 3D shape that the creative dress designer wants.

An obvious question that a programmer would ask was how does the person who actually assembles the pieces know which pieces put yourself together. 

The obvious answer is that the technical pattern designer tells her. Obvious yes. True no.

In typical garment making someone that further down the line is going to have to figure out how the pieces go together, and mostly they figure it out because they "just know".

_"That's a sleeve. It gets sewn into the armhole. And that's the two pieces that when sewn together will make an armhole, that the sleeve is sewn into."_

This is all very well for people to do, but it's a bit hard for robots to do. It's also a bit hard for people to do if they are given patterns that aren't normal patterns. 

Being a programmer I typically pick an example that illustrates the extreme of a problem. So I ask what if the garment is  a jacket for a dog. Apparently this offends people but I don't know why, as there is quite a healthy industry in making jackets for dogs. The problem with the jacket for dogs is how do you know which is the arm hole and which is the leg hole? 

An example that offends people less is the project that we did for the Boston Symphony Orchestra. This was a set of fine-looking evening wear - long dresses and Tails. That's dresses for the women and Tails for the men, mostly.

Except that the patterns designed by gaBi Asfour (a man who would appeal to programmers because his first name is camel cased) took into account the practical issues of sitting in an orchestra under bright lights for hours on end engaged in a relatively strenuous activity. 

The patterns called for high performance mesh material to be used anywhere that looking smart was less important than venting sweat. 

No seamstress was capable of picking out the pieces of the BSO uniform using "I just know".

The same happened with a Lab Coat. (A coat for wearing in a laboratory; I'm not back on coats for Labrador dogs). A design based on a conventional full length coat was enhanced by the designer to create a more elegant look, which involve replacing a single easily recognized "front" with a set of strips. Conceptually she cut the front into strips in order to create a more 3D shape. It would be a tough job for a sewer to figure how which pieces were to be sewn back together.

The goal of the On Demand business to widen, not narrow, the opportunity for designers to design new clothes[^2], and to do it in a way that is economic for the purchaser, even for quantity-of-one. That's what we did for gaBi and the BSO.
>sidebar[^2]:
>There is a pragmatic trick we call "20x20" to narrow the scope of a grand vision to be something that is practical.
>
>The goal of the OnPointManufacturing factory is to be able to make "anything" given the Digital Product Specification.
>That's fine for a goal but we need to get started; to narrow "anything" down to something practical, 
>without losing the essence of what we are doing.
>
>The first "20" refers to the number of "operations". The second "20" referred to material - fabric and other parts.
>
>So instead of seeking to make "anything" we define a set of 20 operations, that can be composed into the process for making a garment, out of a stock of 20 fabrics and parts. 
>Of course the key is select fabrics, parts, and especially operations that are useful for composing a large number of garments. 
>Not infinity, not just 400 (that's not how operations get combined), but some very large number.

But there is no way that it be economic for a unit of one, to train a seamstress in the particular pattern of which she will only ever make one.

Instead the On Demand Manufactory (did I just make a new word?) makes clothes by composing operations that seamstresses know how to do, have been trained how to do, and do remarkable well, into the construction of a garment that the seamstresses have never seen before, and likely will never see again.

She won't even make one, she will make some part of a pattern along with other sewers in the factory making other parts of the pattern until the sum of the parts is the Garment. 

Programmers will recognize this as "compiling". Programmers write programs in "High Level Languages" which express the intent of the programmer. A compiler is software that translates the intent of the programmer in to the specific "primitive" instructions that the computer hardware knows how to execute. 

Therefore it is essential to digitize the instructions for constructing the Garment out of the pieces.
For decades we've had the Colossus of the numerically controlled cutter and it has been fed with 2D patterns but the process beyond cutting is just something done with cheap labor. 

No matter whether the labor is cheap, and it has no need to be, the process of manufacturing On Demand products has to be as automatically as the process of cutting them.

Even if human hands are deemed to be better than robot hands at the construction of an individual seam those human hands need to be able to do it in order to sew together pieces for a garment on which that seamstress has never being a trained.

So our fundamental vision of the automated Factory is not the science fiction black box into which you put a pattern and out of which comes a ready-to-wear garment (although those such black boxes do exist for very specialized knitted tube sweater), it is manufactory (!): a set of distinct machines optimized to perform specific operations, and a compiler to compose a garment out of those operations, and a Server that controls the work-in-progress flow through those operations.
# FILE:[How-to-fix-the-Construction-Information-Problem](How-to-fix-the-Construction-Information-Problem) 
I am going to solve this problem in the way that mathematicians solve problems:

```
Assume the problem is solved
```

For programmers, this is actually how you write recursive solutions to problems.[^1]
>sidebar[^1]: 
>### Trivial example of solving a problem by assuming that you have solved it.
>How to write a function F(n) to calculate N factorial.
>1. _Assume that I have function F(n) to calculate N factorial_.
>2. How can I use that? I can calculate N factorial as N*F(N-1).
>3. Ergo: my function is  F(int N){return N*(N-1);}
>4. Now the edge cases: how do I get started and how do I stop. In the case starting is not a problem, but stopping is.
>5. F(int N){return if(N<=1) return 1; else return N*(N-1);}
>6. job done.


For those who think this a joke, it isn't. In math it is "proof by induction", but in real life it's a useful thinking technique for solving some problems. You imagine a world in which your problem is solved, and ask what it looks like. The things you see in that world are the things you have to make true to solve your problem.

So, suppose the problem is solved. Every garment specification contains not only the geometry of the pieces but also the construction information. So it can be drawn in 3D or made into a garment without any additional information - without any human intervention.

And when the design is changed, the construction information is maintained or may be changed too.
How to do that is work for you programmers but it looks pretty straightforward.

* Changing the size of a piece does not change the construction information. If I need to sew side A1 of piece A to side B1 of piece B, then I'm still going to need to do it if I make piece A smaller. But that side A1 and side B1 have to be the same length, so the programming can also know that size B1 needs to be smaller and so piece B needs to smaller.
    * Yes, Ms. Designer Reader, I understand that there are exceptions to these rules. For example, sometimes side A1 is not the same length as side B1. Perhaps several pieces are to be sewn to piece A along side A1, and B is just one of them. But that fact is already in the Construction Information, so the programming knows and can deal with it. 
You might ask how did it get there. The answer is: we assumed we solved that problem.

The harder cases are where the construction information has to changed. This would be when the designer decides to make non-sizing change to the design.

* Suppose she wants to make a slit, or a dart, or a gather. Probably by picking an icon and dragging to the place she wants it on the dress. So the program adds the construction information for the slit, dart or gather into the construction information for the dress, because the slit, dart or gather came with construction information.

* Suppose she wants to add a collar, or a belt, or a jacket. Not by adding individual pieces, but by picking them out of a library. They come with construction information too.

* Suppose she want to add a new feature to the design. Let's suppose she's the inventor of the Princess Seam, which is, basically, a wiggly line cut in the otherwise flat front of a dress. She uses the GUI to draw the wiggling line informing the software that the flat piece is now cut into two pieces, and from which the software knows (or at least assumes as the default case) should be sewn back together. (i.e. it knows the new construction information). The designer pulls and pushes the wiggly line to draw the cloth into the body with concave curves and rounded with convex curves until she likes the appearance of the result. The construction rule that the two pieces should be sewn back together along the new wiggly lines remains intact and correct.


My assertion here is that given the construction information for garment is in the garment specification (in the `Part`), smart editing software should not have any great difficulty maintaining that the "invariant" that construction information is in the in the `Part`.

So now the edge cases. Starting and Stopping.

Stopping isn't a problem. When the dress looks the way the designed wants it to look, and On Demand Factory will make the dress that looks like that. It has, by assumption, all the information it needs.

The problem is starting. [How do we get the egg into the chicken?](Getting-Started-with-Construction-Information)
















# FILE:[Getting-Started-with-Construction-Information](Getting-Started-with-Construction-Information) 
Having solved the Construction Information problem we are left with "how to get started".

Programmers will recognize this as the bootstrap problem.

Non-programmers may wonder why programmers are obsessed with boots. What do you "reboot" a computer. When did you boot it in the first place? 

The "boot" is a shortening of "bootstrap", and that comes from the expression "picking oneself up with your bootstraps". 
Raising yourself into the air by pulling on your feet. Is does not work. It can't be done.

That's the bootstrap problem. Computers read zero and ones to tell it what to do, such read some bytes from a disk.
Examples the bytes it might read and the ones and zeros that tell it what to do, such read some bytes from disk.

But how do we get the egg into the chicken?
The answer is you use a small, simple, egg and you stuff it in by hand.

Small and simple egg for a PC is 256 bytes called the "Boot Sector", 
that hardware is built to read, and then execute, without being told too. 
Actually that's not true any more, the Hardware contains a rather complicated egg, called BIOS, that goes through its own bootstrap process, and then reads whichever "boot sector" it wants, sometimes not the one you wanted.

## Bootstrapping the Construction Information

1. Imagine a simple dress, perhaps the mother of all dresses, meaning the one from which all varieties of dress can be derived, or perhaps there are a few types of dresses that are different enough so that one cannot not be derived from another.

2. A human, who "just knows" spends time telling  3D drawing software (such as Human Solution's Vidya, Gerber 3D, Browzwear, Morgana Technica's 3Dress, and others) the construction information for that mother of all dresses, or each of the few types of dress. 

3. All 3D software packages have a way to do this, because it is an essential part of getting the information necessary to draw the 2D patterns in 3D, and it is not in the 2D patterns.

4. Instead of loosing that information, or keeping it in an inaccessible datastore, that information is stored in the `Part` in a canonical form, in an agreed schema, so that it is now available to any software the needs it.

Now we have the egg in the chicken, at least for a few chicken.

We also have software (the extension to Human Solution's Vidya, Gerber 3D, Browzwear, Morgana Technica's 3Dress, and others) that creates this information.

A designer who uses one of those programs will, whether it is her goal or not, create more garments with Construction Information.

When a designer creates a brand new design from scratch (ie, in real life, never), she has the option of starting with a garment (may be the Mother Dress, or owns derived from it, or ones derived from those, etc) that already has a ton of the hard done for her.

> sidebar
>
>Kirby asked [Nicole](Nicole-Woodis) to create a design he had in is mind for Lab Coat "from scratch",
>She showed him a few pictures because mind reading is difficult, and he picked out the front he liked, and the >waistline he liked and a belt.
>So she pulled together the patterns, and the sections for patterns, of the garments in the pictures,
>and created Kirby's Lab Coat, "from Scratch". 
>That's how real life works.


And so we can bootstrap "Construction Information" into all garments.

**Attention Programmers who wish to make a buck:**
There's one more trick.

The construction information isn't that complicated.
Much of it can be deduced by simple algorithms.
Most of the human work done in providing the construction information to the 3D software is mindnumbingly obvious.

Most - but not all. 

But given that we have 3D software package that accepts Parts with construction information and that draws the garment using that information, you could write an algorithm that calculates the construction information, feeds it to the 3D program, allows the human to see it, see that the algorithm got it 95% right, and she can fix the other 5%. 
YOu dont have to write a GUI - just the algorithms and you would have have dozen programs you would work with, and hundreds of thousands of 2D patterns to feed on.

And when you have done that, you have leg up on writing the [billion dollar app](The-Billion-Dollar-App).






















# FILE:[Benefits-to-The-Supply-Chain](Benefits-to-The-Supply-Chain) 
This book talks a lot about the benefit to the Brands, and the benefits and threats to establish tool vendors, and benefits to software nerds.

There is a class of participants in the garment industry who are not any of those. They don't make garments, they make supplies for making garments: fabric, threads, and the bit-and-bobs that the garment industry has a special name for but I have forgotten.

They, are __not in information technology__. So here are some different I's on the problem.

I am not in the Information processing business:

I'm in the thread business, specifically carbon fiber thread. 
Depending on how much carbon we put in your thread we can control the physical properties and do wonderful new things.

No I'm in the ribbon business I buy thread from people like that carbon fiber guy and I make ribbons.

No I'm in the zipper business. I buy ribbon from that guy to hang the hardware to make a zipper.

No I'm in the Garment business. Specifically I design wetsuits. I buy zippers from that guy because we got to let the diver get in and keep the water out (does that make it a drysuit.?)

Yes I'm in the information business, but I'm not in the garment business. I make photo-realistic physically accurate movies of people. But most of the people are wearing clothes. (It is not **that** kind of movie).

But given the right information I can make a photo-realistic physically accurate movies of a diver sitting on the edge of a boat and dropping backwards into the water. 
I can show a zipper that would kink and leak vs one that would bend and look cute. 
Depending of course how much carbon there was in the thread that made the ribbon that was used by the zipper. 

Soon nobody is going to buy a wetsuit if they can't see themselves in action in the suit, all courtesy of my software. 

You said the amount of carbon you put in the fiber in the ribbon in the zipper in the wetsuit makes a difference.
I want my software to show off that difference. 
I am not going to fight you for the data  - I have my own business to run. 
If you're not in the information business then I don't know how your carbon affects my movie and so I'm going to show somebody else's  wetsuit or zipper or Ribbon or thread. 
Someone who is in the information business.

Yes I'm in the information business. I do On Demand retail. 
I'm going to let the prospective purchaser choose how much carbon to put in the thread in the ribbon in the zip in the wetsuit. 
She won't know that that's what she's doing.  
It's just a slider which has watertight on one end and really cute on the other end and she gets to choose the tradeoff she likes based on my movies.  
Or may it says $10 off/no carbon at one one end and $25 extra/full carbon at the other.

Of course I only work with thread from people who are in the information processing business because I'm going to feed her answer to an On-Demand manufacturing system, then it's going to make the thread to make the ribbon to make the zipper to make the wet suit just the way she wants it when she wants it.

Science fiction?? Want to bet your business on that never happening?
Want to talk to the people who already doing it?

I actually have no idea whether the carbon in the thread in the ribbon in the zipper in the wetsuit makes any difference to the customer. That's not my problem. It is your problem if you make carbon-fiber thread. Your job it to find the benefits so that there is  chain from the benefit you brig to the person who benefits from it.

My goal to make it possible for the benefits your product has to get seen all the way through the person who gets the benefit. 
Because if they can't see the benefit it might as well not be there.
So that that person can decide if the benefit is worth the extra you want to charge, and pay it if she does, and not if she doesn't.

Like markets are supposed to work.

May be we are all in the Information processing business.





























# FILE:[Chapter-3-The-Project](Chapter-3-The-Project) 
The solution wont make itself. Its needs  this project to get it done. It is a challenging project [but we might succeed](Why-we-Might-Succeed).

At its core it depends on the [network effect](Network-Effect), and in particular the benefits that algorithm providers can bring to the product Brands who are the data providers and data consumers. Having [Early Adopters](Early-Adopters) make data available for algorithm writers to experiment with to develop successful algorithms and to prove them, is the best way for data providers and consumers to have better products, which creates a [Feedback Loop](The-Feedback-Loop).


>sidebar![the project](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSLHGBVr0gv_-ZJLUvbhFITMI6NMZ4rIHddVIEgISTfIeCCZ7lyPw)
































































# FILE:[Network-Effect](Network-Effect) 
The be all and end all of this project is the Network Effect.

A reminder: you are Alexander Graham Bell and you have just invented the telephone. What do you do next?
Do your phone your Mom and tell her about your wonderful invention? No, because she doesn't have a phone.

A phone is useless if you are the only person who has one. 

So Bell made a phone for his assistant and then could say  "Mr. Watson—Come here—I want to see you". Now there was one conversation that could be had.

Add other person with a phone, and now there are 3 conversions to be had.  Add another and there are 6. Add another and there are 24. Add another and there are 120 possible conversations (without inventing confernce calls).

The value of a phone increase exponentially with the number of people who have phones. 
The value to a new person investing in phone is proportional to number of people who already have phones.

That's the network effect.
Its power is huge, and the difficulty of getting it started is equally huge.
The keys to getting it started are [Early-Adopters](Early-Adopters).

Another key is publicity. This book is part of that effort. The name "Apps For Work" was [chosen](Tech-Packs,-STPs-and-Apps-For-Work) expressly for its ability to convey the key idea in a sound bite - for the largest possible audience, which means the least accessible audience.

People get "Apps". "I have  an Apps for that".

People get "work". It is that tedious thing you have to do to pay put food on the table. Or something you pay others to do for you.

While I doubt that many people have asked why they can't "have an App for it" to solve problems at work, not because they don't want it but because they have no idea that it is possible.

And I doubt real people care that almost exactly the same software technology that is used for Apps on a phone can be used to solve problems as Apps for your Work computer.

Or that essentially no invention is required. It has all been done. It is [established, well-supported, battle-tested, technology](Programming-System). It is siting there waiting for us to take advantage of it.

**You can have "Apps For Work for your work computers as easily as you can have Apps for your phone."**







# FILE:[Early-Adopters](Early-Adopters) 
Early Adopters that help to get [Apps For Work](Apps-For-Work) going are in several classes:

1. If primary beneficiary of any enhancement to the product development process is the consumer of the product, then the  first beneficiary in the supply chain are those who design, develop and manufacture those products. In the garment industry, these are the "Brands". The incumbents in the industry have the most to benefit from the application of better algorithms to make better products or make product better, and they have a wealth of data, which is fodder of algorithms. [The Feedback Loop](The-Feedback-Loop) is aimed at those Early Adopters.

2. The software and tools suppliers to the Brands. The incumbents have an incentive to facilitate their customers access to new algorithms and to improve the [integration of their toolsets which each other and with new algorithms](Breaking-the-Chain).

3. Algorithm providers. Programmer community. Nerds who want something to program that might make them fame and fortune, investors who want a new business to pursue. Those existing "garment/software" companies who are trying to be in the Software-for-garment-product companies but aren't the two established players who dominate that industry nor the one or two that think that can displace those two, but those that think they have good ideas, can't afford to be all-things and favor an open product development environment where they excel at their things and others complete the picture. We the [Schema processing algorithms](Priming-The-Pump) as something to cut your teeth on, and [Construction Information](Construction-Information) as a first industry specific app, and then there's (The Billion Dollar App)[The-Billion-Dollar-App] to go for! We enumerated other opportunities in [Potential Industry Apps](Potential Industry Apps) and [Potential-Factory-Apps](Potential-Factory-Apps)

> sidebar
>
>The early 1980's a young kid named Bill Gates fantasized of "a computer in every home". Conventional wisdom at the time questioned this prophecy:
>1. How would you fit a computer inside an ordinary house?
>2. How fit the support team in an ordinary house?
>3. What would an ordinary family use a computer for?
>
>Technology and hot lines to India fixed the first two. But the go-to answer, at that time, for third question was >"Organizing Your Recipes". You spend a lot of time Organizing Your Recipes, right?
>
>Nobody had clue what ordinary people would do with a computer in their home, any more than than would have had a clue >at the inconceivable idea with a computer, vastly more powerful than the mainframes of the day, that fitted in your >pocket, or even the idea that making phone calls would become a minor function of a phone.
>
>And Bill Gates was wrong. There are very few homes in the US that have only *one* computer.
>
>I have no doubt that we have yet to conceive of the App For Work that will have the most beneficial effect on human life.










































# FILE:[The-Feedback-Loop](The-Feedback-Loop) 
![programs make data](images/programs_make_data.png)

There is an obvious relationship between data and programs. Programs take in data, do something useful, and produce data. That includes "Garbage in - Garbage out", put it also includes "nothing in - nothing out"; it is hard for a program to produce something useful if it cannot get the data to work on, and it is also pointless to produce output data if that data can't be used in the real world. It is also pointless to produce data if there are no programs that can do anything with it.

This project is based on an *act of faith*: that, in the open source programming world, the _existence and availability of data_ will bring into existence _programs that add value_ to that data, which will cause more data to be made available which will cause more programs to come into existence that add value to that data. - a feedback loop:

![data make programs](images/data_makes_programs.png)

In order that this feedback loop works as a Network effect, as much data as possible must be available for "your" program to use, and as many programs as possible use be able to use "your" data.

We are specifically aiming at *[Physical Product Design and Specification](The-Digital-Product)* data, and therefore at programs that add-value to the creation of physical products, anywhere from their conception, through design and manufacturing to their use as a products. Our initial focus is for the On Demand Business is the *[Garment Industry](http://paatintl.com/partners.html)* which has lots of opportunity for Smart Software to add value as the industry moves towards product digitization and 
[automation of manufacturing](https://www.youtube.com/watch?v=JNwzj2o-yS4)

This make this happen, we need 
1. the data as [canonical as possible](Canonicalization-of-Data)
2. a defined [programming system](Programming-System) so that [programs can acquire and produce such data](The-Part-Interface)
3. and a [way to get paid](How-To-Get-Paid).

And we have to get some [data and programs to prime the pump](Priming-The-Pump).



















































































# FILE:[Priming-The-Pump](Priming-The-Pump) 
This is how we start [The Feedback Loop](The-Feedback-Loop) going.

Get data owners to provide data as their chosen NVH format such as JSON, XML or the Part Interface, in their natural schema.

Get Programs (by writing them, paying for them to be written, or encouraging the programming community to write them)
that will: 

1. Turn NVH into Parts (which already exists for JSON and XML)
2. Propose Schemas by analyzing statistically significant instances Parts in the same Schema. 
3. Propose data transforms based on [Schemas](Types-and-Schemas) by analyzing Schemas from different data sources,
4. Convert data into canonical NVTH Parts
5. Add value to the Parts

Our solution to get it started is to get some [early adopters](Early-Adopters) to take a bet with some data, to use as bait for programmers to add some value too.

Our solution involves multiple steps: 
1. A Data owner [eg Target] gets their software provider [eg Optitex] to write a program that reads proprietary data [eg. Target's patterns in Optitex format] and creates a NHV [eg JSON].  Alternative, if the early adopter is a software provider (eg Gerber , Browswear, Human Solutions) they should write the program and encourage a favorite customer to be an early adopter.

2. The Data owner executes that program on a statistically significant number of instances of products, but not commercially sensitive current data. 
3. We provide NVH to Part [eg JSON to Part], and publicize the data as available as Parts. 
4. We encourage programmers of schema analyzers to analyser that data so the it is now NVHT 
5. we encourage programmers to write value added programs that do useful things to Target's data, so Target gets some programs that they can run on _current_ data and do something useful, re-paying them in their bet.

![Prime The Pump](images/prime-the-pump.png)

















































































# FILE:[Breaking-the-Chain](Breaking-the-Chain) 
Established software companies, including those in the Garment industry, often have a plethora of software products. Often they are the result of acquisitions. 

Frequently there is little integration between different software products. They are owned by the same parent company. They're in the same sales book. Therefore they work together ☺️

This is not necessarily a problem because each tends to be a stand-alone product use to aid a human in some part of the computer aided design/ computer aided manufacturing system.

If data needs to be transferred between software components it is typically the job of a human to request the export of a file from one component and the import of that file into the next component. This is often the hand-off between one human and the next in the workflow. "Automation" is when they use a shared file system rather than sneaker-net.

This is not good enough for real automation. At best it is using a human for something that a human does not need to do. At worst data is lost in the process. See [Construction Information](Construction-Information).

The `Part Interface` and the [Apps for Work](Apps-For-Work) system is designed to solve to this problem. It enables existing software to be adapted two automated processing, as well as new software to add value to the process, and, in particular, for new and old software to work together in the development process of a single product.

The result of doing this is always a program written in a [language that compiles to the JVM](https://en.wikipedia.org/wiki/List_of_JVM_languages), that implements a `Class` that `implements co.a4w.api.Part`. see [The Part Interface](The-Part-Interface).

There are several ways to adapt existing programs and data to `Apps For Work` depending on the circumstances.

1. It may be sufficient to interface to the existing data, rather than the existing program that manipulates it. This is most likely to be true if the existing program is purely a GUI program a human to create and edit data. 
(It is not likely to sufficient for an existing program that can usefully run without human intervention.)
The automation would place data into the existing program's datastore and retrieve data from it, but the existing program would be invoked and used by the human as it always has been.  In this case, the adapter program can be written in Java provided the existing program's datastore is accessible and understandable to a Java program. (An example where this would *not* be true is where the datastore is a 1980's binary export block structure defined only by C header files - in case a C program interfacing to JNI like would be easier to write).

1. It is easiest to do an existing program if the existing software is written in Java, but that is not a requirement. The adapter would be a `Class` that `implements co.a4w.api.Part`. see [The Part Interface](The-Part-Interface).

2. Next easiest is  [any language that compiles to the JVM](https://en.wikipedia.org/wiki/List_of_JVM_languages). Recompiling an existing product written in a language that is compilable to the JVM is one solution but may not be practical it all cases.

3. The solution for other languages is to write an adapter in Java that represents the information from a data source that may only be accessible from for example C or Visual Basic.  For the case of functionality of existing programs that are written in other languages Java has the facility called the JNI the Java native interface that enables Java programs to connect two for example C programs. 

> Fixme draw this in pictures.

In all cases your objective is to present information at the [Part Interface](The-Part-Interface) and to consume information from the [Part Interface](The-Part-Interface).

This means that programs, including the existing programs, can exchange information and control flow with data that is a [canonical nvh](Canonicalization-of-Data#everything-is-an-nvh).

We use Java (JVM languages) because they are [portable](A4W-is-a-Portable-Object). Often porgrams written in other languages are not, and that reason, and other reasons, you may prefer a program structure in which the existing program is executed in a server, and referenced by a A4W that is local, portable facade. The function of the existing (non-GUI) program then appears to be 'local' and 'portable'.  Additional reasons for you to chose this structure, other than non-portable language implementations, are security of data and/or programs, and performance. YOu can construct this structure using [Remote Parts](Remote-Parts-and-Remote-Functions) where you write a Part that runs in your server and generate a stub that appears as the client portable object, or you can write your own client Part (in a JVM language) that communicates to your server back-end in using any protocol you wish. This might be appropriate if your programs have an existing interface such a RESTful interface.

This does not solve all problems. It leaves the schema problem. The adapters provide the red boxes in the diagram: see [Priming The Pump](Priming-The-Pump)

![Prime The Pump](images/prime-the-pump.png)

The problem can be solved beautifully if the whole world agrees to a single schema for everything. That's not going to happen. We propose a more pragmatic approach in which schema uniformity is partial and gradual. The easiest schema for existing to to created in is the natural schema of the existing data. It has one, even if it only known to the programmers who write code using it. Such programmer given the job of producing the data as an NVH would most likely, and definitely most easily, would produce the NVH is the existing data's natural schema. That schema would not, except for the odd coincidence, match any other existing schema.

Consider for example the schema of things that are close to Primitives. For example a 2D Point. A point can be represented as a pair of coordinates or it can be represented as an object with a x value and a y value. Those are two different schemas for a point. but it's a relatively simple thing to make software that doesn't care which one it gets or to make software that transforms from one to the other once we have everything labeled as a type. So the possibilities are the whole world agrees on a singles game of four point, or agrees on several of them and software takes care of the differences.

It's also possible that we will have a great event at the high level. For example that a sewn product contains a part called polygons which contains the geometry of the product. Again transforming between knowing the difference is such as the name of the entity there's a straightforward problem we can give to software Humans can't make up their own mind. Or more likely if accidents create differences.

A vendor with existing software and data mites be able to transform there internal schema into a schema that is agreed by other people. But more likely he will use fragments of agreed schema, and in the worst case create the data in his own unique schema. 

This makes the problem easier to solve even though it doesn't solve the complete problem. Data analysis in order to discern a schema is an algorithm worth writing or rather improving upon the algorithms that already do it is a worthy goal for programmers.

Similarly once data is described in schemas the problem of determining the differences and similarities between schemas is a good programming task, and then the transformation between schemas becomes relatively straightforward.

You'll note that there is a continuing strategy here of making problems into computable problems, making it easier and more valuable to solve those problems and then looking to the programming Community to solve them. August 8th that programming Community includes the existing software product vendors as well as the open source community, and hopefully a new community that is built upon the open source Community but provides a income source to them.







































# FILE:[Why-we-Might-Succeed](Why-we-Might-Succeed) 

"All we need is everyone to follow our new standards API/file format/etc" is hardly a new clarion call. Many have tried; most have failed. Why should we think we have a chance?

A few have succeeded. Why is this one more like those that succeeded than those that failed?

Is what we propose technologically daunting or boringly old-hat? Is it a magic pipe-dream or trivial and worthless?

The [technological solution](Programming-System) we are proposing is very demanding. Or it would be, if it did not already exist.

We want a programming environment that exists, or can be deployed, on essentially every computer. One that runs many programming languages. One that is battle-tested, documented as a standard, has multiple compatibility implementations, actively supported by major software companies. 

And free.

And we have such a programming environment.  

We wish to presume the existence of network connections among any computers that need it, and available whenever they need it. A requirement that 10 years ago, would have been iffy, but today isn't worth talking about.

25 years ago Java's claim of "write-once; run anywhere" was a bold claim. Today that claim has gone the way of "horseless". When your friend boasts of his 600 horse-power Ferrari, you don't picture 300 pairs of horses pulling it just because forgot to say "Horseless Ferrari". We dont talk about "portable" files; because of course they are. We do mention ["portable objects"](A4W-is-a-Portable-Object) but the reaction should be "Well Duh of course they are." The use of Objects was a hot, debatable, topic - in 1985.

Technical Revolutions have happened -- the explosion of the PC market, Apps and Smart Phones, or even back to IBM's coup in the 1960's. In each case, good planning or dumb luck substantially and suddenly eased the creation of new software, and other innovations, and the ability appropriate value for them. If it is technically practical for them to do it and they can make money doing it, they will do it. Big time.


Almost all the players have vested interest
* customers want better products (unique, fitting, their way)
* product retailers want to be the ones selling the better products - high value products
* product developers want their products to be the better products, and produced better, and faster
* the software and hardware providers to the industry want the tools they provide to the best algorithms, or if not to enable their customer to use the best algorithms
* Programmers and software engineers want to create algorithms that create value and to get compensated for it.

There are a few conflicts ...
* Much of the industry's data is locked up in proprietary data stores, and [companies exercise power based on lock in](Getting-Paid-for-Software).
* Everyone would prefer that the extra margin comes to them. If their programmers deliver the smart new algorithms, so their company appropriates the value, why give any aid to other providing algorithms?

Undoubtedly some companies in established advantageous positions will drag their feet. It is mathematically arguable that this is the best strategy for short term gain, but it is a "going out of business" strategy. It is possible that this is the only industry that will resist the wave of software algorithms - will not find uses for Machine Learning, AI, Big Data, may be even Blockchain and IoT.  That the task for turning a Medium Size dress into a Large dress is truly insoluble for software - while beating Chess Grand Masters, winning Jeopardy and landing on Mars is quite doable. But I doubt it.

## In the late 1980's a relatively small innovation happened. 

The driving force was to make it easier for Universities to share information about research. It was not the invention 'Universities', or 'Research', or of a means to communicate with universities - mail, phones, and the Internet already existed. Universities already communicated. The innovation was to make it easier. It had three parts

1. It named a thing.
2. It created a way of asking for the thing with that name.
3. It created a format in which the answer could be understood.

Specifically
1. It defined the URL - the Universal Resource Locator - that you recognize as things like http://my.domain.com/mypage.html , and also names like file:///c:/my documents/accounts.txt
2. It define the HTTP protocol which how one computer says "get /mypage.html" to the computer at the internet address my.domain.com, and also names like file:///c:/my documents/accounts.txt
3. It defined HTML which is the format of the file it would receive back.

And the Web was born.

But observe that the audience for Web information was and is humans. Information is presented on screens for humans to understand, or just look, at least. Early web pages were simple, but current web pages are typically immensely complicated structures, enhanced to look attractive and to cram in as much content as the web designer can. The program that can 'understand' it is the browser, but it does some just to determine what pixels to  light up on the screen. It is a terrible format for a program to consume the information (stripped of the human sought decoration).

The A4W purpose to make it easier for algorithms to share data, in a way that algorithms can understand the data, add value to the data, and share it with other algorithms. This means data that is precise in format, and described so the algorithms can be as general as possible. So A4W defines

1. The name of a thing.
2. A way, for a program, to ask another program for it
3. A format, for a program, to understand it.

Specifically 
1. The name is a URL, and subordinate names in a NVH,
2. The Part interface which is a way for a program to ask another program for it.
3. The name, values, and types in the NVH so the program can understand it.

May be it can succeed like the web?

***

>sidebar
>My Skid steer lost a lug nut, and it's auxiliary hydraulics failed. 
>While the dealer's service department fixing the hydraulics, I purchase a new lug nut from the parts department.
>The dealer charge $100/hour for its employees time. 
>
>I looked over the shoulder of the Parts Specialist for a full 15 minutes while he peered through PDF after PDF of the manufacturer's parts explosions to find the part number of the lug nut for my skid steer. After 15 minutes of tedious effort he found it, and the Part warehouse brought me the part in under a minute. $25's worth of employee time to find a number to sell a part overpriced at $5. 
>
>Why couldn't I just Google it? Because the manufacturers data isn't available to Google, and it has been degraded into pictures for human consumption. If only there were a way for algorithms -- Googles or The Next Google -- to get precise product data, and come up with answer instantly!
>
>Fixing the hydraulics cost $825. $800 for the time the mechanics spent fiddling with his laptop trying to figure out the diagnostics form the on-board computer. 15 minutes to fix the loose connection he found. Oh Algorithms, Please!


***

Your company has a website. Has anyone, since the early nineties *not* had one? Do you recall a strategic or tactical decision - as to whether you should implement your website with HTTP and HTML and have a URL?

























































# FILE:[Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface) 


The `Part interface` is a Java interface that enables programs to access a data structure analogous to the data in JSON in a canonical form. 

The part interface solves the problem that a programmer has in writing an algorithm to know how to get its input data. The data appears to the program as a series of named value pairs with types and including compound values that are objects or arrays.

The `Part interface` is not magic. It does not enable any application to talk to any application. It deals with abstracting the basic attributes of the data, which is where is it and what is the format. 

The implementer of the `Part interface` is responsible for where it is and for providing it in a standard format being those Primitives that exist within JSON.

A client using the `Part interface` does not have to worry about the number format or the name format or the location all of the data.

A `Part` is an `Object` (in the programming sense) that is normally known about by programmers and manipulated by programs, in contrast to an [A4W file](Chapter-x-Apps-For-Work) which is used by real people.

It is specifically a Java Object. See [Why Java](Why-Java), and also an [example for how non-java programs are used in this environment](OPM-Software-Structure).

The `Part interface` is how Java programs deal with the Object content that's in an A4W. Programs do not deal with an A4W directly, other than being the object of `SaveAsA4W` and `OpenA4W`.

* see [The Part Interface - Principles](The-Part-Interface---Principles)
* see [The Part Interface - Details](The-Part-Interface---Details)

That does not, of itself, make it able to be programmed to understand any data because all data has a deeper level of semantics. It's one thing to understand that the value of a name value pair is a number. It is another thing to understand that the number is the X part of a coordinate or the age of the designer or the size of the shirt. Deeper level of semantics is dealt with by [schema](Types-and-Schemas).






































































# FILE:[The-Part-Interface---Overview](The-Part-Interface---Overview) 
This is the necessary and sufficient interface to make an Object be a
Part.You should not write dependencies on any Part supporting any interface
except this interface.

Following this rule enables you to accept any Part.

If you want to access Parts using a different API (eg, a checked API) use a
PartAccessor from com.smarttechpack.accessors or write your own. For example
{code new com.smarttechpack.accessor.PartArrayAccessor(anyPart) } to provide
a java.util.List interface to any part.

If you want to construct a Part, and you want it made easier for you
particular needs, use a PartKit from com.smarttechpack.kit or write your own.


For example {code extends com.smarttechpack.kit.Upart } (a "universal part") as
"everything you need" to store your data as a part.

Use the Part interface directly for needs not satisfied by these helpers.

***********************************************************************

A Part is fundamentally a connection between a name and a typed value.

in pseudo BNF (because this isn't a syntax)
```
part := name valueType value

value := primitive | smartPrimitive | part | array | map

array := value ...

map := part ...
```
The 'valueType' is an Object that tells the client about the value and to
which many operations on the value can be delegated.
```
'primitive' := String | Number | boolean | null (The JSON primitives)
```
A Number can be represented as more specific Java primitives. (Integer Double
...)

'smartPrimitive' is any Object that someone has provided a valueType
implementation to support. The enables a complex object to be treated as the
java Object -- without decomposing into name/value pairs -- when the client
and the part recognize the same valueType. But also for it to be decomposed
into name/value pairs, without loss of information, when circumstances
require it, and possibly be re-instantiated as the smartPrimitive java object
later.

'part' as a value, makes the 'part' a potentially infinite hierarchy.

array permits multiple values for the same name (An array with 0 and 1 value
are also permitted)


















































































# FILE:[The-Part-Interface---Principles](The-Part-Interface---Principles) 
### The Part Interface - Principles
This page describes *why* the Part Interface is what it is.

The `Part interface` is how programs deal with the Object content that's in an STP. Programs do not deal with an STP directly, other than being the object of `SaveAsSTP` and `OpenSTP`.

### The first principle of the `Part Interface` is that:
> Everything that is knowable about the Part can be obtained by recursive iteration, recursing to a non-iterable "primitive" and dealing with the non-iterable. Parts are required to "deal with" the same set of non-iterable primitives as exist in JSON: String, Number, boolean, and null

This ensures that the information content of a part can be handled without advanced knowledge of the content. It can, in particular , be "wrapped".

> The forms of iteration are the same as in JSON - a sequence of name/value pairs (aka "Object"), and an ordered sequence of values (aka "Array")

> Unlike JSON, the top of the Part hierarchy is required to be an Object (not a primitive or an Array) and that it is created with a name.
> That has the consequence that an Array value in a object has a name. And we deem that name to be "inherited" by the elements of the array, including an element that is an Array. Therefore all Parts have names.

### The second principle is that:
> Program(mer)s may *choose* to "deal with" Objects that are present in the part hierarchy *as if* they were primitives, rather than accessing the Part's substructure than using the (required) iteration capability. A Part that is available this way is called a `SmartPrimitive`. This means that both a programmer chooses to make available a Part as an Java `Object`: (as well as a iterable Part), and that another programmer chooses to recognize and make use of it. It does not relieve the first programmer from providing a "iterable" way of accessing the Part, nor the second programmer from handling Parts that his code doesn't recognise using "iteration".

This is enable the Parts interface to be used a practical real, live, programming interface, benefiting from exist and new smart functionality, and not simply as a data transfer pipe. It is analogous to the design of the Java programming language having primitive that are not Objects (int, boolean, double, etc) and sort-of-primitives that are also sort-of-objects (java.lang.String, Java.lang.Double), and blurring the distinction with auto-boxing (automatically converting between double and Double). It was a pragmatic programming/performance decision, compared to SmallTalk's more idealistic "everything is a pure Object".

>Client programs (Objects that use the `Part interface`) have the means to find out what a `Part` is capable of doing so that they can treat it intelligently. This is defined by the ValueType.

There is a well defined way of dealing with all the content of a part. see [Traversing a Part](Traversing-a-Part)


### The Third design Principle is that
> The interface should not impose burdens on the Part Implementer that would be unnecessarily inefficient in complex situations.
For example, it may be expensive in elapsed time, computation resources or real money to perform certain operations. Such operations should only be performed when they are needed, and not as an accident to satisfy the interface requirements. To put it the other way around, it must possible for a Part Implementer that controls expensive operations to guard against unintended expense.

1. Part interface enables, and implementations are encouraged to use, "lazy" evaluation. A "Lazy Part" holds a value but the Part need not determine what the value is until it is actually requested. A Part can make know what type of value it holds even if it is not evaluated. A Part can make the absence of a value without computing its value.
```
 if(part.part("x").value()==null) // this evaluates the value of x and then discards it

 if(!part.has("x")) // this enables the part to implement 'has' without necessarily instantiating the value
 
```       

1. The Part interface returns iterables, not collections. Collections require the implementation of size() as a method on the Collection, which implies that all the members of the collection have been instantiated. 

* see [The Part Interface - Details](The-Part-Interface---Details)






















































































# FILE:[Traversing-a-Part](Traversing-a-Part) 
It is essential to the purpose of the `Part` interface that there is a well defined, singular, way for a program to process all of the content of as `Part` without any necessary dependence on knowledge of what the `Part` might contain.

#### Dealing with All the content of a Part
Here is code to "deal with" any and all Parts.

```
void dealWith(Part part) {
if(part.isIterable()) {
    if(part.isPrimitive() && is_smart_primitive_I_recognize(part.valueType()))
        dealWithSmartPrimitiveMyWay(part.valueType(),part.getValue());
    else
        for(Part p:part.parts()) {
            dealWith(p);  // recurse 
        }
} else
    dealWithPrimitive(part.valueType(), part.getValue());
}
```
where `is_smart_primitive_I_recognize(part.valueType())` is *your* method to decide if you want to handle a Part in its native form, and ` dealWithSmartPrimitiveMyWay(part.valueType(),part.getValue());` is *your* method to handle it. 

`dealWithPrimitive(part.valueType(), part.getValue());` is *your* method for handling primitives, and is the only method you *must* provide. If you do not wish to handle any _Smart_ primitives, the code can be:
```
    void dealWith(Part part) {
        if(part.isIterable()) {           
            for(Part p:part.parts()) {
                    dealWith(p); // recurse 
            }
        } else
            dealWithPrimitive(part.valueType(), part.getValue());
    }
```

[The signatures for your methods are your choices. These suggested arguments are the ones you most like need to pay attention to.]

















































































# FILE:[Mutability-of-Parts](Mutability-of-Parts) 
## Can a Part be changed?

The `Part interface` includes methods that change the information stored in a Part.

If you use a standard implementation of a Part then it typically starts empty and you fill it up with information, so, obviously you need `public` methods to fill a Part up.

If you write your own implementation of a Part, where and how it gets it's information from is entirely up to you.

When you have filled up a part with information, you may choose whether a client program is allowed to change the content of the Part. If you permit changes, you return `true` to `isMutable`. If you do not permit changes, you throw `ImmutablePartException` if and when the client program issues a call that would require changes to the `Part`.

### Immutable `Part` vs Immutable `value`
A `Part` is connection between a `name` and a `value` (of a particular `valueType`). Primitive valueTypes are intrinsically immutable. Consider parts "first_name->(String)Dave" and "weight->(Number)200". The String "Dave" and the number "200" are intrinsically immutable. You cannot change "Dave" into "John" or 200 into 100.  HOwever you may be able to point the name "first_name" to a different String and/or the name "weight" to a different number. **A `Part` is mutable if it allows you to point its name to a different value.**

A `value` may also be mutable. (non-smart)-Primitives are not. Smart-primitives, Arrays, and Objects are composed of primitives, and therefore are technically mutable, and choose to expose their mutability if they want to. Exposing mutable `values` and/or sharing mutable `values` has benefits, but also dangers.

The immutability of a `value` can be determined by asking the valueType(). `part.valueType().isMutable()` is *not* the same as `part.isMutable()`.

















































































# FILE:[The-Part-Interface---Changing-a-Part](The-Part-Interface---Changing-a-Part) 
The `MutablePart interface` should be supported by a Part creator if he wishes to allow a general purpose program to change the content of the Part. The `MutablePart interface` should be used by a general purpose program to change a Part. Such a program should be prepared to handle ImmutablePartException in case it is dealing with a Part that is not mutable, or not completely mutable. 

Changing a Part is different from deriving a Part form an existing Part. The former actually changes teh Part; the latter makes it appear like a changed part. See [Writing a Part Wrapper](Writing-a-Part-Wrapper).

Recall that a Part is a connection from a name to a ValueType and Value, and it is the Part's job to know where to get the value from. A Part is mutable if it allows the ValueType and Value to be set to a different ValueType and Value. This means that the new value is propagated back to the place where the value is kept.

Where a Part's value is a collection of zero or more Parts as in the case of a PartObject or PartList, a Mutable Part may permit Parts to be added or removed from that collection.

Our default implementations of PartObject and PartList permits a Part to be built using the MutablePart interface.

















































































# FILE:[The-Part-Interface---Details](The-Part-Interface---Details) 


A `Part` is an `Object` (in the programming sense) that is normally known about by programmers and manipulated by programs. The `Part interface` is how programs deal with theat `Part` Object content that's in an A4W. Programs do not deal with an A4W directly, other than being the object of `SaveAsA4W` and `OpenA4W`.

If you are a provider of data then your job is to present data at the `Part Interface`. If you are a consumer of data then your job is to read the data from the `Part Interface` (of a `Part` that you will be given as a parameter).

If you are a provider of data _that can be changed_ then you should support the `MutablePart interface` (fixme, it is not a separate interface, should it be?), see [The Part Interface - changing a Part](The-Part-Interface---Changing-a-Part). If you are a function that changes a Part then you should use the `MutablePart interface`.


* see [ValueTypes](ValueTypes)

![Part Interface](images/PartInterface.png)


















































































# FILE:[Writing-a-Mutable-Part](Writing-a-Mutable-Part) 
### Optional Data changing Methods
A `Part` can chose whether to allow clients of the `Part1 interface` to change the `Part`. If it does, then it should override the informational method `.isMutablePart()` to return `true`; and must override one or more of these methods to accept changes:

1. `.set(valueType,value)` change the value type and value that `Part` represents. 

The remainder of the method apply only if the `Part` permits subordinate parts, ie a PartObject and PartArray or a SmartPart. [fixme: would appendProperty(part), setProperty(part), etc be better naming?]

2. `.append(part)`  adds the argument part as a subordinate property of the `Part`.

2. `.set(part)`  replaces any existing property with the arguments parts name with the argument part as a subordinate property of the `Part`.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(part)` removes any existing property with the argument that `equals(part)`.

















































































# FILE:[Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch) 
> fixme: the examples, recheck them, see PartFromStructureTest, check and correct _name, _valuetype etc. in or not in the examples)

## PartFromStructure

This is designed to be useful when you know ("in your head") the content of a Part, you just need to write it done so that it appears as a `Part`

This example creates a Part with name "my_address" that whose value is an object with name values 
"street_address"="123 My St.", "city"="MyTown",   "state"="AL",  "priority"=1.
```
import PartFromStructure.object;
...

Part addressPart = new PartFromStructure("my_address").from(
        
                        object("street_address", "123 My St.",
                                "city", "MyTown",
                                "state", "AL",
                                "priority", 1
                        )
             
);
```
The values can be any Java expression.
```
Part birthday = new PartFromStructure("birthday").from(
        
                        object("day", 11,
                                "month", "September",
                                "year", "2001"
                        )
             
);
```
You can create arrays using `array()`. 
You can include a `Part` in a object by using a name of `null` (see 'birthday', below). 
You can include a `Part` n an array (see 'addressPart', below) 
```
import PartFromStructure.array;
...
Part personPart = new PartFromStructure("person").from(
        object(
                "full_name","John Smith",
                "male", true,
                "favorite_numbers", array(42,911),
                "favorite_things", array(42, "Hitchhiker's guide to the Galaxy"),
                null , birthday,
                "addresses", array(addressPart, object("street","321 Work Place","city","Workton"))

        )
);
```
Here's a complex example
```
Part part1 = new PartFromStructure("it").from(
        object("type", "object",
                "properties",
                object("first_name", "dave\npullin",
                        "numbers", array("1", 2, 42, 3.14159, object("this", "is that"))),
                "last_name", object("type", "string"),
                "birthday", object("type", "string", "format", "date-time","comment","he said \"great\""),
                "empty", object(),
                "zero", array(),
                "nullvalued",null,
                "trueValued",true,
                "falseValued",false,
                "bignumber",12345678876543210l,
                "bigfloat",12345678876543210.1234,
                
                "address",
                object("type", "object",
                        "properties",
                        object("street_address", object("type", "string"),
                                "city", object("type", "string"),
                                "state", object("type", "string"),
                                null, new ValuePart("country", "USA") // long winded way of saying "country", "USA"
                        )
                )
        )
);
```
...

You may notice that this structure is essentially JSON, with "{" replaced by "object(", "[" replaced by "array(", "}" and "]" replaced by ")", and ":" replaced by ",". if you write `System.out.println(JSON.stringify(personPart)); you get
```
{
  "_name": "person",
  "full_name": "John Smith",
  "male": true,
  "favorite_numbers": [
    42,
    911
  ],
  "favorite_things": [
    42,
    "Hitchhiker's guide to the Galaxy"
  ],
  "birthday": {
    "day": 11,
    "month": "September",
    "year": "2001"
  },
  "addresses": [
    {
      "street_address": "123 My St.",
      "city": "MyTown",
      "state": "AL",
      "priority": 1
    },
    {
      "street": "321 Work Place",
      "city": "Workton"
    }
  ]
}
```
And if you wrote `Part PersonPart = JSON.parse(json_string);` where `String json_string` equals the above String, then you will get the same `Part` as created above.
(`PartFromStructure` avoids the runtime overhead of parsing the string.)



































































***
[Prev: Writing-a-Mutable-Part](Writing-a-Mutable-Part) \| Writing-a-Part-From-Scratch \| [Next: Writing-a-Part](Writing-a-Part)  
Referenced by  [Contents](Contents) | [index](index) | [Writing-a-Mutable-Part](Writing-a-Mutable-Part) | [Writing-a-Part](Writing-a-Part)  


Edit message

Write a small message here explaining this change. (Optional)
© 2018 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
Press h to open a hovercard with more details.















# FILE:[Writing-a-Part](Writing-a-Part) 
## How to Write a Part
As long as your `Part` `implements co.a4w.api.Part` then you can write your part any way you want. We provide code that makes it easy for various different needs. You can use the ways we provide, subclass or wrap the ways we provide,  you can take our code and change it it something that works for you, or you can write it from scratch. The only hard requirement is that you have to use `implements co.a4w.api.Part`.

## Groups of methods
### Required Data source Methods
The purpose of the Part is to connect a name to a value of a particular type. Therefore the Part must implement 
1. `.name()` What is your name?
2. `.valueType()` What is the type of the value that the Part represents?
3. `.value()` what is the value that the `Part` represents?

There are no defaults for these methods. The `Part` must implement them. `.name()` is typically inherited from AbstractPart, in which case the requirement is a constructor that passes the name `super(name);`.

**All** of the remaining methods have defaults which delegate answering or performing to the `ValueType` object and typically do not need to be implemented (overridden) by a `Part`, unless the `Part` chooses to allow itself to be updated by a client program using the Part Interface. 
See [Writing a Mutable Part](Writing-a-Mutable-Part).

### Information Methods
These provide the client of the `Part` interface, with information to enable it to transverse the Part hierarchy.
1. `.isEmpty()` - true if the Part has no value 
2. `.isIterable()` - false if .parts() will yield zero parts. It is not an error for .parts() to return zero part even though isIterable() returned true; nor is it an error for the client program to issue .parts() even though isIterable() returns false;
3. `.isPrimitive()` - true if the value returned by .value() and by value(part.valueType()) is a Object that carries all the information that the `Part` has. Therefore if .isPrimitive() and .isIterable(), the part is a SmartPart (SmartPrimitive? :fixme) so the client part has the choice of understanding the Part's information by understanding the object returned by .value() and by value(part.valueType()), **or** by iterating of .parts().  if .isPrimitive() is true but .isIterable() is false, then then client must understand the object returned by .value() and by value(part.valueType()). See [Traversing a Part](Traversing-a-Part).
4. `.isMany()` - true if .parts() yields many parts with the same part name. This is the case for a PartArray.
5. `.isMutablePart()` - false if the Part does not allows itself to be changed. The `Part` might return `true` but still throw ImmutablePartException for any update operation that it chooses not to permit.

### Detailed data source methods
These can typically be handled by the `default` for the method in the `Part interface` which delegates the function to the `ValueType`:

1. `.parts()` - return and iterator over the properties of the `Part`

2. `.part(name)` - return a part that represents the named property, or an empty `Part` if it has no such property.

## Types of Part
1. [A Part that is created from scratch](Writing-a-Part-From-Scratch)

1. A Part constructed from existing file or other static data source

1. A Part constructed from dynamic data source

3. A Part that is created by a Human

2. A Part that adds value to an existing part

5. A part created from other parts.

These are not mutually exclusive. Many Parts might do many of these.

The most generic form is a Part that is created from zero or more existing parts, possibly adding value to them, possibly at the direction of a human.

see [Writing a Part Wrapper](Writing-a-Part-Wrapper)

















































































# FILE:[Writing-a-Part-Wrapper](Writing-a-Part-Wrapper) 

A `Part Wrapper` adds value to (ie. changes!) an existing `Part` and  presents the result as a `Part`. It does not actually change the Part - it just makes it appear to have changed. See [Changing a Part](The-Part-Interface---Changing-a-Part) to actually change a Part (if the Part permits it). Wrapping a Part is possible whether or not the Part permits change.

Part Wrappers have constructors like
```
Part MtPartWrapper implements Part {
    public MyPartWrapper(PartMap existing-part){ ... }
}
```
The essence of a Part Wrapper is that when its client takes an action at the warpper's Part interface, the wrapper takes related actions at the wrapped-part's part interface.

A degenerate case is where every action at the Wrappers part interface is mapped to the same action at the wrapped Parts interface. This is the "Transparent Wrapper". It has no effect.

The wrapper can add additional values. For example A wrapper might add "Area" to a Part that has "width" and "height". In this case, when asked for "Area" the wrapper asks the wrapped part for its' "width" and its height and multiples them together to return the "Area".

### Lazy Wrappers
PartWrappers SHOULD use a lazy approach, meaning they that do not force the underlying part to perform actions that may never be required, and they do not perform actions using values from the underlying that may have changed by the time the value is used. 

For purpose of the example suppose that computing the "Height" is an expensive operation. If the Area Warper's constructor asked the wrapped Part it's "Height" and "Width" during the execution of the constructor, and stores the result, or it computes Area and stores the answer, then it breaks both of the SHOULD be lazy rules:
1. It forces the wrapped Part to compute the height, even though it will only be needed if and when the Wrapper is asked for "Area".
2. The answer returned for Area will be wrong if the Wrapped part's Height or Width

Instead, the Wrapper should implement Area as a Lazy Part, which fetches the Height and Width, and computes the result only when it is actually called to provide the "Area".

```
[pseudo code, by why does it need to be much more complicated than this? ]

Part AreaWrapper() {
  Part get(String name) {
      if(name.equalsIgnoreCase("area")) 
          return new Part("area",wrapped_part.getAsDouble("height")*wrapped_part.get<Double>("width"));
      else
          return wrapped_part.get(name);
  }
  Iterable<Part> asIterable() {
       return Parts.wrappingIterable(wrapped_part, Part p -> new AreaWrapper(p));
 }
}
```
> I am supposing Parts.wrappingIterable(Part p,Function f) returns a iterable<Part> that wraps the part P and and subclasses hasNext() to return f(hasNext())

### Deep Wrappers
Wrappers often need to change Part's that are deeper than the direct descendants of the Part that it is wrapping.

For example, suppose the function of the Area wrapper it to add the Area value to any Part of a Part that has Height and Width properties.
> May be that's what `Parts.wrappingIterable(wrapped_part, Part p -> new AreaWrapper(p));` does anyway?



















































































# FILE:[JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface) 
The Parts Interface is intended to have a close relationship to [JSON](http://www.json.org/).

1. JSON is a character syntax for expressing a data structure as a string, that uses special characters to separate the entities, to imply typing of the entities, and to convey the nested structure, and, necessarily, to escape the 'String end' character when not meaning a 'String end'. The Part's interface is a programming interface that has no data syntax; no reserved characters; explicit typing, and explicit nested structure, and no escaping in data characters.

1. The non-iterable primitives in the Part interface are the same as exist in JSON: String, Number, boolean, and null

2. The forms of iteration are the same as in JSON - a sequence of name/value pairs (aka "Object"), and an ordered sequence of values (aka "Array")

3. Unlike JSON all Parts are Typed, and can be typed more explicitly than JSON types. 

3. Unlike JSON, the top of the Part hierarchy is required to be an Object (not a primitive or an Array) and that it is created with a name.
* That has the consequence that a value that is an Array in an object has a name. (The "outer name") And we deem that name to be "inherited" by the elements of the array, including an element in an Array that is an Array. Therefore all Parts have names.

## Implementation Support
1. We provide a Part constructor that will take a JSON string (as a String, or from a File) and present it at the Parts Interface, with essentially a one-to-one relationship between the names and values in the JSON and those at the Parts interface.

2. We provide a utility that will create the JSON equivalent of a Part. Again with essentially a one-to-one relationship between the names and values in the JSON and those at the Parts interface.
* We also provide utility that will fully JSONize the Part Object structure. This is mainly for documenting, understanding and debugging the Part implementation structure and should not be confused with creating JSON equivalent of a Part. 
* In creating the JSON equivalent of a Part, we intend that no "overhead" be inserted in the JSON. That means that creating the JSON from a Part, that was constructed from JSON, should yield essentially the same JSON that it started with.
* But in the general case of creating the JSON equivalent of a Part, there can be information in the Part that describes that data that is present, that is not inherent or expressable in the JSON syntax. Most particularly the valueType. The JSON syntax identifies Objects, Arrays, String, numbers, booleans and null. It cannot identify an object as representing a point or a line or any "special primitive". It is possible that a schema-recognizer (a de-JSONizer?) will recognize an object with an X and a Y value as a "point", or an array of points as a "line" but that a conclusion drawn by the recognizer; it is not an absolute rule. In the case of such a recognition having been made, we want to preserve the recognition in the generated JSON.
* We do this by adding named values, with specific "special" names, and defined semantics for their value.

### Escaped names
The names we insert are intended not to conflict with names used by the Part. Special names start with one or more underscores. (eg _valueType or ___valueType). The number of underscores has no meaning except to distinguish special names from names used by the Part. The name with the most underscores is special and all others belong to the Part. For example we use ___valueType (3 underscores) if the Part uses __valueType (2 underscores).

Note that the uses of such names preserves the JSON as being valid. Syntactic changes to convey the special information would make non-confirming JSON and be counter-productive.

"_name": the name of outer part, as distinct from from the inner part. For example
```
shirt{
collar:{"_name":"collar","name":"button-down collar"}
 }
```
However, in creating the JSON equivalent of a Part, `"_name":"collar",` **is not** generated, because it is redundant, because the inner name and the outer name are the same. The PartFromJson will recreate the inner name equal to the outer name, in the absence of of a "_name" inside the object.

"_valueType": information, such as a class name, that enables the object to be reconstructed.
```
sleeve{
points:[{"_valueType":"java.geom.Point2D","x":1234,"y":5678 }, ...]
 }
```
In the example above, the Part leaves sufficient information for the point to be reconstructed as a Point2D, but also the x/y value pairs so it could be processed as a natural(raw?ordinary?) Part. This implies the Point2DPart constructor uses the x,y values.

In the following case a more complex object is leaving information that will pass thru JSON/deJSON but can only be intelligently dealt with if the com.clever_collars.Collar `class` is available.
```
shirt{
collar:{"_valueType":"com.clever_collars.Collar","_value":{_some object_} }
 }
```
The following example _could_ be generated, but isn't because the information is conveyed by JSON's syntax. The condensed version is generated instead.
```
shirt{
display_name:{"_valueType":"java.lang.String","_value":"A button down shirt" } /* not necessary*/
 }
```
```
shirt{
display_name:{"A button down shirt" } /* "condensed" */
 }
```
Another example
```
shirt{
icon:{"_valueType":"java.awt.Img"
     ,"width":400
     ,"height":600
     ,"units":"px"
     ,"type":"png"
     ,binary:"123bcef23bdg4..."
   } 
}
                  
```
















































































# FILE:[Exception-Handling](Exception-Handling) 
The intended purpose of the `Part` interface, and in particular, Part Wrappers, is that programming will work on Parts whose origin and constitution is opaque. To put it another way, any method invocation on a Part could go wrong in any way that any thing can go wrong.  For example, there is always a possibility that a method invocation will cause I/O and therefore a possibility of an I/O Exception.

Rather than pepper every method with a long list of possible exceptions, or with a blanket "throws Exception", the `Part` exception handling rules are:

1. No method in the `Part Interface` shall have a Checked Exception

2. All Part implementations SHOULD catch any checked exception that might arise within their implementation, and wrap the execution in a `PartException` and throw that. `PartException extends RuntimeException` and therefore is not checked.

3. Any `Part` implementation that detects an exceptional condition SHOULD throw a `PartException` such as `throw new PartException("I cant do that")`, or `throw new PartException(new ArrayIndexOutOfBoundsException())`.

4. Any `Part` or `Part` client can catch `PartException` and extract the underlying cause, and do what it wants to handle the exception. A `Part` implementation might re-throw the Part exception. A `Part` Client might re-throw the underlying Exception.

###Examples
```
 class PartFromDatabase implements Part {
   ...
   public boolean has(String name) {
      try{
           ... // check my database for the requested part name
           return whatever;
      } catch (DatabaseConnectionException e) {
           throw new PartException(e);
      }
   }
  ...
```
A service routine might:
```
   Whatever service_routine(...) {
       try{
           ... // do various work with Parts 
           return whatever;
      } catch (PartException e) {
          throw e.getCause();     
      }
  }
```    
A client might:
```
  public static void main(String[] args) {
       try{
           Whatever w = service_routine(...)
      } catch (DatabaseConnectionException e) {
           System.out.println("cant connect to database");
      }
 }
```

 



















































































# FILE:[Extending-Parts](Extending-Parts) 
The objectives of the design of Part interface are, *in priority order*
1. to allow future extension of the *information* without limitation. ie. there should be no object that cannot represented at the Part interface.
2. to prevent parts or part clients being created that will be broken by new Parts or part clients.
3. to make Parts and Part clients easy to program

A `Part` is constructed out of triplets consisting of 
1. name
2. a `valueType`
3. a value
> [Why do we need 3 - not 4? an index?]

* The "value" is the payload
* The `Part` is the adminstrator/supervisor/chaperone of the payload. The `Part` carries information about the `value` and allows a part client to ask about the value. For example the Part knows the value's name and it's data type.
* The `valueType` is the data type of the payload.
> [should valueType just be a (String) name? such as "java.lang.Double" or an object java.lang.Double.class or an object that implements our own interface, or just conveyed by the T in Part<T> ]
The `valueType` is an Object that factors out the common properties and behaviour of many Part instances. For example, the `valueType` object that says the value is a String, is common to all `Part` objects whose value is a String. The `valueType` object that says the value is a "line representable as a java.geom.Path2D" is common to all such Parts. The `valueType` that that says the value is "a sleeve" can be common to lots of Parts that represent a sleeve. More likely a `valueType` will represent a _particular type_ of Sleeve and is common to all `Part` objects of that particular type of sleeve.

The `valueType` object is analogous to a class Object. `ValueType` is to `Part` as `class `is to `Object` instance.

ValueType holds methods that
1. Instantiate the Part from a name/value pair list
2. Serializes the Part into a name/value pair list
3. copies the Part.
4. Describe the part's schema. 



Therefore those three object/interfaces are potential subjects for extensions:
1. The `Part` object/interface - subclassing or extending the interface - to support additional Part functionality
2. The `ValueType` object/interface - subclassing or extending the interface - to support additional data types or support data types differently.
3. The value - extending the set of primitives, or supporting additional 'smart' primitives.

## Extensions by "us"
Future versions of our interfaces (The `Part` interface and the `ValueType` interface) MUST NOT add methods UNLESS they have appropriate defaults. "Appropriate" means that future Part client can rely on the default for old Parts.

## Extensions by `Part` implementors
Part implementers  (obviously!) MUST implement the abstract methods of the `Part` interface and MAY override the default methods, and MAY subclass `Part` classes.

Part Implementers SHOULD NOT (MUST NOT?) add `public` methods to their implementations or subclassses of the `Part` interface.
Part Implementers MUST NOT add non-transient properties in their implementations or subclasses.
(because added methods are lost by wrapping and added properties not observable aafter wrapping and are are lost by serialization/de-serialization).

That is to say extension to the Part interface/implementations is not the appropriate vehicle to add support for richer Part Information.

Extensions to the `Part` is SHOULD (MUST?) be for the purpose of ways of finding and changing the Part Information. The `Part` object is *not* the information, it is the chaperone (concierge?) for the information. Simple implementations put information in the HashMaps. Simple "PartFromXXXfile" constructors read files to source their data. Complex implementations might read databases, or RESTful interfaces, might cache values locally, etc..
The Part is responsible for knowing where information comes from and goes to, and when it is fetched and updated, and what kind of data the information is, in the abstract sense that the information is publisized at THe Part interface, and the kind of data in the concrete private way it keeps it.

Part implementers MAY add new "smart primitive" Value objects, together with the appropriate `valueType` object
> Why is the function added to the valueType and not the Part? (because factoring)
> Can a Part use a ValueType to factor access/fetching/updating logic? If so it blurs the roles of Part and valueType and so do they need to be distinct??

New "smart primitive" Value objects serve the purpose of supporting complex information objects more efficiently than name/value pairs. The efficiencies may be execution efficiency (eg. the information is stored more compactly than `HashMap<String,Object>`) or they may be coding efficiencies: the Object already knows how to perform some useful function, but does not perform them if the object is serialized to name/value pairs.  Supporting such objects is a trade-off. The efficiency benefits will be lost when part client does not recognize the smart primitive. And the Part implementer MUST provide the name/value pair "serialization" and "de-serialization". This means that the efficiencies may be lost, but the information is not lost.




























































































# FILE:[Function-Part-Piping](Function-Part-Piping) 
Linix nerds have at their disposal an incredibily power tool: 
[Linux Pipes](https://www.guru99.com/linux-pipe-grep.html)

This enables Linux command line users to compose, in one line,  complex  programs out of existing programs. Those existing program require much time skill and time to create, than composing them into the complex program. the composition happens at key stroking. A simple example
```
find -name '*.txt | wc
```
is a composition of 
* the `find` command which finds the names of files in a folder hierarchy matching a certain pattern, 
* the "word count' command `wc` which counts the number of words. 
The `|` composes the two commands by making the output of the first command be the input into the second. The output of the composed command is a number - the total number of words of all the files with names ending in ".txt" in the current folder.

Writing the commands `find` and `wc` is real programming. Composing them is not. But it does require a writing command lines, knowing what commands exist, their often obscure, short, name and their cryptic options.

But it is easy to envisage a GUI that would have the same functional effect, but providing a more human palatable interface to choose the command, the options and the composition.


















































































# FILE:[Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) 

### The paradigm for operating on Parts is
```
 // add or change zero or more 'parts' to return 
 // a part according what 'AFunctionPart' does
 Part newPart = AFunctionPart().apply(parts);
```


`AFunctionPart` is Factory class that returns an object that `implements PartFunction`, which is an interface requiring that the class has the method 
```
abstract public Part apply(Part... parts);
```
#### for example
```
    Part nestedPart = PartNestingFunction().apply(partToBeNested);
```

### Apps For Work
An App For Work is a specialized WAR containing a PartFunction as it's mainpart, so that the PartFunction can be handled by a human and "applied" macroscropically. [An A4W manager](A4W-Managers) permits human interaction that determines the PartFunction `fp` to be executed and the parameters part(s) `Part[] parts`, and invokes the apply method of `fp` with parameters `parts`. A PartFunction does not need to be aware that it  has been wrapped up in an A4W and applied by and A4W manager. 

The function would work equally well if its invocation is directly programmed, ` fp.apply(parts) ` by some other program, which would normally be the case when programming, rather than human request, is determining the execution flow. (Of course, that's what an A4W manager actually does.)

PartFunctions can be applied successively. eg. fp2.apply(fp1.apply(parts)) which is the typical programming paradigm for intra-program programming. This is called [Function Part Piping](Function-Part-Piping).


















































































# FILE:[Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory) 

A Part can be created from an existing data source. How that is done is the business of whoever owns or knows about the data source, and may be done any way he wants. By convention he creates a Class PartFromSomething with a constructor 
```
PartFromSomething(String name, InputStream is, String type)
```
where `name` is a hint for the name of the desired Part, `is` is the inputStream source of the content of the Part, and `type` is a hint about the content (which might be necessary if `PartFromSomething` has multiple ways of interpreting `is`.)

Accepting an inputstream as the source of the information about the Part is restrictive. In the general case the parameters required to construct the Part are unlimited, and the constructor for PartFromSomething are correspondingly unlimited. For example `PartFromYourDatabaseTable()` might require the information necessary to connect the database and where within the database to locate the information.

As that person, if you want third parties to be able to create a Part from an instance of that data-source you can use a protocol scheme similar to that used for a URL.

A third party can create the part using:
1. `Part part = (Part)new URL(arg).getContent();` provided that
*  "arg" starts with "part:"
* the A4W protocol handler declared to the JVM with the option "-Djava.protocol.handler.pkgs='co.a4w.protocolhandlers'
* the Part constructor participates in PartFactory structured described below.

2. 
```
            try (InputStream is = new URL(arg).openStream()) {
                Part part  = (Part) new ObjectInputStream(is).readObject();
            }
```
which is not only a more long-winded but also causes an unproductive serialization and de-serialization. It has no redeeming features and should be avoided.

2.  `MasterPartFactory.getPart(urlstring)`. 
This obviates the need for the urlstring to start with "part:" (it is assumed) and the need to register the A4W protocol handler with the JVM. The Part constructor's participation in PartFactory structured described below is still required.

The urlstring consists of a protocol name terminated by a colon. For example "x:somethingelse" The interpretation of the content of the string after the colon is up to the handler for the named protocol. The handler for protocol `x` must be a class  `us.a4w.partfactory.x.PartFactory implements co.a4w.api.PartFactory` with a zero argument constructor.

`us.a4w.partfactory.PartFactory` is an implementation of `Part getPart(PartURL url);` that strips of the first schema from the url(say "y" from "y:somethingelse")  and looks for a PartFactory in it's subordinate package. (ie. `us.a4w.partfactory.y.PartFactory` )

Therefore you make you PartFactory available as a part scheme "Y" by creating `us.a4w.partfactory.y.PartFactory`.

If you have subordinate part schemes (say "y:y1" and "y:y2"), you create PartFactory's in the subordinate packages `us.a4w.partfactory.y.y1.PartFactory`and `us.a4w.partfactory.y.y2.PartFactory`.

In this case the implementation of `us.a4w.partfactory.y.PartFactory` can be:
```
package us.a4w.partfactory.y;
public class PartFactory extends us.a4w.partfactory.PartFactory {}
```
(The superclass takes care of delegating  the subordinate schemes to the corresponding packages.)

The leaf PartFactory (the one that actually creates the Part) can be implemented as
```
package us.a4w.partfactory.y.y1.cut;
public class PartFactory extends us.a4w.partfactory.PartFactory {
    @Override
    public co.a4w.api.Part getPart(co.a4w.parts.PartURL partUrl) {
        return new PartFromY1(partUrl.getName(), partUrl.getInputStream(), partUrl.getType());
    }
}
```
This presumes that PartFromY1 has the 'typical' constructor and that the name, inputstream, and type is interpreted and discovered from the PartUrl in the typical way - which is `new java.net.URL(finalpart).openStream();`

If it does not - for example the final represents a database connection (eg "mysql:jdbc://domain.com/database") - then the PartFactory must interpret it itself, and provide the corresping parameters to its part Constructor. Fr example
```
package us.a4w.partfactory.mydb;
public class PartFactory extends us.a4w.partfactory.PartFactory {

    @Override
    public co.a4w.api.Part getPart(co.a4w.parts.PartURL partUrl) {
        // interpret data from partUrl
        Database db = ...
        String table = ...
        String rowkey = ....
        return new PartFromMyDb(db,table,row);
    }
}
```
## Non String defined construction parameters
The protocol scheme requires that the source of the Part be describable as a String. There are use cases where this is 
not true. For example PartFromZip reads and inputStream to locate, within the inputstream, zipped files, that it wishes to create as corresponding parts.It cannot describe the sub-inputstream that contains the file as a URL string yet it wishes to create the Part using whatever Part constructor for the content of the file. Ignoring for the moment the [unsolved] problem of way it figures out what the file type is, it needs to use the scheme protocol structure to construct to the appropriate parts. It does this by subclassing PartURL, overriding getInputStream() to return the sub-inputStream from the source zip file. It initiates the scheme resolution process by `MasterPartFactory.getPart(new PartUrlSubclass(...))`. 

















































































# FILE:[Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions) 
A `Part` can be remote from the program that uses it, and that includes a [`Function Part`](Function-Parts-and-Apps-For-Work). ie, The data contained in the part can contained in a Server, typically a different computer, rather the consuming Part. The operation operation of the function can be done in a Server, remote from the client.

The following mechanism (Using `com.smarttechpack.remote.` classes `RemotePartServer`, `RemotePart`, `RemoteFunctionServer`, and `RemoteFunction`) uses java's RMI mechanism, while hiding all the RMI details from the Part supplier and the Part client. _Other remoting mechanisms can be written_.

### Making a Part remote
1. Make the Part in a server (say "stp.mycompany.com"), and make it available over the network:
```
        Part part = ...// create the Part

       // fyi this is the name used to access the part remotely
       String name_of_part = part.name(); 

       RemotePartServer remotePartServer = new RemotePartServer(part);
       remotePartServer.start(); // make it available
       ...
       remotePartServer.stop(); // stop it being available
```

2. Use the Part
```
   Part part = new RemotePart("stp.mycompany.com", 0,"name_of_part");
```
The part can then be used as just like any other part.

### Making a Function Part remote
1. Write the Function
```
public class MyFunction implements FunctionPart {
   public static Part apply(Part... parts){ 
      // do something
      return result_part;
   };
}   
```

2. Make it available (say in "stp.mycompany.com") remotely
```
     RemoteFunctionServer  = new RemoteFunctionServer(MyFunction.class);
     remoteFunctionServer.start();// make it available
       ...
     remoteFunctionServer.stop(); // stop it being available
```
3. Make the remote function available in the Client by writing the class that the client uses:
```
public static class MyFunctionRemote implements FunctionPart {      
   public static Part apply(Part... parts) {
      return RemoteFunction.apply("stp.mycompany.com", 0, "MyFunction", parts);
   }
}
```


















































































# FILE:[Types-and-Schemas](Types-and-Schemas) 
### tl;dr; 
NVH's on their own aren't enough to modularize the semantics of the data. We need to describe semantics from the  "leaves" (tends to be tend to be called "types") , to  the whole tree (which tends to be called "Schemas") **and** all the way from leaves to the whole tree.

***

### JSON Types, Java Types and Classes, XML descriptors
In JSON a "type" refers to the set of permitted leaf values: `null`, boolean (ie `true` and `false`), number, string, and the two JSON non-leaf types Objects and Arrays.

Java could be said to have roughly the same thing, and uses the same term "Type" for it, but morphs (in ways that aren't technically described by "morph") into "Classes", including "generic Types", and Java blurs distinction between 'type' and 'class' and 'primitive', as well as the distinction between Intelligent Design and Evolution by trading off clean design with upward compatibility of language and/or JVM implementions.

In JSON and XML and many others, there is a concept of describing what a data item is or should be or must be, separate from what a data item actually is. The description is often called a "Schema".

And in all modern cases data descriptions are computer readable, and typically expressed in the language they describe (JSON Schemas are expressed in JSON), but not always (I'm looking at you "DTD").

The general notion underlying all of this is that somewhat general purpose, useful, programs can be written when facts about the data can be understood from descriptions and do not have to be built in the programs. So that a single program has much greater applicability.

But Schema's and Types tend to gravity to the extremes. "Type" tends to be "leaves", while "Schemas" tend to be a whole Tree.

### Modularity: Types at all levels
The interests of modularity, and therefore the economics and practicality of written useful general purpose programs, are better served if the concept of data descriptions is stretched all the way from leaves to the whole tree so that every branch from truck to twig potentially has a modular "schema" of that section of the tree. This makes possible for a program that knows how to do intelligent things to that particular type of branch, without needing global knowledge of the tree.

For example, suppose there exists a Schema for a "Sewn Product". An instance of a Part in that schema might be a Skirt. The schema includes pattern pieces (but, unlike a dxf file, not _just_ the pattern pieces) and the pattern pieces are expressed in 2D graphics elements. A program that does not understand a Sewn Product, can navigate the Sewn Product schema and locate parts designated as "graphics". There are obvious useful intelligent actions that the program can make, such as draw the graphics or allow a user to adjust the graphics by gestures that work on visual representation. This is much more useful than showing the numbers that make up the graphics, or allowing changes to the graphics by editing the numbers. That program can work on the graphics of a pattern piece inside a Skirt that this an instance of a sewn product, but it could equally well work on the graphics that represent the position of your desk and cadenza in you office.

But there's more to a Sewn Product than pattern pieces. Consider a closure - such as a zipper - for example. A schema for a closure might occur within a Sewn Product schema, and a schema for graphics might occur with the schema for a closure. The graphics might represent the open and closed states of the closure, or maybe an animated gif of the opening and closing action. A program may understand "closure" or "Zipper" without having to understand "Sewn Product", or may be understands "multi-state" part with different graphics for each state and a "current state".

This is a relatively simple example, but the same technological approach works for more complex problems. Imagine, for example, selling your new fancy zipper (aka Aqua Closure) installed in a wet suit to the US navy by showing a 3D photo-realistic movie of a performance of the aqua-closure when a driver drops in the sea from a life boat. Or imagine the day when your competitor can do it, but you can't.

The result of this that big problems get broken into smaller problems that are both easier to solve (cost less to make a solution), and have broader applicability (worth more, makes more money), and therefore are more likely to come into existence.

In the `Part Interface` types and schemas are manifested as [ValueTypes](ValueTypes).

















































































# FILE:[ValueTypes](ValueTypes) 
A `Part` is an object that connects a `name` to a typed `value`. *`ValueType`* describes that type of the value.

In the Part Interface, the 'type' isn't identified by just a name such as "number" or "string". It is identified by an object that `implements ValueType`.  A `ValueType` is a java `Object` that knows how to deal with a particular type of value. Typically a `Part` object delegates most of the work on a `value` to the `ValueType`.

A `valueType` is a concrete implementation in Java aligned to the concept of a [Type or Schema](Types-and-Schemas).
A `valuetype` object is typically more complicated than a `Part` object.

We supply all the normal `ValueType`s that you expect.
There is a `valueType` for each of the `JSON` primitives: null, boolean, number, String.
And for the equivalent of JSON Object (ValueTypes.PARTOBJECT) and Array (ValueTypes.PARTLIST)
and, of course, `ValueTypes.PART`.

There is also `ValueType`s for the Java Primitives. (int, short, long, etc.)

If you are using or constructing a `Part` as a JSON analog that's all you need (and you may not even care about the distinctions that Java makes about `numbers` - short,long,double, etc. are just JSON numbers.)

`Part` objects and `ValueType` objects have distinction roles. The `Part` connects a 'name' (the 'name' of the `Part`) to a value and a type. The Part's job is to know where the value is kept, to get it when it's needed and to put it back (if it is changed).  The `ValueType` object's job is to deal with the value once the Part has got it. The typcial implementation of a `Part` delegates all or most of the `Part` methods to the `ValueType` of the part. The exceptions that cannot be delegated are '.valueType()' (ie. what is the valueType object to which everything should be delegated), '.value()' (ie what is the value the `valueType` object should work with, a method that is typically only called by the `ValueType` object, 'set(valuetype,value)' (ie. the instruction, typically only used by the Valuetype, to change the value or valuetype referenced by the `Part`.), and, of course ".name()" which is only know by the `Part`.

However you can also "annotate" your Part by defining your own `valueType`s. For example, you may have a PartObject that represents a color, that consists of two Parts, a RBG value (a `Part` with name "rgb", valueType STRING, and value like "#24FF3A",  and a descriptive name (a `Part` with name "display_name", valueType STRING, and value like "dark pink"). Your Part, that consists of these two Parts, might give itself the `ValueType COLOR`.

You can create your ValueType COLOR by .... "FIXME".  [ vt = new PartObjectType(...)? ]

You may also wish to make your Part available to client programs as a java Object such as java.awt.Color. You do this , by making your Value a "smart primitive" by returning `true` to part.isPrimitive() and returning an object of type java.awt.Color to part.value() and to part.value(ValueTypes.COLOR). And your ValueType Object assumes the responsibility of maintaining consistency between the 'Object' and the subparts of your Color Part.

You can create your ValueType COLOR by .... "FIXME".  [ vt = new PropertyType(...java.awt.Color.class ...)? ]

You can also create ValueTypes that represent Collections of a ValueType by
``` 
ValueType<Collection<Color>> vt = ValueType.collection(ValueType.Color);
```

You can add your own `ValueType`s and you can get them from other people
ValueTypes can be added by you or can be added by third parties without limitation, except that it must `implements ValueType`.


To rehearse:

* Part should exist in trillions and are conceptually simple: they associate a name with a valueType and value.
The only job of a part is to maintain that association, which includes remembering where it keeps the value. (for example: as simple value, as an object, in a database, over the wire, under the stairs, whatever).

* ValueTypes should exist in thousands.  null, boolean, number, string, list, map get us started, but point, line, polyline, ...,  garment, machine, helicopter, ...


### Geometry related `ValueType`s

Valuetypes.


See [Technical Characteristics of `ValueType` objects](Technical-Characteristics-of-ValueType-objects)


















































































# FILE:[Technical-Characteristics-of-ValueType-objects](Technical-Characteristics-of-ValueType-objects) 
## A `ValueType` Object ...

1. It knows how to do things to the value on behalf of the Part.

2. It knows how to express the value as a n/vt/v/hierarchy (ie a "simple part hierarchy" ultimately to only real primitives)

3. It knows how to recognize a n/vt/v/hierarchy as being of the type it handles, and if it is, to turn the n/vt/v/hierarchy into an object of the type it handles (ie newInstance() ) (so it knows the Constructor(s) of teh object), if that's what it wants to do.
 4.It may know 0 or more other valueTypes that it can turn its value into, and how to. (probably because ValueTypes exist in a compatibility hierarchy or network)


1. It is a Part. It can be treated as a Part (with `ValueType`=`ValueTypeType` [in the same way that a Java `Class` is an `Object` whose Class is the Class `Class`])

8. In particular valueType.part("schema") yields parts that constitute a *schema definition* that is conformable with a 
[JSON Schema](http://json-schema.org/). JSON.stringify(valueType.part("schema")) yields a valid Json Schema for the Part that the ValueType handles, FIXME `makeValueType(JSON.parse(json_schema))` creates a `valueType` that deals with a `Part` described by the string `json-schema`.  A schema is the meta-data for a `Part`. It describes what the content could be or must be. For example, the Part may have a subpart named 'gender' whose value is 'male' (a String). The schema might say that the subpart must exist (or may be optional) and must have either the value 'male' or 'female' (as opposed to any other String value).  Or it might say that it must have a subpart named 'gender' and that its type must be ValueType.GENDER, an the ValueType.GENDER's schema may say that the value must be 'male' or 'female'.


6. Parts are serializable, to JSON and to Object Stream and to other syntaxes (eg XML is trivial), and de-serialized. (FIXME: at the moment I am doing JSON serializing by letting the valueType produce /n/vt/values and doing the JSON in the utility. May be we should allow a ValueType to serialize in different ways? Could I have a JSON that included a value that was Object-serialized?)

7. Therefore a valueType is serializable (that's one reason why it is a Part).  However "the system" (Or the ValueTypeType which is analogous to the Class.class) knows the constructor for a ValueType, therefore a ValueType might be instantiated with class.forname().


9. ValueTypes can participate in "Type recognition". That is that a n/vt/v/hierarchy (ie a Part) can be determined to be a particular ValueType, based on matching either it content or its schema.

10. ValueTypes can adopt a n/vt/v/hierarchy (ie a Part). ie. a Part that is recognizes to be of its type can be made its type, which might include instantiating the Java Object if the valueType can be a Smart-Primitive. For ValeeTypes adopt parts in the process of ingesting untyped JSON. The JSON is converted into an untyped Part hierarchy and then parts of it (literally `Part`s of it) recognized by ValueTypes and adopted.


FIXME:
 (Which implies that a "receiving system" for a Part(STP) should have a ValueType class available (in its classpath) for each valueType that it needs to deserialize [if not  you are stuck with the /n/v/pair/hierachy of the values of that valueType] [unless you object-serialized the valueType object from the source system, which might also object-serialise the value].




















































































# FILE:[Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work) 
The A4W file is an object (in the Human sense) that is observable and manipulatable by normal humans (as opposed to programs). That is a statement about granularity, not technology. It is not actually a limitation. For example, a human knows about "pants" and deals with "pants". They may also deal with "button" (typically a part of a a garment like "pants") and they may also deal with "suit" of which "pants" is the pants part. 

A `Part` is an `Object` (in the programming sense) that is normally known about by programmers and manipulated by programs using the [Part Interface](The-Part-Interface).

An A4W is simply an entity that is manifested as a thing humans deal with - like a file or a web resource - that holds a Part Object (and its supporting material) and sufficient bootstrap code and data to re-instantiate the Part in a programming execution environment. Conceptually, it's purpose is like that of a MicroSD card: that's a micro-chip stuck on a giant piece of plastic with giant copper wires ("Giant" relative to the size of the chip). The plastic and the copper is there so that the chip and its connections are big enough for a human to deal with - in particular to plug the chips into a phone or computer. An `A4W` is a `Part` plus "plastic and connections" that enables a human to deal with the `Part` and, in particular, plug it into a computer programming system.

The important things that humans do with an A4W are
1. Treat is as "just a file": copy, delete, rename, make a backup, share it, attach it to an email, upload to a sever or download it from one. Apart from these actions being inherently useful, the existence of them conceptually connect from the current world of "files" - such as dxf files - in the sense that normal humans see it as a "thing". _"See attached product specification for the Shirt I'd like you to manufacture"_.

2. "Open" it. Which means, just as it does for a Spreadsheet or Word document or a DXF file, put it into a programming environment where a program works on the "file" and, typically, presents a representation of it ("shows it") and perhaps let's you change it. The natural programming environment of an A4W is a server, and "putting an App For Work" into that environment is analogous to, as simple as, and almost identical to, putting a App on a phone: 

     1. You go to a place - [The Work Store](The-Work-Store) (analogous to Play Store).
     2. You review available Apps and choose one to "Install"
     3. You give it permissions and it runs.

3. You can reference them. A4W's placed on a server have a URL just like a web page or any internet resource. So you might refer to it as something like http://a4whub.com/davepullin/shirt42.  But just like web pages mostly the reference would be by clicking a link or an icon or a picture rather than typing a URL.

4. You combine them. Just a Part (the smarts inside an A4W) can be a [Part Function](Function-Parts-and-Apps-For-Work), an A4W can be used as a function. (See [Data vs Function](Data-vs-Function)). A A4W may be a Shirt, or it may be a collection of Shirts. A Collection of Shirts is made by giving a Collector (which is a function) a Shirt, and then another Shirt. A Pants-suit A4W might be a Collector that has been given a pants A4W and a jacket A4W. The act of a human "combining A4Ws" is performed with the help of agent software [an A4W Manager](A4W-Managers) which an User Interface, such as drop-an-drop or cut-and-paste, that "apply this A4W to that A4W". Such as "put this Shirt in my Shirt Collection".



































































# FILE:[Data-vs-Function](Data-vs-Function) 
For normal people the Computer Science concept of an `Object` is hard to conceptualize, and throws up questions like "Why is called a Object? Can't you be more specific?", and is it "Data" (like a "Shirt") or a Program (like "CutWorks").

The value of the term Object and the technology manifest Objects that it is *not* more specific. It means "anything". It is not just a "shirt", but one of them could be "Shirt", not any "shirt" but a specific Shirt - say Joe's shirt. 
Another  Object could be a program "CutWorks". The object that is "CutWorks" is not the Object that is a Shirt. And the Object that is Joe's Shirt. 
And the Object that is Joe's Shirt is a different object that is Bill's shirt, even if Joe and Bill Shirts wear what you would call the same Shirt. It is only one Object, One Shirt, if Bill and Joe are sharing the same shirt.

In A4W we do use a more specific term than Object. We use the term `Part`, which specifically and precisely means a Java object that `implements co.a4w.api.Part` - the `Part Interface`. This the very general interface that enables one `Part` to find out about another `Part`.  The English word "Part" may or not be a good choice, but we have call it something. It's definition is not the name, or a dictionary definition of the name, an English interpretation of the name, is a specifically and only that it `implements co.a4w.api.Part` - the `Part Interface`. 

An A4w Part for a "Shirt" implements the Part interface.
CutWorks does not. It is not a Part. One could write programming around "CutWorks" that would implement the `Part Interface`, which makes it a Part.

Implementing the `Part Interface` is the signal that the program is willing to play ball with other programs that implement the Part interface, to give or receive data. The data they can give is essentially unlimited but whether not the receiving programs understands the semantics of the data that the sending program understood, is about a deeper level of semantic definition, and is addressed [here](Types-and-Schemas).


Think of Google Drive or Waze. 
* Are these Apps? yes. They are Apps on your phone.
* Or are they a collection of Maps? Yes. 
* Are they the directions from your Office the to Airport? Yes. 
* Do they "contain" the directions from your office to the the airport? Well, sort of. They work it out from the maps they have; or may the get it from a server; or get more maps from the server; or they get help from a GPS satellite which they found from data they got from a server, which they found by asking another server. 

The important point is that _**you don't care**_. You ask it for directions; it gives you the answer. It's the app's problem to figure out the answer. The Shirt App for Work knows about a Shirt in the same way that Waze knows the directions from your office to the Airport. It invented it out of things that it was told and that it knows and things that it found out, with whatever help from whatever server that it needed. At this point, _**you don't care**_.




















# FILE:[A4W-is-a-Portable-Object](A4W-is-a-Portable-Object) 
# An Application For Work ("A4W") is a "Portable Object".

## It is an "Object" in the Computer Science meaning of the word.
Computers only deal with 1's and 0's, but Computer Scientists combine 1's and 0's to represent conceptually more complicated things, such as a number than can be bigger than 1, or a negative number, a rectangle, or the state of the universe.  Computer Scientists believe that anything can be described in a computer in 1's and 0's, as what they call "an object".  Anything that exists, or anything that could exist, an abstract anything, or anything that can be conceived of that could not exist. Computer Scientists cannot conceive of anything that cannot be described, in a computer, as "an object".

Computer Scientists represents objects, as 1's and 0's,  in various different ways, but they all convey essentially the same kind of information. One commonly used way is JSON; another is XML. These are "static" objects. That means that if you discovered from one of them the value of the answer to some question has being "42", the answer will always and forever be "42".

Object Oriented Computer Programming systems represent objects as a program. That means that if you discovered from one of them the value of the answer to some question has being "42", the answer is necessarily true only when you asked it. Whether asking the same question again will get the same answer depends on the program. Whether it makes sense for the answer to change depends on the "Object" that the program represents. You cannot represent the real object "Clock" as a JSON, because the answer to "what time is it?" is permitted to, required to, and expected to change when ask the question same again. A Clock is an "active" object. It ticks; it changes on its own.

An object presented by a program can potentially be changed.  A JSON or an XML object is just a string of 1's and 0's, so it can be changed into a different string of 1's and 0's, but that's not changing the concept object, that's creating a new conceptual object.  A Clock object, representing a real world clock on the wall, may allow the time to be set, just like the clock on the wall my allow you to set the hands. A Object representing a Rectangle may let you set the "height", say to 6, and "Width" , say to 7,  which means that if you ask it for it's Area, the answer is going to be 42, but wont be the same is after you set the height or width to something else. Such an object is "mutable" - it can be changed.  There is a way to ask the object to change, but the object is permitted to refuse to change. If there is nothing about an object that the object will permit to be changed, the object is said to be "immutable".

The A4W is an Object that is by design, an active mutable object, and therefore must be represented by a program. Note that does not mean than any particular A4W must be active and/or mutable. Just because the design enables it change on own, does not mean that any specific A4W does change on its own. And any particular A4W can choose to be "immutable".


The A4W is "Portable" in the sense that a file it portable. [explanations elsewhere: tl;dr: you can move, copy, delete, attach to an email, name, rename, download it].

Note that you can use  (as opposed to just move, copy, delete, email) a file as the thing that is represents (as opposed to just 1's and 0's)  if and only if you have have a program that understands how the thing the file represents is encoded in 1's and 0's.  If the thing that the file represents is a  program, then you must  have a program that treats a file as a program, and specifically one that treats that file as the kind of program that it is.  

* MS Windows is a program that treats files with names typically ending in ".exe", as bytes that can be copied into memory and given control to, so it will run the computer for a while.    

* A web browser is a program that treats files with names typically ending in ".js" (although it has better ways of identifying appropriate files), as a program written in JavaScript. The browser interprets the content of the file as instructions that it should obey. 
    
* A Java Virtual Machine ("JVM") is a program that treats files with names typically ending in ".class" or ".jar" as a file containing "byte codes" which are interpreted as instructions that it should obey.
    
* A Web Application Server is a program that treats files with names typically ending in ".war" as a program, with other data, that runs in a server, including programs that containing "byte codes" which are to be interpreted as instructions for a JVM,  so the Web Application Server will start a JVM and give it control and have it obey the "byte codes".

An A4W design choice that we have taken is that the program that is represents the object that the A4W represents be a file that is understandable by a JVM. The core reason for this decision is that JVM implementations exist for every interesting computer system, already exist on most computers, and can easily be downloaded and instantiated on all interesting computer systems.

This is similar to  a design decision that The program must be written in Java, but it is not quite the same. Although I guess 99%+ of the work done in  JVMs is from byte codes compiled from Java, there are other languages that have compilers that compile to the byte codes of a JVM.  https://en.wikipedia.org/wiki/List_of_JVM_languages lists 48 program languages (20* "existing" and 28 "new" languages) that compile to bytes codes for a JVM. As long as these produce valid .class and .jar files, they are just as good for the A4W as .class and .jar files produced by compiling Java.

***

(*)
Ada , Arden Syntax , COBOL , CFML, Railo, Lucee, Open BlueDragon, Common Lisp , CLforJava, Cypher , JavaScript , Nashorn, Mercury , Oberon , Pascal , MIDletPascal, Oxygene, Perl 6 , PHP , Prolog , TuProlog, Python , R , Rexx , Ruby , Mirah, Scheme , Kawa, SISC, JScheme, Tcl , Visual Basic

















































































# FILE:[A4W-Technical-Structure](A4W-Technical-Structure) 
* An A4W is a file - it can be manipulated using well known file operations such as copy, delete and attach to email
* An A4W contains a collection of files, in a collection of folders, so it is actually a file in a well-known specialized format - a ZIP file. It can be created by "zipping" a folders, containing the appropriate files and folders.
* (Fixme: the following is true but not yet useful. It depends on significant function derive from the JAR's Main program.) An A4W is "executable" meaning that it can be interpreted as a program by an appropriate programming system; specifically by a (Java Virtual Machine) JVM. To make this possible, the A4W is a specialized form of ZIP in a well-known format - a Java ARchive (JAR) file.
* An A4W is "browsable"  specifically it can be deployed in a Web Application Server and browsed from a browser To make this possible, the A4W is a specialized form of JAR file in a well-known format - a Web ARchive (WAR) file.
* An A4W is a "service" (fixme: better word?) - meaning that Server functions can be applied to it. This requires a Web Application Server that has been enabled for Part Servicing, and the A4W WAR file created so that it is a "service". see [Making an A4W a service](Making-an-A4W-a-service).

















































































# FILE:[Making-an-A4W-a-service](Making-an-A4W-a-service) 
#### tl;dr
An A4W is a Part stored in a file, in a standard file format (WAR), than can be "dropped into" a Standard Web Application Server,  with automatically added files that make it browsable by a human and accessible data and/or function to other A4Ws running on the same server or other servers.


#### An A4W is made a service by
1. Being a WAR file. This means that an A4W can be deployed into a Web Application Server, where is becomes a named Web App that can be browsed, using http://domain-name-of-server/name-of-a4w

2. Responding to a set of URL variants:
   1. http://domain-name-of-server/name-of-a4w or http://domain-name-of-server/name-of-a4w/part.html
        The expected response is HTML to display the Part on a browser
   2. http://domain-name-of-server/name-of-a4w/part.json
        The expected response is JSON that describes the Part
   3. http://domain-name-of-server/name-of-a4w/part.url
        The expected response is a URL for the part
   3. others (fixme)

3. Registering the A4W in the Server's A4W Registry  (which is available if the server is A4W Aware so that the Part is available to other Part's in the Server. An A4W that does not do this is only accessible as a service via the http requests listed above. See [Technical details](Technical-details-for-A4W-registration)

These behaviors are automatically added to a Part when an A4W is created by `CreateA4W`. These are default behavoirs but an A4W can provide its own implementation of them.

















































































# FILE:[Technical-details-for-A4W-registration](Technical-details-for-A4W-registration) 

As a creator of Parts you do not need to worry about the structure of an A4W file. It is all taken care of by the default implementation of [co.a4w.create.A4wCreator and its supporting classes](co-a4w-create-A4wCreator).


Fixme: is this still true?

A4Ws that are created by A4WCreator contain

1. A `META-INF/context.xml` file that look like this:
```
<Context>
    <Loader delegate="true" />
</Context>
```
`delegate="true"` means "use class in the shared WAS library in preference to class in the WebApp itself."

Note: it is possible to put the context information in other places. (for example to reference the WAR file so that it is deployed at WS startup. If this is done the `delegate="true"` must be specified there.

2. A servlet startup listener that discovers (by reflection) the WAS's shared registry and (if it finds it, because it is an A4W WAS) it registers the the A4W's context.


***

[fixme: editor needed here]

This directory contains code demonstrates how to access a shared library file in both a strongly-typed and optional manner. This means that A4Ws can use the `RegistryInterface` interface to communicate with the component registry rather than using reflection themselves. This could be generalized to use any interface we need (including `Part`).

The mechanism includes several components: [Fixme: _the following is specific to the Tomcat WAS_].

# API Library
This library is a required dependency for all A4Ws and includes the `RegistryLookup` class for retrieving the shared registry (along with logic to handle when the registry is not present), the `RegistryInterface` interface for interacting with the A4W registry, and would also include any other common interfaces/components (like `Part`). In this particular example, the `Registry` class implements `RegistryInterface`. The `RegistryInterface` can be used to attempt to resolve the `Registry` class, if present. If it exists, the `Object` returned from the reflective method invocation is cast to a `RegistryInterface` and the A4W can interact with it in a strongly-typed manner. If it doesn't exist, `null` is returned and the calling A4W should handle that accordingly. 



# Registry


# Example A4W
The example A4W depends on the API library and uses the `META-INF/context.xml` file to specify that the default app loader (`org.apache.catalina.loader.WebappLoader`) should delegate to parent class loaders before attempting to load a class. This is standard for normal Java apps, but the opposite of how Tomcat class loaders typically work. This means that if a class is present in *both* the `lib/` directory of the Tomcat server and in the `lib/` directory of the webapp, the version in the Tomcat `lib/` directory will be used.



# Reasons for the cast errors
The cast errors (_e.g._ `java.lang.String cannot be cast to java.lang.String`) occur because the a class is considered equal to another class if and only if the following two conditions are satisified:

- The have the same fully qualified name (FQN)
- The have the same class loader

This means that if a class is loaded by a ancestor class loader and then loaded again by a child class loader, these classes will not be considered equal and casts will fail. Tomcat class loader hierarchies are described in the following [diagram](https://tomcat.apache.org/tomcat-8.0-doc/class-loader-howto.html):

```
      Bootstrap
          |
       System
          |
       Common
       /     \
  Webapp1   Webapp2 ...
  ```

  ## Class Loaders
  Tomcat uses the following classloaders:

  ### Bootstrap
  This class loader loads the JRE system classes and any JRE extensions

  ### System
  This class loader loads the catalina system classes and any JAR files on the server classpath.

  ### Common
  This class loader loads JAR files present in the `$CATALINE_HOME/lib` directory. Classes loaded by this classloader are made available to the classes in the system class loader as well as all web application class loaders

  ### Webapp
  Each web application has its own instance of a class loader that is a child of the common class loader. The webapp class loader loads classes from within the `/WEB-INF/classes` directory as well as the JAR files contained within the `/WEB-INF/lib` directory. Because the webapp class loaders are siblings, they cannot share loaded classes. Further, if the common class loader has already loaded a class and the webapp class loader reloads that class, the two implementations will be considered incompatible.

  ## Normal Resolution Strategy
  Normally, in Tomcat, when a class needs to be loaded by a web application the web app class loader checks the following locations in this order:

  1. JVM bootstrap/system classes
  2. `/WEB-INF/classes`
  3. `/WEB-INF/lib`
  4. System class loader
  5. Common class loader

  This means that a class present in one of the `/WEB-INF` locations will _always_ be loaded in favor of the same class in the `$CATALINA_HOME/lib` directory.

  However, in order to make this shared library approach work, the `delegate` flag on in the `context.xml` file causes the `/WEB-INF` locations to be search last meaning that the shared library classes will always be loaded by and referenced from the common class loader.

















































































# FILE:[A4W-Managers](A4W-Managers) 


The purpose of a A4W Manager is to permit many A4W's to inter-operate in a server. (Actually "in the internet"?).

An A4W Manager shows a human (via a browser) many A4W's and permits the user to operate on them, with actions including:

1. Install an A4W. (i.e. get it from somewhere and make it appear to be "here")
2. Choose an A4W. and, may be "Open it". ie. get it to show itself, and do whatever it does for a user.
3. Choose more than one A4W and make a relationship between them. The simple case being "choose _this_ (function) A4W and apply it to _that_ (data) A4W".

The way that the A4W Manager shows that choices of A4Ws and the way that it permits the human to manipulate the A4W's (eg. point and click, drag and drop, cut and paste, hand gestures, voice control, line commands, scripting, etc) is entirely up to the particular A4W implementation.

An A4W Manager is a specialized form of A4W Function.
The implementation of an A4W Manager is an A4W that contains a Part that is a specialized Part Function. That is to say it is that function that this particular Part has that makes it special; there is nothing special about how it is made into an A4W or used as an A4W. [fixme. the exception is the first manager which has to be bootstrapped in the creation process.] Therefore an A4W manager might be acquired, installed and opened just like any other A4W. Since this typically involves using an A4W Manager, there is the "bootstrap" exception. The first A4W manager on a server must be installed without an A4W manager, so the Web Application Server's WAR deployment mechanism must be used. This gives the Server owner control of the system; for example by deploying an A4W Manager that does or does not permit the installation of 'user' A4W Managers.























































































# FILE:[co-a4w-create-A4wCreator](co-a4w-create-A4wCreator) 

A4wCreator creates an A4W that can be deployed in a WAS.

It registers to an instance of PartRegistry that it locates by Class.forName(hardcodedname-fixme);

The PartRegistry Interface permits the registration of Parts via their relative URL (why not whole URL?) and discovery of a ClassLoader.

***

fixme: why not

classloader = classforname(name from servlet context)
registry = cl.loadclass("registry") load registry from whereever it wants

why not loads implements PartRegistry, implements classloader.

does it matter?

***

The default registry implementation provides a classloader that gets its class from (fixme-where to config) currently hardcode /s/repo/Smart-Tech-Pack/*/build/classes/*

but nevers loads from co.a4w.registry or store.a4w.registry - its own stuff. They MUST be in the WAS shared lib.




















































































# FILE:[Chapter-x-Conclusion](Chapter-x-Conclusion) 
Concluding Arguments – which are …? Call to action?

> FIXME: replace this with a prose paragraph summarizing the chapter, with quick-links for the reader-in-a-hurry



































































