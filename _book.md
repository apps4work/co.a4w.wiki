



# The On-Demand Business

_How Apps For Work revolutionize Physical Product Development_

by

[Dave J. Pullin](Dave-Pullin)

and

[Kirby Best](Kirby-Best)

>| test for first editor note

![lets get in a consultant](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQvCcOGX5zd3jEq-FSpd-6ZMWZenYJxTzveVKbnCzdnAH-nco3ktw)


***

## Start Here; Read This First: How do you take your book?[^audiences]
[^audiences]:comment The point of this section is to address Kirby's issue that there are many different audiences interest in different aspects of what we are doing and don't care about other aspects. So this section is to steer them as fast as possible to the right part of the book, rather than have them read it as a novel, and get disinterested. The web page version uses links; the physical needs some other clear mechanism. (page references, and other ways of making it easy to find. Big Pictures, Big Titles, page colors, Tabs ...), and the links we have should be automatically translated into the content (each page numbers) for the physical book. It is really important that once we have triggered someone into opening the book, that they find what triggered them easily, and find that it is consistent with what triggered them.

This is an On Demand Business book so we intend to deliver _What you want, How you want it, When you want it_.

You can read the book from beginning to end following the prev/next links at the bottom of the page in the online version, swipe the page on your e-book, or use a manual page turner for the dead tree edition.

Or you can follow the links [page references] so that you can quickly get to the bits that interest you. If you are a link follower, you might find the online version easier. 
It is at [http://apps4work.info/book](http://apps4work.info/book). 

If you get the wikipedia-problem, come back and read it in the sequence we hope makes most sense. You can see that [here](Contents). 

Or you can take it [a la carte](index).

Or just [read on](Chapter-x-The-Story-in-One-Page) ...

>| test for second editor note
 
## The Style of This Book
![The style of this book](http://stayviolation.typepad.com/.a/6a00d834515bc269e20133f48f98a4970b-pi)

***
![](http://news.blr.com/app/uploads/sites/3/2011/08/Dilbert1.jpg)
























































#  The Story in One Page

## The Story
[^one-page]
[^one-page]:This page is the best one-page version of the whole story that we can write. It links to the chapters for more detail, and each chapter starts with the best one page version of that chapter, with links to the content of the chapter for detail. And each detail page links back to the big picture pages for someone who dips into the book and finds the content without a context.

### [The Problem](Chapter-1-The-Problem)

We had a problem with automating manufacturing. Even though we used the best tools in the industry, it was nearly impossible to get them to do the automated manufacturing we wanted. 

We discovered this was not because the tools weren't suitable for their customers' business but that we are in a different business.

We are in the On-Demand business - high-volume unique products, and not the Long- Run business of high volumes of identical products - and the On-Demand business demands a degree of automation that isn't necessary in the Long-Run business. But not only does the On-Demand business demand the automation, the automation of manufacturing requires the value that the On-Demand business brings to justify economically the cost the automation.

Our problem is how to get the existing industry to grasp the On-Demand business opportunity and to retool to be able to take advantage of it. That may not be _your_ problem. Just because there is a problem does not mean you have to solve it. 

### [The Opportunity](Chapter-x-The-On-Demand-Business)
Just because there is a hole in the market doesn't mean there is a market in the hole.
Is there a market for on-demand products? Is there a market for on-demand garments?

Is the American Consumer patient and willing to put off gratification to a future date? Does the appearance of clothes matter to the wearer? Does it matter if they fit? Do humans really come in just a small set of sizes, defined by a single word or number? Does one-size really fit all? Are people okay with wearing the same style outfit every day? Is it okay for a woman to be wearing the same outfit as another woman in the same party, meeting, or wedding? Is last year's fashion okay this year? Does the consumer want today's fashion today?

Yes, emphatically, there is an opportunity for On-Demand garments. And we suspect it is true of many other segments. This is an opportunity worth pursuing and, therefore, the problem is worth solving.

This creates a dilemma for the incumbent tool providers. They can ignore the On-Demand business, they can do economically unjustifiable automation for the Long-Run business, they can hope to stem the wave of algorithms, they can lead the way into it, or just come along for the ride. Our solution gives them the best chance of not being left behind.

### [The Solution](Chapter-2-The-Solution)

The solution we choose is an open, competitive Marketplace for tools. This is in contrast to the current closed, limited marketplace for tools which cannot keep up with the technology's advancement, and cannot embrace and exploit the power of algorithm writers nor support the needs of the algorithm writers, or allow them to prosper.



We show how existing software technology can be used to the benefit of both the existing tool providers and new algorithm providers, to the benefits of product developers and manufacturers and retailers, and ultimately to the benefit of the consumer.

### [The Project](Chapter-3-The-Project)



The Project is the means by which we can bring this to fruition. At its core it depends on the network effect, and in particular the benefits that algorithm providers can bring to the product brands who are the data providers and data consumers. Making data available for algorithm writers to experiment with, to develop successful algorithms and to prove them, is the best way for data providers and consumers to have better products. 

## Technical Details

The technical details involve a relatively simple programming interface in a singular programming environment (JVM/WAS) that abstracts away the problem of where the data is coming from and the formatting of that data at the primitive level. It is a programming interface that speaks the same data structures as are in a JSON string.

It is a programming interface, and not a file format, because the problem is programs talking to programs, and the solution to such problems, including those inherent in Data File formats, is programs talking programs.
But the program can be manifested as a file which makes it easy for people and systems to evolve from the current practice to the future systems. 

Our system is essentially the wrapping of data sources in an abstraction analogous to JSON, which is a sufficiently comprehensive data structure to handle any current or future data format. 

Our solution is not magic. It does not instantly make any program be able to speak to any other program.
In particular programs, it can only work on data for which it understands the semantics. Not just the values of primitives but the schema in which primitives are compounded into higher semantic objects. This schema problem is potentially an infinite problem, since there is always more semantics that could be understood. 

Our solution breaks down the infinite schema problem into a series of finite schema problems starting at the most primitive JSON data types, through to any level of high semantics in the form of what we call typed JSON, which means schema names at any level of the hierarchy within the JSON.  It breaks down the infinite problem into a series of finite problems that can be solved independently by interested participants, and, where conflicts exist, it can be solved in the only way that computers can solve complex problems which is with a program to translate one to the other.

We chose infrastructure so that putting together these various programs that achieve schema transforms and algorithmic results can be made as simple as "I've got an app for it".

The same core technology that runs apps on Android is used to run Apps for Work. The difference is that Apps for Work primarily run on work computers/servers with an interface to a human, when necessary, using it in a browser. 

In the same way that having apps work on a phone was not an accident but required the design of some rules to make it work, we propose rules to make Apps for Work work. There is no huge invention: little more than drawing the lines on a existing road to establish lanes so that they can be used efficiently and effectively and avoid head-on collisions.  The technology demands that Apps for Work makes would be very challenging but it's all been done, and it's supported by major software organizations; it is battle-tested over the last 20 years, and, if it matters, it is available in versions that are free and open source.

We have a new way for software, specifically for algorithms that add value to physical products specifications, to appropriate value for their software; and for that software, and the other products in the supply-chain traditionally hidden from the consumer, to enter a vigorous, value-based, consumer-centric marketplace.

We explain [the Part Interface](Chapter-x-The-Part-Interface) and [Apps For Work](Chapter-x-Apps-For-Work) in simple language for you to explain to your boss, and in the details you need to evaluate it and even write code.



### [The Garment Industry](Chapter-4-Apps-For-Work-in-the-Garment-Industry)
Our initial focus is the [Garment Industry](The-Garment-Industry), since we built our own [On Demand Garment Manufacturing Factory](Chapter-5-The-OnPointManufacturing-Factory), but we have good reason to believe both that it's a good place to start and that the problems and solutions we discuss are applicable to wider industries, and to the physical product development and manufacturing industries in general.

## Conclusion
This is an opportunity for product developers and for those who provide the tools for product developers and software creators. It is an opportunity that is well suited to the state of the technology and to the desires of the consumers. It is an opportunity just begging to be taken.

We describe how early adopters are making contributions to the creation of the network effect, be they data providers, tool providers, or algorithm providers. This is a value-feedback loop among those players, but also one that will offer significant first-mover advantages.

There are the opportunities for software - for a [better utilization software talent](Utilization-of-Programming-Talent), and better way for [software to make money](Getting-Paid-for-Software), - that have no specific dependence on the Garment industry, since [the Part Interface](Chapter-x-The-Part-Interface) and [Apps For Work](Chapter-x-Apps-For-Work) do not. And there are many opportunities for software to get a leg up that are 
[Garment specific](How-to-write-Software-To-Design-Clothes-in-3D), 
or [general purpose](Priming-The-Pump), 
into open physical product development where the generality of the Part Interface will make returns on investment across all industries.


#  TL DR For Software Engineers

Good software is potentially the most valuable creation of humankind. It is brains on steroids. But creating value is different from appropriating a fair share of the value created, and all the mechanisms used in the history of software rely on [tricks unrelated to the value of the software](Getting-Paid-for-Software). Consequently much of the big money for programmers in doing useless, anti-social, unproductive or illegal things. [The world has more programming talent than is being usefully deployed.](Utilization-of-Programming-Talent)

I stumbled across a solution to these problems when I wandered into the physical product industry - specifically the garment industry. I found that the software is still at the "first level of technology deployment" - computers aiding humans to do better what they have always done: it is, literally, Computer Aided Design / Computer Aided Manufacturing. We have barely scratched the surface of what can be achieved with algorithms applied to the physical product industry. 

Computer __Controlled__ Manufacturing is the enabling technology for a complete new business opportunity - [**The On-Demand Business**](Chapter-x-The-On-Demand-Business), because does not depend on long runs of identical products for its cost efficiency or quality. It opens up the opportunity for smart algorithms to create specifications for better products - [better matched to the wants and needs of the consumer](The-Billion-Dollar-App) and therefore more highly valued. Specifications of products that can actually be manufactured, and for the algorithm creators to [get paid based on the increased value of the manufactured product](How-To-Get-Paid).

Having identified the opportunity , and how to get paid, we have broken down the technical inhibitors into pragmatic feasible  chunks that exploit [the economics of software scaling and respect the diseconomies of software development](Economics-of-Software). This requires no invention; merely the application of normal software practices and established programming technology. The first step is abstracting the source, location and format of product data into a singular programming interface - [The Part Interface](Chapter-x-The-Part-Interface), executing in a [well-established, battle-tested, universally available, programming environment](Programming-System). The remaining steps - semantic comprehension - are tackled by [modularisation of Schemas and Types](Types-and-Schemas).

The invaluable feedback loop between those who own and use product specification data - the participants in the physical product creation design and manufacturing - and those who can provide algorithms that add-value to physical product specifications has a tough time getting started because the programming community typically has neither the knowledge nor contacts to get started, so we are [priming the pump](Priming-The-Pump) to facilitate the [network effect](Network-Effect), and taunting you with some [specific tantalizing opportunities](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way) and, perhaps, [The Billion Dollar App](The-Billion-Dollar-App).

And if you are ready to play ball, [we have a to-do list for you](Chapter-x-To-Do-List).


#  The Problem

We hit a problem in automating some manufacturing; a small problem in the grand scheme of things, but [a big problem for us](Our-Small-Problem).
We cobbled together a solution, while wondering why everyone else in Automated Manufacturing wasn't having the same problem.

Kirby's expansion of his small garment business into a US-based automated manufacturing facility showed that there were problems in the available tools for automating manufacturing, and that the market was not ready for the business Kirby had in mind. It seemed that a generation of software innovation had bypassed the garment industry, possibly because it didn't need it.
But the garment industry is aware of the problem. They debate which technology is going to disrupt the industry, wondering if it will be Blockchain or perhaps IoT.
But these technologies won't solve the industry's problems. 
They will expose the problem, which we diagnose as the lack of a 'systems approach' to the whole issue of garment design and manufacturing.
Steve Jobs said of IBM: "It is a hardware company in a software decade". The garment industry is a hardware industry in a software millenium. As that may be true of much of the physical production industries.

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

And solving these problems, and seizing the opportunity,  creates a new problem: [The Incumbent Dilemma](The-Incumbent-Dilemma)









































































## Our Small Problem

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

















## The Picking Problem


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











































## The Big Problem

The Big Problem for us is a feature - and not necessarily a bug - of the Garment Industry, in that: 

1. The industry is optimized for Long-Run manufacturing, which means the cardinality of actions differs widely. We *must* optimize actions that there is little incentive to optimize for Long-Run manufacturing.

2. The software that supports the industry is not structured to enabling programming to make them do anything that they do not already do. There are exactly zero APIs; data formats are obscure and often proprietary; and data flows are limited to the minimum required for fixed workflow.

The first problem means that we have a unique incentive to do something, and the second means that it is nearly impossible to do it.

The Big Problem - for the industry - is that this is an archaic approach to information systems.

The industry looks to the future and sees technology like BlockChain and IoT, yet they have as little clue as to what they will do with them as most other industries. They wonder which technology will be the most disruptive. 
And they do this navel gazing while the real answer is staring them in the face. 

![blockchain](https://248qms3nhmvl15d4ne1i4pxl-wpengine.netdna-ssl.com/wp-content/uploads/2018/04/dilbert-april20.gif)



If the answer is Blockchain (which it most likely isn't) then for an established player in the garment industry the question isn't "How do I become a BlockChain company?", or "How do I make my garment company software engineers the leaders in BlockChain?" because:
1. You aren't going to be able to do those things.
2. If you want to do those things you don't need to be, and wont be, a garment industry player.
3. It is not going to be BlockChain.

You can repeat the above replacing "BlockChain" with whatever your favorite technology is. 
 
What is more is that you can be certain that almost all proponents of "favorite most disrupting technology" are going to be wrong. If not "almost all", then "all". Like Gods. Because they can't all be right, but they can all be wrong.

As an established player in the Garment Industry, your problem isn't picking the disruptive technology. Your problem is living with it, or to be more precise, not dying from it.

Your problem is avoiding being the one who **can't** work with it. The problem of your competitor being able to do it, while you are still struggling with your archaic information systems.

To make an absurd analogy, do you remember "Silly Bands"? For a few months, these wiggly elastic bands, were _the thing_ every child _had to have_. They sold at profit margins with more nines than you've ever seen before. 
Now I'm sure the fashion industry is much more sane and stable and would never shoot off on something as intrinsically silly as Silly Bands, such as pre-torn jeans. So let's just pretend that there's a sudden fashion for pre-torn jeans sewn up with a silly band in the shape of your initials. So for 3 months you can't sell jeans unless they are like that. 
As a jean manufacturer who couldn't do it, would that affect your quarterly results? As a jeans brand, would you be changing manufacturers? As a jeans retailer, would you be inclined to change your supply to one who could do it?

Of course that's not going to happen, is it? It's not going to be silly bands sewn into pre-torn jeans. It is not going to be anything like that. May be it will be [catsuits engineered to prevent blood clots](https://www.glamour.com/story/serena-williams-response-catsuit-ban).
But how big a bet to do you want to place on it not being anything at all?

I am absolutely certain that algorithms are going to be working on product data to produce products that are better. 
The question in doubt is whether it is going to be **your** data. Whether the data that you have, or that can be produced by your software, can be the input for the algorithms, and whether the results produced by the algorithms can be consumed by your software and used by your processes, and whether your processes are open to the execution of algorithms. For you, it is a question of whether you can carry forward the established position you have and the value you bring to your customers, before they abandon you.

And that is largely a question about [how software works](How-Software-Works).


































## How Software Works

It's commonly believed that the great innovation that spurred the computer industry was the invention of The Computer.

Yet surprisingly, that's not true.

[Charles Babbage](https://en.wikipedia.org/wiki/Charles_Babbage) (1791 – 1871) invented the computer and many  of the concepts of software programming.
Folks like [John Von Neumann](https://en.wikipedia.org/wiki/John_von_Neumann) and [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) did a lot with the theory of computer. But Charles Babbage made his computers out of wood and they didn't work very well. 

It was the multi-million-dollar, building-sized, monstrosities that manifested an actual real computer that kick-started the computer industry.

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











## Hardware mindset

![](https://i.redditmedia.com/Mzh_x4rsmkno7AQikAVguzosm7LgKQply0BDTfL17Nw.jpg?fit=crop&crop=faces%2Centropy&arh=2&w=960&s=301a378550de4982ab8cf17eac821ba7)

The great moment in the history of automation of the Garment Industry was the invention of the Numerically Controlled Cutter. Precise, repeatable, reliable cutting to replace a pair of scissors. And multi-layer cutting replaced many, many pairs of scissors and the hands wielding them.

This colossus required feeding. It could not cut around cardboard patterns, nor trace lines on paper, but needed digital specification of lines. So software was created to help get lines into a computer instead of drawn on paper.

The colossus consumed fabric - lots of it - so the layout of polygons on the multi-layers of cloth needed to optimized, so nesting software was created, that worked long hours to save a few percent of cloth -- well worth it for the volume of pieces that would be cut.

And groups of colossi needed to be efficiently deployed too, so Cut Room Optimization software proposed operation plans for the best schedule and costs.

On the other hand, post-cutting optimization was "low cost labor". It's fairly easy for a person to pick from the cutter bed a stack  of left leg pieces and a stack of right leg pieces and take them to the lady who sewed left legs to right legs.

Further back in the production process, software was enhanced to provide more information for the colossus, or the software that fed it - e.g. notches to cut, permitted orientations of pieces to optimize placement. But the software remains to this day relatively "dumb". 

Twenty-five years ago, $50 house design software understood the semantics of a "wall" and a "window". Walls joined together. Windows can be placed in walls, but not where there are no walls. Windows cannot be placed across the junction of two walls. Walls are three dimensional objects that can be viewed in elevation, and a window in the wall in elevation can be seen through, and enables you to see the wall on the other side. There are no equivalent semantics in garment design software. The software does not know that the designer is designing a collar; she is merely drawing lines that look like a collar. Or rather, that are shapes of pieces of cloth that can be sewn into a shape that is a collar. The software does not understand "zipper". It does not understand that a zipper must be placed into fabric, and not where there is no fabric. It does not understand that a seam cannot run across a zipper. It is merely drawing lines that the designer might annotate as "zipper". Generally only semantics are recorded when the colossus needs to know - such as the distinction between a fold line and a cut line, because cutting a fold line messes things up.

Throughout the product design and manufacturing process is it self-evident that "CAD/CAM" is an accurate name. Computer Aided Design / Computer Aided Manufacturing. It is Design done by a human, Aided by a Computer. It is Manufacturing done by a human, Aided by a Computer.

The information flow is human oriented. Humans are typically involved in every data flow. Much of the data is human oriented. A sketch, a photo, a spreadsheet, a textual note. The more advanced form is an information flow that is machine readable, rather than on paper, and communicated by a shared file system or an email attachment, rather than sneaker net. Comparatively recent software development is the Product Line Manager (PLM), which is a manager of the disparate data and human interactions that comprise the product development process.

A net of all this is that while a technical designer in a Product Development House ought to be worrying about the application of Machine Learning, AI, and Big Data to develop better, more profitable, more customer responsive product to the market place, she's actually more bothered about how difficult it is to export her data from her product design system and get it imported into her manufacturer's product system.



















































































## We Can Do Better


Thirty years ago, the State of The Art for the Software Development Life Cycle (SDLC) was 2 years between versions.
It involved a series of consecutive processes, in what we called a "Water Fall", something like:
1. * Requirements
1. * Specifications
1. * High-level design
1. * Low-level design
1. * Coding
1. * Inspections
1. * Unit Test
1. * Function Test
1. * Build
1. * Packaging 
1. * System Test
1. * Release

For example "Build" was performed by the Build Group, led by the Build Manager, and the process took perhaps a week in the schedule.

Today a programmer can open his Integrate Development Environment (IDE), create a new project, give it a name, choose a type, perhaps make a few choices, click the "Run" button, and he has a fully working product. It may not do much - it may only say "Hello World" - but all the paraphernalia for getting the product built happened automatically. And the word in Nerdville is that if it takes more than 15 seconds, you should get a new employer. (And the employer should know that if it takes more than 15 seconds, your programmer is now on Reddit or LinkedIn.). 

The task of programming isn't concerned with that paraphernalia; it is concerned with adding value to the "Hello World" to make the project do something useful.

Product development life cycles for garments are measured in Quarters, several of them, sometimes more than 4. "Princess Michelle creates a new sensation with the dress she wears to the Royal Wedding; we'll have a dress like that in our store, _in less than a year and half_."

A high-end fashion website grabs the latest fashion from Paris and advertises to its customers, so that they can purchase a skirt, seen yesterday in Paris, for $1300, if they put 50% down and wait 6 to 12 months. "Yesterday's fashion, Next Year".

Everybody knows that in the future everything will be made by robots and computers and machines. Although about 80% of people are sure _their job_ [will be much the same in fifty years](https://youtu.be/y3uuX8Jtqxw?t=254).

Skilled professionals in the Garment industry are firmly in that 80%. And they are just as wrong as most of the rest of the 80%.

There is no question whether new innovative software will break into the garment industry. The questions are when will it happen; which existing players, if any, will survive it; and, may be, whether any existing player will lead it.

We need an Integrated **Dress/Design** Environment in which the paraphenalia of the development process is taken care of by the software. In which the process of creating a dress is little more than giving it a name and choosing the type. Where the dress is always a complete garment - complete, for example, with [construction information](Construction-Information), - and always just one button click away from something that can be worn, on an avatar or a human, even if it starts only as the "Hello World" of dresses (like a shift dress). We need software that understands the semantics of the product being designed, so that it takes care of the human-mind-numbing details.
We need human time to be consumed adding value to the product specification, and the associated elapsed time to be a choice we make in exchange for the value we get, not the unavoidable delay while we crank the wheels of an archaic process.

And just like the Programmer's IDE, the Integrated **Dress/Design** Environment isn't, and can't, be one monolithic program; it must be a set of programs working together, open to new function, and advancing with the needs of its users.



















































































## Leaving Money on the Table


The Apparel Industry is intensely focused on costs. Product developers and manufacturers are irked by retailers taking 50% of the retail price, while retailers are going bankrupt with that 100% markup.

Even though the actual manufacturing costs represent a small proportion of the retail price - and have been squeezed by off-shoring to low-labor-cost countries, - margins are tight, and it's still always seen as worthwhile to squeeze another cent out of the manufacturing cost. And the lowest cost manufacturing goes hand in hand with the highest volumes. The quality and efficiency of manufacturing, especially in low-labor-cost countries, depends a lot on doing the same thing over and over again.

Yet the customer, especially the American female customer, wouldn't be seen dead wearing the same garment over and over again. Showing up at a wedding wearing the same outfit as the Mother of The Bride is a fate worse than death. The customer does not want to wear what any other lady in the room is wearing, and she will not wear what she wore yesterday, or what she wore last year (unless it's still fashionable - but there is an industry - the Fashion Industry - dedicated to making sure that what she wore last year isn't fashionable.)

The Apparel Industry acts as if their customers' size and shape can be described by one single integer number in a small range, and that's not even including the odd integers. With the recent trend in vanity sizes, it would appear that the industry is more concerned about what a size is called, than what size a customer actually is.

There are good commercial reasons for this 'size blindness': the size of the shelf (or rack or warehouse), and, somewhat, the manufacturing run length. More sizes means more inventory, more working capital, more risk, more errors in forecasting, more discounting, higher production costs, and lower net margins.

>Sidebar
>
>### Cell Size Matters
>If you guess - sorry, forecast - a number, you will get it wrong to some degree. For example, if you estimate the voting pattern by phoning 1000 people you get an margin of error (a confidence range) of about +/- 3%.
>If you guess whether 1000 people will buy red caps or blues caps, your confidence range will be about 3% - about 30.
>
>If you divide the population into smaller cells, say men who buy blue caps, your error bar is a larger percentage of your smaller cell. 
>For example it might be 5% of the 500 men - which is 25 (which is less that 30!), but there two of them - so the total error is 50. 
>The more cells there are, the smaller population in each cell, the bigger the total error is. 
>
>In the garment industry "error bar" is spelled "remainders" or "markdown" or "lost margin".
>
>But it is worse than that. 
>One side of the "error bar"  is how many you had left over, which translates into  markdowns. The other side of the error bar is how many you didn't have to sell, because you didn't have enough.
>Your retail-to-cost ratio ought to lead you to prefer leftovers to lost sales. You should bias production to have more stock than you can sell, rather than making sure you can sell what you produce, (like [books]>(Misunderstanding-Book-Returns)). But more, smaller cells, means bigger error bars, which means more over-production, which means more markdowns.


## But Size Matters

Anecdotal evidence from discussions with women show it is clear that "fit" is the number one requirement for clothes. Asking how much more they would pay for clothes that fit, versus clothes that don't fit, gets a weird look. They would not buy clothes that do not fit. Or if they did, it would only be if the discount was sufficient to pay for the cost and/or effort to alter the clothes to make them fit. They are not going to _wear_ clothes that don't fit. 
But reality is worse. 
They buy clothes that don't fit all the time.
They pay full price for clothes that don't fit and then pay more to make them fit. "I paid $80 for prom dress for my daughter, and $120 for the alterations to make it fit."

And it's not only fit: "I pay $40 to have the pockets removed from each pair of pants I buy." "I'd buy that dress if I could add a slit."

Therefore we have a customer set that craves uniqueness that is served by an industry optimized to one-size-fits (well, almost one size). 

For a moment, let's pretend that the cost of manufacturing a garment is actually zero (rather than just just very close to zero). The first thing that changes is the accounting practice. Accountants like to take the cost of a product and add prorated SG&A and profit margin to get to the selling price. It is not a good idea to scale up a from a zero cost to get to your selling price. You have to price the product to its _value_, not its manufacturing cost. Apple does not sell an iPhone based on what it costs to manufacture; Apple prices it at what the market will bear. 
You have to design the product, and the development and manufacturing process, to maximize the value, not minimize the cost.

Is it possible to start a business based on the principle that your product will be priced five times higher than the current market, and cost two or three times more to manufacture? Yes: Starbucks.

The market and the technology exists to do this for apparel. [The On Demand Business](Chapter-x-The-On-Demand-Business). If the industry doesn't do it, it is leaving money on the table.
And by 'industry' I don't mean just the big brands, I mean the [entire supply chain](Value-in-the-Supply-Chain).


## Value in the Supply Chain

I talked to the guy selling ribbons. I thought of _Ribbons for Your Hair_, and _Yellow Ribbons_, but I was educated that ribbons are parts used in the construction of garments or the construction of parts, such as a zipper, that are used in the construction of garments.

And then I got to understand that there is a long supply chain of value.

Brands understand their customers and may sell the value of their brand, and they might sell greater value if they went into the On-Demand business. But the supply chain sells to the next step in the supply chain. The ribbon guy has to sell the value of his ribbon to the zipper manufacturer, who has to sell the value of his zipper to the garment manufacturer, or may be the garment designer.

I even found the guy who manufacturers thread. In particular, he sells thread that he claims has extra-ordinary value - carbon fiber-based thread. He sells to the guy who makes ribbon, who sells to the guy who makes zippers, who sells to the guy who makes garments, who sells to the customer.

I feel for the guy who makes carbon-fiber-based thread. I presume that his claims that the thread makes a better garment are correct and his skills in determining the right carbon content for a given application are valued. But it's not my job or my skills to determine the validity of his claims.

I feel for him because the process of getting his value to be appreciated by, and therefore paid for by, the customer who benefits from it is so tortuous and indirect.
Each step in the supply chain is guarded by someone whose primary question will be "Is it cheaper?", by someone whose connection to the customer's valuation of the benefit is only slightly less remote than the supplier, and who, honestly and reasonably, doesn't know and will most likely not take the risk.

In this information world, we can do better. In the On-Demand Business we can connect the supplier directly with the consumer, taking out the risk, and leaving the supplier and the consumer to strike a deal on the value vs. cost.












## The Billion Dollar App


Consider this problem (and bear with me if this makes no sense to you):

> _**Create an algorithm**_ that, given an fine-grained irregular polyhedron and a large grain more regular polyhedron obeying certain specified geometric rules (such as bilateral symmetry), adjusts the latter such that it encloses the former, maintaining those rules as invariants.

That's a wet-dream for the nerdiest nerd, that he might solve as a PhD thesis, or just to show off on Reddit r/DataIsBeautiful. It is harder that solving Tic-Tac-Toe and easier than an algorithm that beats Grand-masters at Chess (which is old-hat). It is quite soluble for a good programmer who knows his geometry.

Consider this problem:
>
> _**Fit a dress**_ pattern to a specific woman to make her look as attractive as possible.
>

That's a dream for many women, and a nightmare for the garment industry.

**But they are the same problem.** The first one is simply the mathematical expression of the second problem. 

It's a nightmare for the garment industry because it can't be done by their existing product development and manufacturing process. And it's worse than that, because it is just one example of how algorithms could be applied to the industry. Any good software engineer seeing the state of the industry could come up with dozens of algorithms that would change the industry: to make better products - which is what the customers want; or to make products better - such as faster and more responsive to changing customer desires - which is what the industry must do to be more profitable.

The technology that can deliver a dress customized to make a specific women look as attractive as possible (given that algorithm) is, of course, [On Demand Manufacturing](Chapter-5-The-OnPointManufacturing-Factory).

If you are an incumbent in the industry, then maybe the opportunity for your company is to be the creator and owner of that Billion Dollar App. Of course, that's assuming you beat the best software engineers that choose to tackle product industry problem... and that your app turns out to be the right Billion Dollar app... and that it's the only one, or at least that you can keep up with all the software engineers that are also getting into new billion dollar apps.

Or you could be skeptical. 
You might feel that garment industry problems aren't amenable to algorithms. 
Your gut might tell you that the problem I described is impossible to solve; you don't need to worry about it. 
You would have plenty of supporters for this view. 
In fact, [surveys](https://youtu.be/y3uuX8Jtqxw?t=254) show that while the majority of people believe that almost everything will be done by robots and computers, they also are confident that there will be an exception. 
There's even consensus on what that exception is: "My Job". 
Everyone feels other people's jobs can be replaced by algorithms but _their_ job can't; it's too hard, too subtle, too something for a computer to do.  

I have been assured by professionals in the garment industry who are absolutely certain that while a computer can win at Jeopardy, drive a car with a large multiple of safety over a human driver, or land a rover on Mars, 
an algorithm will never be able to turn a pattern for a medium-sized skirt into one for a large-sized skirt.

>sidebar
>## Attractive Math, Bi-lateral Symmetry, etc.
>If you think this problem can't be solved because "_attractive_" can't be defined in math, you are wrong.
>
>A common myth in the fashion industry is that the result of their work is strictly in the eye of the beholder, and therefore cannot be defined such that algorithms can be applied to it. It turns out that humans are much more predictable than that.
>
>Humans have been subject to countless generations of [sexual selection](https://en.wikipedia.org/wiki/Sexual_selection), and we are pretty clear about what we consider "attractive" and, surprisingly, it is "average". Not "normal", but "average". Most humans deviate from the average of many humans, but the average of many (or even a relatively small number of) humans is what we consider attractive.
>
>![average faces](http://1.bp.blogspot.com/-nVYbLa7aTyY/UlSmgq0hTmI/AAAAAAAABJo/ZMjFZ-_peTc/s320/average+male+faces.png)
>
>You can check this out for yourself [here](http://faceresearch.org/demos/average).
>
>The most obvious mathematical characteristic we look for is 
>[bilateral symmetry](https://en.wikipedia.org/wiki/Symmetry_in_biology#Bilateral_symmetry),
>aka [reflection symmetry](https://en.wikipedia.org/wiki/Reflection_symmetry).
>
>This is clearly true not only of faces but bodies, including the fact that "attractive" means symmetrical and that most humans aren't actually perfectly symmetric. Dressmakers and tailors know this, and they adjust clothing to create bilateral symmetry where it did not quite exist.



Or you may be comfortable with the position that it can be done, but it _won't_ be done.

You are wrong. It can be done and it _is_ being done. Your strategic choice is whether to oppose it or lead it. You can be the bleeding edge, or the [early adopter](Early-Adopters), or just part of the herd that follows, as long as you don't become the Johnny-come-lately who is likely to find Johnny doesn't have a business or a job left.

If you are not going to be Johnny-come-lately and you aren't going to bet your business on being the creator of all the billion dollar apps that will come along, your best bet is to make sure that you can take advantage of all that comes along that you might need.

If you are going to be the software engineering company that makes the Billion Dollar Apps, or one of them, you are going to want as many ways for your algorithm to be exploited as possible.

These two needs are the motivation for [Apps For Work](Apps-For-Work).



## Utilization of Programming Talent


The world has more programming talent than is being usefully deployed.

Good programming talent should be seen as one of the most valuable assets that humanity has. The key differentiation between humans and other animals is our brains. Good software is like our brains on steroids. Good software multiplies the value of human thinking. For example, a programmer thinks though how to use NAND operations to perform a floating point multiplication and embodies that thinking in an algorithm that then does floating-point multiplication trillions of times, without anyone else having to think it through. A programmer can figure out how to use a map to find the shortest road journey between two points, and then millions of people don't have to.

[A programmer can write code](https://youtu.be/0eqqCwhPlyU?t=545) that will figure out that a certain pattern of small movements in stock prices often predicts a specific subsequent change, so that a banker can bet a billions dollars on that prediction and be right often enough that his bank can snatch unearned profits out of the hands of another bank, and fail so rarely and so spectacularly that the government will bail them out. 

_That's where the big money is for programmers, but how is that a useful deployment of programming talent?_

Malware is often an incredible feat of programming, but how is that a useful deployment of programming talent?

And yet we know from our own experiences, and from the experiences of others, that deploying programming in the garment industry is really hard, and we have good reason to believe that other physical product industries are equally impenetrable. If we made it possible, or even easy, for software to be made to help the physical product industries, how much better off would consumers be? How much better off would the products be? Better fit, more in line with the customers needs, more sustainable in the manufacturing or resource consumption, or better in ways that cannot even be enumerated until somebody does it?





















































































## Getting Paid for Software

I am older than software. At least, I am older than the word 'software', if not the concept.
So I have the dubious benefit of having seen it all.

It's manifestly obvious that software can create, and has created, enormous value. A large proportion of the wealth created during my lifetime is a result of what software has done. Which means what programmers have done. Software is 'brains on steroids'. Good software is a multiplier of brain power. It could be the most valuable commodity mankind as every produced.

![Software Companies now dominate Company Values](http://2oqz471sa19h3vbwa53m33yj.wpengine.netdna-cdn.com/wp-content/uploads/2017/11/top-10-companies-100-years.jpg)

But creating value and appropriating value are two different issues.
The ability for the producers of this commodity to appropriate a reasonable share of the value it has, through the entire history of software, depended on tricks. The financial return on the programming investment depended not on the value of the software, but on how successful a trick could be found to get people to pay for it.

## The Tricks
### Free
In the beginning, software was free marketing support for hardware. Computers cost multiple millions of dollars and did (by today's standards) almost nothing. Programming was entirely specific to the computer being sold, and it was tossed in for free.

### Monopoly
Then lawyers fixed the problem. The Justice Department thought IBM was getting too big for its boots, and decided to create a market for software by forcing IBM to charge for the software it provided. Since lawyers are experts at everything, including computers and market economics, it failed. But it created a handy, highly profitable revenue stream for IBM that lasted longer than its hardware profits: the software monopoly. For all practical purposes, a customer of IBM's computer hardware had no choice but to buy the software, and as soon as he used that software to join with the programming or data that ran his business, he had no choice but to continue paying for the IBM software.

At one point in my career it was my job to explain to customers why we had increased the price of the software. The reasons we showed included the inflation rate and the cost of electricity and the wage rate and all sorts of nonsense. But the real reason we put the price up was "because we can and you have no choice but to pay it". (This is the strategy discussed [here](The-Billion-Dollar-App)). Ironically, IBM accidentally chose to make the charge for the charging of software a monthly licence fee (rental) rather than one-time-charge (purchase). It was "an accident" because they just copied what they were doing for hardware (because of the "Hardware Mindset"). The irony is that IBM stopped renting hardware (see [how to screw your company and retire rich](How-to-screw-Your-Company-and-Retire) ) and learnt the hard way, before they did it to software (which was always second to hardware in IBM).

### Lock In
"Lock In" is where the customer can't stop using your product. They are captive customers. This is the aspect of computing that the lawyers didn't get, and it works for software vendors even if they aren't hardware vendors.

As soon as a customer starts using your software, they are building an asset that they own but you control. At least for software built in the twentieth century. They might write programs, in which case their programs are dependent on your Application Programming Interface. (By the way, "API's" aren't a new thing; they have been around since the beginning of computing. But the Computing Industry excels at "discovering" things that have existed for ages. If the Auto industry followed their lead, we would see cars advertised with slogans like "Now With Wheels").

Even if they did not write programs, they used your software to create, or at least store, data. Their data is valuable to them; their data is their property. But without your software they can't access it, and without your API (and especially if you don't have one), they can't use it.  We didn't call it "Ransonware" back then, but that's what it was.

### Maintenance Fees
Ah, but why does it matter that the customer is locked in to your software if the customer has bought your software for a one-time-charge? The answer is "maintenance fees" - which are just the software company equivalent to IBM's Monthly Licence Charge, though it works better (for the software company, not the customer). (Can you tell IBM was not a software company?)

Under this trick, not only did the customer pay the software company a one-time-charge to buy the software, he also had to pay a recurring charge for "maintenance". 
The charge was typically a fixed percentage of the one time charge. And not the one-time charge that this customer paid, but the current list price. 
Salesmen made full advantage of this, engaging in hard - but mock - negotiations over the one-time charge, ending with giving the customer a huge discount because the software company made almost all of its money from the maintenance fees. 
And there was no discussion to be had about the increase in the maintenance fees. It said it right there in the contract you signed: it is a fixed percentage of the number in our current price list. (A number that we can make anything we want, because nobody is actually paying it).

![selling customers](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT0ImjZdn_RecJ-9KNgZ6ZfNP0dTV-ogVloSFb0KlQsas5OeazJ)

This was the entire strategy of Computer Associates. They bought up companies with locked-in customers and maintenance contracts, and screwed them.

... for maintenance of a commodity that never wears out and costs nothing to make a new copy.

### Dongles
Because it doesn't cost anything to make a copy of software, and you can't charge one-time-charge or maintenance fees on boot-leg copies, pirated software is a problem for software companies.
(Notice that software companies have a problem with other people pulling tricks that prevent software companies' tricks working).

When the PC industry flourished and software became something that ordinary consumers bought for tens of dollars rather than something that only big companies bought for thousands of dollars, pirating software flourished too.

This was the days of "shrink-wrap" software, so-called because it came in a big box, mostly containing air, that was shrink wrapped in cellophane. (And a "manual", which, for younger readers, is a dead-tree edition of a website.)

During this time, the industry became briefly infatuated with "dongles". A dongle is a piece of hardware whose soles purpose was that is was required to be attached to your computer for the software to run. If it wasn't there, the software refused to work. This meant that you could not run a pirated copy of software without a dongle, and it was hard, expensive, and perhaps impossible to copy the dongle, or at least harder than it was worth. 

This worked okay for shrink-wrap software since the dongle was included in the box. But it was unpopular with consumers for various reasons: it was an extra hassle, sometimes it didn't work, and why can't I run my software (that I have paid for) on both of my computers?  It wasn't that great for software companies either: it was a cost, it was not fool-proof, and more significantly it's not hacker-proof since the dongle can be spoofed.

In the consumer shrink-wrap software business, dongles went out of fashion quickly and well before the Internet, which would have wiped them out instantly were they not already extinct. The Internet brings easy cost-free distribution of software (and a whole bunch of new tricks), for which dongles are obviously not going to work.

Dongles are still popular with high-priced industry software - that is still in the process of discovering the Internet. Hardware-wise, they are usually just USB-attached devices looking like USB flash drives, but actually with processors that do encryption. They have become much more sophisticated in their communication with the software, allowing, for example, the verification of a specific copy of the software to work only with a specific instance of the dongle. The software companies believe they are fool-proof. Their customers know they are still a huge hassle. And hackers knows that they still aren't hacker proof. But they do destroy many of the benefits of the Internet for this particular software product.

### Open Source
Before delving into the 'Software Tricks of The Internet', we should consider Open Source. The Open Source movement started a few years before the Internet became Big. This is not a coincidence because without open source the Internet would not likely have become Big, or at least not as the Internet as we know it.

The Internet is overwhelmingly operated on open source software. Open source software has made a huge but uncounted contribution to the lifestyle of humans.

But why should the creators of this wealth be obliged to give their creation for free?

Richard Stallman, one of the founders of the open source movement, vigorously distinguishes between "free" as in "Free Beer" and "free" as in "Free Speech". Or, in French, between gratuite and liberte. He asserts that Open Source -- free software - is free like free speech. 
Programmers are at liberty to do what they like with it.
He is right in theory, but he's not living in reality.
In reality, open source software is free, as in free beer; you don't pay for it.

So if you are a software company creating open source software, you have to come up with your trick to appropriate a share of the value you create.
Services is the trick most commonly used by open source software companies.

### Services
You get our software for free but you pay us for services to help you use it.

This is an awful trick. If the software is good software you should be able to use it wihout buying services to help you. 
The trick incentivizes the software company to write bad software. In a proper market, the value of the software should standalone from the value of services.

### Advertising
The early Internet is all about eyes.  Get people to visit your website and you can monetarize them by advertising to them. And now this has translated to Apps and any form of information services.

Assisting people to find the products and services that they need or want, and assisting suppliers to find people who want or need what they supply is a valuable service to both consumer and supplier. 
Poking people in the face with advertisements at any and every opportunity is a scourge on humanity. 
It is most certainly not the way a valuable product should determine its value in the marketplace. 

It is anti-market. 
The consumer is paying a cost for the product he wants, but he does not fully know what that cost is before he pays it, and, often, not afterwards. 
The cost of advertising is attention and the costs associated with losing that attention. 
I have something I need to do or want to do and I am not helped, and am actively hurt by, advertisement intentionally and often successfully distracting my attention to something else. 
I have a limited supply of attention; I value the resource. 
Why should anyone be free to snatch that resource from me at any opportunity they can, any more that they should be free to snatch my wallet?

The relative ability to steal peoples' attention is certainly no way to establish the value of a software product.

### You  Not The Customer, You Are The Product
Advertising is just the beginning of extracting a cost from you that has nothing to do with the value of the product; a cost that you don't know before or after you 'buy' it. 
It is not a process where you buy something for the price that it is worth to you. 
It is the company buying you for an undisclosed price, and selling you to whomever they can for whatever they can get.

Facebook is a company worth hundreds of billions whose market value is built largely on its ability to sell the private property of the people dumb enough to entrust it to them. 
It is analogous to a parking lot company whose small print says that your car becomes their property, or if the Post Office opened your mail and sold off the contents. 
Or if banks bet the money in your bank account at the local casino. (They don't; it's not a local casino that they bet your money in).

![banks](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRz219D5PsPwfkweC8kdL7A_1yJbA3EPTmcYzdTYmiaDZCpKWbAMw)

Again, the price you pay for the use of Facebook software has no bearing on the value you get.

### Freeware and Malware
Malware is clearly the limiting case of "undisclosed cost". You are getting software that has no value to you, but it steals value from you.
I put Freeware in the same group because you can't tell the difference.

### Trialware, Limited Use, and Free for Personal Use
Trialware is a half-decent way of allowing the consumer to see the value of what they are getting before they pay for it.

It fails for the consumer when the trial version doesn't do everything that the full version does (so the consumer has to guess the value of that), and it fails for the software company when it does do everything the consumer wants (because he doesn't have to pay anything). 
Free for personal use (charged for commercial use), or any other form of customer set distinction is hard to enforce, but also tends to cause price distortions and perverse incentives.

Customers who 'buy' into something 'for free', typically do not understand the costs. 
They are surrendering to ransonware, because they are coming dependent. 
No company has a business model that is "give all our products away for free forever". 
Some customers, at some time, are going to be converted from free to paid, at a point that the company controls and the consumer probably does not know or understand. 
For example check out Amazon's AWS terms and conditions and try to figure out when you will hit the boundary of the "free" level and what it will cost you when you do. Good luck.

### Subscriptions
The latest fashion in charging for software is software-by-subscription. Adobe, Microsoft, Quicken are at it. This is just 'lock-in' re-buzzworded. They have your data, either in their cloud or on your computer in their format, and unless you keep paying them a subscription, you can't get at it. Legal ransomware.

Intuit did this with Quicken for more than 20 years - a de facto subscription service but not called that. 
Every couple of years you had to pay 100% of the purchase price to get a product that is essentially the same as, but sometimes worse than, the previous version, just so that you can continue to download transactions from your bank (a service not provided by Intuit). 
The consumer must keep paying Intuit for software they have already bought for a service provided for free by a bank. Legal ransomware. 

Note that Quicken keeps your data in a impenetrable private binary format with no API and crappy GUI-driven import/export functions. Sound familiar?

## A Proper Market For Software
It has been said that Black & Decker had an "Ah Ah" moment when they realized their customers don't want drills, they want holes... although I still haven't found the shelf of holes for sale in Home Depot.

Kirby stands in a bookstore and admires the structural integrity of the binding of a book.

Programmers admire the elegance of the structure of a program (or maybe just how few a characters it can be squashed into.)

But normal people buy drills for the holes they make, books for the words they contain, and software for what it _does_.

In particular, the consumer of a software that helps make a better product, is buying the product, not the software. More specifically, he is buying the added-value of the product that the software adds.
That is the real measure of the value of the software. 
A real market for software would display (ideally, literally) what the software does for that product to the consumer who also sees the price for that value-add, and gives her the choice to buy it or not.

And by "her" I mean the consumer of the product. 
Almost all software associated with product development is consumed by people in the development process, not the consumer of the product.
The software sales pitch is probably to a procurement professional measured on keeping to budget, who must be convinced that the cost of the software will be handsomely returned, as it increases product margin, by the use of it by some professional in the CAD/CAM. 

It likely that neither the procurement professional nor the CAD/CAM professional has heard or seen the VP of Sales pulling her hair out because it takes 14 months to get a product from concept to the retail shelf, nor, even if they have, would they be able to relate what the software did to but a tiny proportion of that 14 month cycle.

This is not only true of software but also true of most of the supplies that go into the garment product. 
See [The benefits to The Supply Chain](Benefits-to-The-Supply-Chain).

But imagine instead that the software presents its results directly to the woman who is buying the dress. "_Here is what you look like in the standard dress_" vs "_Here is what you look like wearing the pattern enhanced by our make-you-look-cute software_".

The question is not which one she is going to buy; it is how much more she it willing to pay. And 100% of that extra goes to the software creator.

No procurement officer risked his career. No brand had to gamble on whether the software does what it claims, nor discount in its evaluation of the software the 90% of cases where it might not be perceived as working.

It is a straightforward bargain between the person who adds the value and the person who gets the benefit. 

Like a market is supposed to be.









































































## Economics of Software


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




















































































## Economics of Robots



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











## IMHO The Industry Garment designs clothes the Wrong Way

>sidebar
>
>IMHO = _In My Humble Opinion_ where "humble" is used in the internet sense of "I am being an arrogant prick".
>
>My excuse for this is that sometimes incredibly useful to have someone looks a problem from farther away, and to look
>at it from a different prospective, especially if armed with a pile of tools that might useful.
>
>But the real reason is that I can't help it. I question everything. I wonder why I do that?

What is wrong with the way that the industry designs clothes is that they don't design _**clothes**_.

A technical pattern designer does not design clothes. She designs shapes of pieces of cloth that can be assembled (or might be able to be assembled) into a [3D shape](The-Role-Of-3D) (according some rules that may never have been defined, but someone "just knows") that matches what the creative designer desires. 

Depending on the pattern design software she uses, she not may be even doing that. She may be defining pieces that if certain edges are folded over then they might be assembled into that 3D shape. She's doing this because she, and the software she is using, is serving the Colossus that only cares about what to cut. 
Seam allowances - the parts that should be folded over - are of no interest to the colossus, they are just for the low-cost labor, and so they are an afterthought.

But a little thought shows that it is the cutting line that should be the afterthought. Here is a piece I defined with appropriate size and shape - with the required wiggly edges to create the pleasing 3D effect. Now I want to manufacture it and since I have decided to join the edges together with sewing and not super-glue, I need some extra fabric for the seamstress to work with - the seam allowance _added_ to the piece, to get to the cut line.

But really the piece shouldn't be the starting point, either.

It is analogous to designing a house by drawing a plan marking the positions of nails and 2x4s. 
You can't build house without knowing where the nails and 2x4s go, but you don't design a house that way.
The design of house gets turned into "where that nails and 2x4s go", not the other way around.

An analogy for programmers: it is like you writing ones and zeroes and having a compiler turn it into Java. 
Yes, I know we have programs that can do that (why wouldn't we? - we are nerds), but that's not how we do programming.

A designer of clothes should design clothes using a 3D representation of the clothes adjusting the 3D image to get the desired pleasing effect. The problem of determining the pieces and how to assemble them is job for a computer. 

Since we know this can't be done, I have written a chapter on [how do it](How-to-write-Software-To-Design-Clothes-in-3D).




















## The Incumbent Dilemma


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








































#  The On Demand Business

The On-Demand Opportunity is possible because there is now [manufacturing technology](Technology-Driven-Opportunity)
that makes it possible
but it's not the only technology that needs to be present to capture the on-demand garment business.
[Technology is needed](Making-the-On-Demand-Business) for the entire development process: design, selling and ordering On Demand garments.

We do understand that we are optimizing for value, not cost. 
[On Demand Manufacturing Costs More](On-Demand-Manufacturing-Costs-More)
and [On-Demand is not for Everything](On-Demand-is-not-for-Everything).


## Technology Driven Opportunity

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

















































































## Making the On Demand Business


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








## On Demand Manufacturing Costs More

__I’m sure you are thinking producing in the US has to be more expensive and therefore not something they can entertain. What I am missing with that assumption?__

What you are missing is the money you are [leaving on the table](Leaving-Money-on-the-Table).

Yes absolutely, it costs more. It costs more to make it in the US and it will cost more to make it on demand. It will cost more to ship it individually  to your customer by FedEx then it would to shipped to a distribution center in a big truck with a thousand other garments. 

>| test for third editor note - this one is two lines and in a different
> page than the first two, and the only one in the page

It costs more to make a coffee in Starbucks than it did to make that brown stuff people used to sell as coffee for a dollar. But Starbucks sells the coffee for 5 to ten times the price.

Starbucks gets that they are in the business of making and selling value.
If your coffee in Starbucks is not exactly wanted they will throw it away and make you a new one. They don't sell it at a discount to someone else.  The Garment industry needs to get into the business of creating and selling value. 


Nobody wants to pay more for anything than they have to. But you should do Market surveys to find out how much people are willing to pay full clothes that fit. How much are people willing to pay for dress that they know for certain is unique? How much are they willing to pay to get what they want, the way they want it, when they wanted it?

They are Americans after all!

![coffee cup](images/coffee-cup.jpg)

Commonly consumers pay for full price for brand new clothes and then pay 50%  to  150% more to have those garments made to fit them. The difference in the cost of On Demand Manufacturing in the US compared to Long Run Manufacturing in Asia is _tiny_ compared to the value that this industry is [leaving on the table](Leaving-Money-on-the-Table).

The majority of the Garment industry is *not* a low margin business. Outside of the bulk socks and underwear business the actual manufacturing cost is a small percentage of the Retail Price. It's like books, and the [Misunderstanding of Book Returns](Misunderstanding-Book-Returns). 

Low-margin businesses have no choice but to focus on costs. If you buy for 99 cents and sell for a dollar, a ten-percent decrease in costs is a 10 fold increase in profit. If you buy for 1 cent and sell for a dollar, a 100% decrease in costs is a 1% increase in profits.

High-margin businesses should focus on volume. If you buy for 1 cent and sell for a dollar,  a change in product that increases your costs by 10 times increases profits if it increases your sales by more than 10%.

An important means making your product high margin is Branding. Talking to many consumers - particularly ladies - and experts in the industry suggests that much of the Brand loyalty is sizing. "I always buy Brand X, because their size 14 fits me, but brand Y's size 14 does not."

If that's true, the company that makes a size that actually fits the customer - which means On Demand - inevitably at higher cost - it will be the company that appropriates the high margin, not "The Brand".

> fixme say more about this picture
![images/OnDemandCostsMore.jpeg](images/OnDemandCostsMore.jpeg)



































## On Demand is not for Everything

__On-demand is not really about moving entire production runs out of Asia to the U.S. How should we be thinking about this model?__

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






































## Introduction To The On Demand Business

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




















































## The On Demand Sectors


We visualize the on-demand business as four equal segments of a circle.  

The first quarter in the design world is the “creative” this is where the Tommy Hilfiger’s,  Ralph Lorean’s, Ann Klein’s  reside   they do the creative drawings, the pen and ink, watercolor sketches, mood boards etc. They’re the brains behind thinking differently in creating a garment in a way slightly differently  then any competitor 
The second quadrant holds the technical geniuses of the industry. They translate the creative design into into a set of instructions that can be manufactured into the garment included in the set of instructions other grading I Someone sample the order of operations etc.

The third quadrant is the best-known and that is the on-demand manufacturing Martian portion is where these instructions are sent to create one garment

The third and final quadrant is the retail Space the Amazons of the world

The reason we divided into the four quadrants it is because you can clearly see that although in each quadrant can run independently and beasts very successful on on its own but you can quickly visualize that if the information can flow from one quadrant to the next with little or no human intervention or put it went another way with just the option of human intervention you can start to see everything becomes more efficient period



#  The Solution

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


## Strategy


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





























## eco systems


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



















































































## Algorithms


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






## Tech Packs, STPs and Apps For Work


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























































































## The Digital Product

__Stranger than Fact__

Nowadays everybody knows how to do computing. Everybody knows how to click on a button with a mouse and make a window open. They understand that a window can be partially obscured if  another window is on top of it.

The problem with all this understanding and knowledge is that it is complete fiction.

There is no button to click with a mouse and a mouse can't click anything. And the window on the screen does not exist and cannot be obscured by another window that also doesn't exist.

There are just dots on the screen that are changed by a program.

These are fictions in the mind of programs. Everything in computing is fictitious. Even ones and zeros. At one time in the ancient history of computing a 0 was a hole in a punch card that hadn't been made and a one was a piece of paper that wasn't in a roll of paper tape.

These are very useful fictions. They create a world view for users who are unconcerned about and don't know about the realities that are underneath them. They are really fictions in the mind of people, deliberately placed there by cunning programmers.

We suppose the existence of a thing that is "the digital product". We have called it the STP, but now we call it an A4W (App For Work).

An A4W is the fiction that there exists a digital product. The `Part interface` is the programming mechanics that enable programmers to create that fiction.

You might be aware that you can print your document by draging it and dropping it on your printer icon. Of course your document the dragging the dropping and your printer icon are all fictions. Why can't I drag and drop my shirt on a cutter icon and have it cut by Shirt?[^bigdeal]

>sidebar[^bigdeal]: One of the answers is because it's a big deal. In traditional Manufacturing nobody cuts a shirt. they cut 10, 000 shirts. Which is a big deal.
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



















































































## Apps For Work

You might need to read [The Digital Product - Stranger than Fact](The-Digital-Product) first, or perhaps [The Big Picture](The-Production-Process-diagram).

Our technical objective is for third-party programming (which means any programmer) to be able to fill "gaps" (which means perform any part of the process) in the product design and manufacturing process, in a way that allows programming function to be "dropped into" a system as easily as adding a App to a phone. "Apps for Work" to get work done just like Apps for phones get play done.

A technical approach is first to get "data" in to "programming space". This means that a programmer can spend his efforts on doing something useful with the data, and not on locating/accessing/acquiring the data. It means that the [ROI](Economics-of-Software) on that effort can be very much greater because the data available to work on is much greater. It means that "third party programming" could be widely available in a market, rather than necessarily custom provided for a narrow circumstance; it could mean custom programming for a narrow circumstance without cost of education or programming for details of the data used. "Third Party" does not necessarily mean "another company"; it could mean "another department" or "someone who doesn't have a decade of learning a legacy or specialized data system" (i.e any new hire).

_get "data" in to "programming space"_ means getting "data" to be available a single API, which means a single program execution environment, for which we choose the JVM, because "run anywhere". That limits the programming language to languages compilable to JVM byte code, of which Java is the principle language, but there are dozens of others.

We call this API the _**[Part Interface](Chapter-x-The-Part-Interface),**_ and it means the technically precise thing called a "`Java interface`". A program that uses the Part Interface is the functional part of a App For Work. 
[An A4W file](Chapter-x-Apps-For-Work) is a file containing such a program.

The intention of the [Part Interface](Chapter-x-The-Part-Interface) is *not* to constrain the "data" that can be represented at the API. We do this using the accepted "Object" idea. (That everything can be represented as an "Object" which is really just a list of name/value pairs, whose values can be primitives, or Objects).  The Object in the Parts interface is called a Part, and it is made up of named sub-parts that are called Parts, which can be a Part, an array of Parts, or a primitive such as a string, number, or boolean.

The next problem is to get "data" (created/changed/added by "program") to flow in the next part of the process. Since we have decided that all data is available "through the one API", the "output data" must be available through the same API. We do this by an "Object Wrapper".   The data is provided to a program as a Part Object. That programmer uses that data and changes and adds to it and presents that result as a Part object.  We say the program "wraps" the input Part object (or objects) to present the output as a Part Object. Clearly this can be repeated over and over again with different programs providing successive layers of "wrapping".

Part Wrapping also solves the third problem. A program must "get control" in order to do anything. An automated work flow process means a series of programs getting control successively to work on the data.  A particular work flow process comes about because humans make decisions: someone decides that to use program A, and then program B and then program C.  Programs may also make decisions; perhaps B decides that it is really B1 then B2.  A human may make a decision for a single instance or for instances in general. For example, a human (perhaps a consumer) may choose her Dress Part ("myDress"), and then ask the Thinnerizer program to apply itself to myDress, and now myDress is thinnerised. Or The design dept may decide that Make3Dpicture (program) is always applied after FinalizeDesign (program) and before SignoffDesign (program).

Human decisions are implemented using a program (a user agent program). That program manipulates functions (classes) that work on Parts (classes). The consumer who wants her dressed thinnerized asks the agent program to perform   "new ThinnerizerWrapper(mydress) ". The design depts asks its user agent program  to perform new Signoff(new Make3Dpicture(finalized_design_part)).

btw
These programs might be rigid in what order things must be done, for two reasons.
1. It is logically impossible. For example it might be impossible to do "C" after "A" without first doing "B" because B generates information that C requires,
2. It is accidentally impossible because of implementation decisions. For example, the output of A contains all the information that C needs, but C only accepts that information in the form that B outputs it.
The intention of the Part interface is to eliminate the second case. It cannot, by definition, eliminate the first case.

Note that getting data into and out of programming, and getting control to the program, is only part of the story. 
There's how programs understand semantics. Semantics is a potentially infinite hierarchy, that is opened up with the Parts interface, but not solved. The next part of that story is [Types and Schemas](Types-and-Schemas).

And there's a largely separate, but desperately important, story on "[how the programmer gets paid](How-To-Get-Paid)". 


## Data Files, Programs, Classes, Objects

### Data files
"Inter-operation" is traditionally defined as the interchange of information in a standardized data format - for example as a "file" or as a "wire format". In many cases implementations of such inter-operation are such that humans are necessarily involved in the process. A human must ask the source program to 'export' that file, must transport to to near the target program and ask the target program to 'import'.  Sometimes its possible to "automate" this human activity, and some systems are built with that automation intrinsically (You don't ask a Web Server to export an HTML and then ask a browser to import it - but that's what happens when you browse a webpage).

Standard Data files rapidly become throttles on the communication between the two programs. Even if the two programs have a mutual understanding on the semantics of some data, they can't express it in the Standard Data File - and so something breaks. Usually the notion the Standard Data File is "Standard".

This suggests that "data files" are not the definition of the problem, they are not a necessary or essential element of a solution, and in fact they are part of the problem.

### Programs
The problem this "two programs communicating". Because that's how work gets done. I have a program A that does part of what I need done, and Program B that does some more that I need done. In the general case I want them to work an a single "thing" so I get both A and B to do their things to it. If A and B get get on and do that completely automatically that's great, because automatic programs can always be turned in to manually controlled programs, but the reverse in not true.

Note that the example of HTML files between web server and browser has evolved into program-to-program communications. Modern web application serve minimal HTML whose primary function is to hand control to a javascript program. Then the JavaScript program takes care of everything else, including dealing with vagueries and incompatibilities of browsers, servers and content.

### Classes
In Java a program is a Class, plus more classes. It might, for example, be a Class "Shirt" - that represents a shirt; most likely that Class would be a subclass of the Class SewnProduct, which might be a subclass of Class Product.

### Objects
Actually Class Shirt does not represent **a** shirt, it's represents **all possible** Shirts. To represent a particular Shirt on Object has to be instantiated. An object has it behavior defined by the Class Shirt but the facts that make it a particular shirt contained in the Object. 

So when a user works with my program A to say he wants a Green Shirt, that program A creates an Object that has class Shirt and has data that says color=Green. So when I want my program B to take over and do its thing, I want it to work on my **Green Shirt** not just any shirt or the set of all possible Shirts. It is the **Object** that needs to be communicated not (just) the Class.

In reality there's a lot more to being a Shirt than its color. More realistically there would not be a Class Shirt; there would be a Class SewnProduct and everything that makes an instance of SewnProduct be your shirt - it's color, it's patterns, it's buttons, and so forth would be values set in the Object instance.

Therefore the goal of the Part Interface is to enable direct program-to-program communication of Objects. And the goal when the two programs are separated in space and/or time is to also to communicate Objects.

Communicating objects through space and time is a little tricky ... so we intend that we provide a mechanism that does it for the programmer, with the minimum necessary complexity visible to the programmer. The objective is simple: A Part Object that has been created in one programming environment, by any means that a Part can be created, can re-appear in another program as if it had been created there. The Part is encoded into a file or a wire format, moved to the other system, and created into the original Part.




















































































## Programming System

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



















































































## Why Java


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













## The Production Process diagram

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



















































































## Canonicalization of Data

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
The term `Object` is intentionally vague. It's merit is that it can represent "anything"[^Everything]. It's the Computer Science solution to the problem that programmers must represent "anything" that exists in 
the [real world](Canonicalization-of-Data#everything-is-an-nvh), or even an imaginary world. 
If someone can conceive of "it", some programmer must represent "it" on 0's and 1's if she is to do programming on "it".

>sidebar[^Everything]:
>## Everything is an NVH
>    A Name Value Hierarchy is how everyone - programmers and normal people - describe everything. It is the semantic content of [JSON](JSON-and-the-Parts-Interface) and XML and programming Objects.
>    
> ![](images/everything-is-nvh.png)
>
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


























































































## How To Get Paid

>sidebar 
> ## tl;dr;
> We use the fact that people expect to pay for a physical products to pay for software that helped created that product.

The Internet has become the place where stuff is free.
There is an expectation that you can get everything you want without paying anything. 

This is a problem for any product  that is essentially ones and zeros and that that can be copied for nothing and distributed to everybody.

Companies that make products that are essentially ones and zeros have come up with all sorts of tricks to try and get a return on their investment.
It is more than reasonable that they can get a return on their investment but it's not reasonable that it depends on [how good a trick they have](Getting-Paid-for-Software) rather than how good their product is. 

 

## The Solution
The marketplace we are targeting creates an interesting opportunity for a merit based way of making money.

Firstly it is assumes that you will be making money not just taking money.
It's actually not difficult to make useful valuable software that is worth money the problem is appropriating some of that value so that you get a return on your investment. 

So we are referring specifically to software that _adds value_ to the design and specification of a _physical_ product. Rather like the idea of a dongle, we tie appropriation of value of software to a physical thing except that the physical thing is not only actually useful it's actually the only thing that the customer wants.

The customer doesn't want your software. The customer doesn't even want the design that you software produces.
The customer wants the dress or whatever it is that your software has helped her create.

Not only is the dress ultimately the only thing of value the customer wants, the customer actually values
it and does not expect it to be free. 
She expects to pay money for it and is willing to pay money for it.

So our way of you appropriating money for your software has these few steps:

During the course of going from the idea of a physical product to the physical manifestation any software that is involved in that process becomes part of an Audit Trail.
That software may also include in the audit Trail the identity of people who are involved in that process.
Think for example of some software that assists a creative designer to capture her creation. 
The audit Trail can maintain the fact that the creative software was used but also the fact that that particular designer contributed her expertise.

Secondly for any given piece of software we suppose the existence of some data that _isn't required_ in the purchase or customisation process but _is required_ for the physical manifestation of the product.
Such data is liable to be unique for any given piece of software
but the general example would be a visualization of a dress is different from the instructions for how to Cut & Sew the dress. 
The visualization may well be used in the retail purchasers decision process,
but the instructions are only required for the manufacturing process.
So assume that the latter are kept in a Secure Vault associated with the product that's being visualized but not accessible to the customer or anybody's sneaky software.

At some point you hope a retail customer will decide to buy a product to which your software has added value.
At that point there is a control process that takes the money and distributes it, not only to the entity that's going to manufacture the dress but also to each of the software contributors named in the process of creating the dress.

The price of the product offered at a retail platform is the sum of the price ask for by each of the contributing elements including
* the retail platform itself
* the manufacturer all the software 
* all of the operators of that software 

including both their costs and their desired profit share. 

Conceptually this could be as simple as the arithmetic sum of dollar values or of percentages of the retail price, or as complications set of rules that it's programmers are capable of coming up with.

When combined with suitable open retail platforms such as those that would allow arbitrary software to offer alterations enhancements and changes to the product, so that it can run your software and offer and improved product at an enhanced price, this puts the direct value of the software directory in front of the person who should most value it and who can decide if the value is worth what is being offered.

This strikes me as the most direct free market in software that could be made.
You show the customer what you are software did how much you want for what it did and she decides whether it's worth it. 
Your software sits right next to anybody else is software who can offer a better result or a lower price or something that the customer would prefer to have.
It doesn't guarantee you an income from your software but it gives you an opportunity to sell it, if it is worth what you are asking for.

In our view of an open system of product specifications you don't need to own an entire end-to-end product design and Manufacturing system
You can slot into the system in the same way that you could make a plugin for your favorite IDE, or an add-on for your browser, or all of those things that we have learnt come from open source and open systems.


## Open Product Licence

This is my pseudo-legalistic brain dump on what should be in the Open Product License (“OPL”). 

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

3. YOU MUST honor the terms and limitations imposed by, and expressed within, Attributions of A4Ws you or your tool use (modify, etc).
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

[tl;dr; you get benefit from people providing A4Ws, sso you should allow people to get benefit from the A4Ws you create and/or your modifications ]

10. This should apply regardless of whether therefore exist any mechanism to prevent, or police, breach, or whether mechanisms that exist are “effective”.

	[tl;dr; it is not legal do illegal stuff just because we can't stop you ]

11. You MUST not (nor may any tool you make) circumvent or attempt to circumvent any mechanisms that protect the integrity of Attributions.

	[tl;dr; you cant break our locks, or help people break our locks (even if they are breakable) ]




















































































## How to write Software To Design Clothes in 3D


[IMHO The Industry Garment designs clothes the Wrong Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way).

The state of the art for designing in 3D is
1. Design it in 2D
2. Add the [Construction Information](Construction-Information) - that some one "just knows", because the 3D software doesn't "just know", and it is not in the 2D patterns. It has to be added by humans.
3. Draw it in 3D
4. Throw the construction information away and have someone in manufacturing, who "just knows", recreate it.

If you don't like the result, go back to #1, _rinse and repeat_.

Show a millenial a 3D picture of a dress, that she's wants to be a bit shorter, and she will stick her finger on the screen at hem, swipe her finger up and wonder why the hem doesn't move with her finger.

It should. Obviously.

* Poke the side and make it tighter.
* Pull the side and make it looser.
* Pull the neck line and make it sluttier.

Why is this impossible?
It isn't!

The reasons given for why it is not done are:
1. It is impossibly complicated to deduce the altered 2D patterns from the altered 3D shape.
2. It takes too much computer power to re-render the 3D shape in real-time.

That's not how computers work. 
It is analogous to saying that we can't do WYSIWYG editing of documents (making change directly to the image of a document with all it's fancy fonts, kerning, and other visual effects), because we cant figure out how to turn the user's movement of some pixels into the changes in the source document.
And that we can't re-render the document with all it's fancy fonts, kerning, and visual effects at the speed that the user moves those pixels.

Those facts are true, but we can do WYSIWYG editing of documents.

The reason we can do it is that actions of the user do not move pixels. Actually they do not anything at all except send signals to software conveying the fact that user swiped her finger or moved the mouse (not thing on the screen, the thing in her hand). After that it is up to the software decide what that means.

The software does not change the pixels and try to figure what that move implies to the document. It changes the document and then re-renders it to find how the change to the document changes the pixels.

And it cheats. 
Humans are easily fooled. 
It only re-renders the pixels you can see, or even just the pixels you are focused on. 
And if all else fails, it changes what it renders to be something that it can render fast enough. 

The software can catch up on the rest of the rendering while the human is looking at something else.

You might ask "how does the programming know that the changes made to the 2D version of the dress are the changes that the user intended?"
The answer is: it doesn't.

The analogous question is how does the programming know that the users movement of the mouse (the thing in her hand) moves (with great precision) the thing on the screen the amount she intended. It doesn't. It just moves it a bit. If is not the amount she intended then she move it again, slower or faster, or in a different direction. 
All of the precision is in the hand-eye coordination. 
The mouse hardware isn't very precise at all. 


The computer will train the human to feed it what it wants, and long as it doesn't make the relationship between what the human does and what effect is too complicated for humans.
What really helps though is predictability, which comes down repeatability. 
The same action gets the same result. 
Similar actions get similar results.

So, dear Programmer Reader, go do that for a dress, or rather a garment, or rather any `Part` that has 2D  pieces and Construction Information. Make your Billion dollars.

Which get us to [How to fix the Construction Information Problem](How-to-fix-the-Construction-Information-Problem).






















## Construction Information


## Making Clothes for Programmers[^Shortening]

>sidebar[^Shortening]:(Shortening sentences - like tweeting - is dangerous: I mean "Here is information for programmers about making clothes".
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


## How to fix the Construction Information Problem

I am going to solve this problem in the way that mathematicians solve problems:

```
Assume the problem is solved
```

For programmers, this is actually how you write recursive solutions to problems.[^Trivial]
>sidebar[^Trivial]: 
>### Trivial example of solving a problem by assuming that you have solved it.
>How to write a function F(n) to calculate N factorial.
>1. _Assume that I have function F(n) to calculate N factorial_.
>2. How can I use that? I can calculate N factorial as N*F(N-1).
>3. Ergo: my function is  F(int N){return N*(N-1);}
>4. Now the edge cases: how do I get started and how do I stop. In this case starting is not a problem, but stopping is.
>5. F(int N){return if(N<=1) return 1; else return N*(N-1);}
>6. job done.


For those who think this a joke, it isn't. In math it is "proof by induction", but in real life it's a useful thinking technique for solving some problems. You imagine a world in which your problem is solved, and ask what it looks like. The things you see in that world are the things you have to make true to solve your problem.

So, suppose the problem is solved. Every garment specification contains not only the 2D geometry of the pieces but also the construction information. So it can be drawn in 3D or made into a garment without any additional information - without any human intervention.

And when the design is changed, the construction information is maintained, or it may be changed too.
How to do that is work for you programmers but it looks pretty straightforward.

* Changing the size of a piece does not change the construction information. If I need to sew side A1 of piece A to side B1 of piece B, then I'm still going to need to do it if I make piece A smaller. But that side A1 and side B1 have to be the same length, so the programming can also know that size B1 needs to be smaller and so piece B needs to smaller.
    * Yes, Ms. Designer Reader, I understand that there are exceptions to these rules. For example, sometimes side A1 is not the same length as side B1. Perhaps several pieces are to be sewn to piece A along side A1, and B is just one of them. But that fact is already in the Construction Information, so the programming knows and can deal with it. 
You might ask how did it get there. The answer is: we assumed we solved that problem.

The harder cases are where the construction information has to be changed.
This would be when the designer decides to make non-sizing change to the design.

* Suppose she wants to make a slit, or a dart, or a gather. Probably by picking an icon and dragging to the place she wants it on the dress.
So the program adds the construction information for the slit, dart or gather into the construction information for the dress, because the slit, dart or gather came with construction information.

* Suppose she wants to add a collar, or a belt, or a jacket. Not by adding individual pieces, but by picking them out of a library. They come with construction information too.

* Suppose she want to add a new feature to the design.
Let's suppose she's the inventor of the Princess Seam, which is, basically, a wiggly line cut in the otherwise flat front of a dress.
She uses the GUI to draw the wiggly line which informs the software that the flat piece is now cut into two pieces, and from which the software knows (or at least assumes as the default case) should be sewn back together. (i.e. it knows the new construction information). The designer pulls and pushes the wiggly line to draw the cloth into the body with concave curves and rounded with convex curves until she likes the appearance of the result.
The construction rule that the two pieces should be sewn back together along the new wiggly lines remains intact and correct.
* And exception cases would be provided by the human. I have made a cut in a piece, and I want the edges hemmed rather than (the default) sewn back together. I have now invented the slit. (An object that others might add to their design - construction information and all). 


My assertion here is that given the construction information for garment is in the garment specification (in the `Part`), smart editing software should not have any great difficulty maintaining that the "invariant" that construction information is in the in the `Part`.

So now the edge cases. Starting and Stopping.

Stopping isn't a problem. When the dress looks the way the designed wants it to look, and On Demand Factory will make the dress that looks like that. It has, by assumption, all the information it needs.

The problem is starting. [How do we get the egg into the chicken?](Getting-Started-with-Construction-Information)


















## Getting Started with Construction Information

Having [solved the Construction Information problem](How-to-fix-the-Construction-Information-Problem) we are left with "how to get started".

Programmers will recognize this as the bootstrap problem.

Non-programmers may wonder why programmers are obsessed with boots. What do you "reboot" a computer. When did you boot it in the first place? 

The "boot" is a shortening of "bootstrap", and that comes from the expression "picking oneself up with your bootstraps". 
Raising yourself into the air by pulling on your feet. It does not work. It can't be done.

That's the bootstrap problem. Computers read zero and ones to tell it what to do, such as read some bytes from a disk.
Examples the bytes it might read and the ones and zeros that tell it what to do, such as read some bytes from disk.

But how do we get the egg into the chicken?
The answer is you use a small, simple, egg and you stuff it in by hand.

Small and simple egg for a PC is 256 bytes called the "Boot Sector", 
that hardware is built to read, and then execute, without being told too. 
Actually that's not true any more, the Hardware contains a rather complicated egg, called BIOS, that goes through its own bootstrap process, and then reads whichever "boot sector" it wants, sometimes not the one you wanted.

## Bootstrapping the Construction Information

1. Imagine a simple dress, perhaps the mother of all dresses, meaning the one from which all varieties of dress can be derived, or perhaps there are a few types of dresses that are different enough so that one cannot not be derived from another.

2. A human, who "just knows" spends time telling  3D drawing software (such as Human Solution's Vidya, Gerber 3D, Browzwear, Morgana Technica's 3Dress, and others) the construction information for that mother of all dresses, or each of the few types of dress. 

3. All 3D software packages have a way to do this, because it is an essential part of getting the information necessary to draw the 2D patterns in 3D, and it is not in the 2D patterns.

4. Instead of losing that information, or keeping it in an inaccessible datastore, that information is stored in the `Part` in a canonical form, in an agreed schema, so that it is now available to any software the needs it.

Now we have the egg in the chicken, at least for a few chicken.

We also have software (the extension to Human Solution's Vidya, Gerber 3D, Browzwear, Morgana Technica's 3Dress, and others) that creates this information.

A designer who uses one of those programs will, whether it is her goal or not, create more garments with Construction Information.

When a designer creates a brand new design from scratch, she has the option of starting with a garment (may be the Mother Dress, or ones derived from it, or ones derived from those, etc) that already has a ton of the hard done for her.

Ofcourse, in real life, noone ever creates something from scratch. 
Kirby asked [Nicole](Nicole-Woodis) to create a design he had in is mind for Lab Coat "from scratch",
She showed him a few pictures because mind reading is difficult, and he picked out the front he liked, and the waistline he liked and a belt.
So she pulled together the patterns, and the sections for patterns, of the garments in the pictures,
and created Kirby's Lab Coat, "from Scratch". 
That's how real life works.


And so we can bootstrap "Construction Information" into all garments.

**Attention Programmers who wish to make a buck:**
There's one more trick.

The construction information isn't that complicated.
Much of it can be deduced by simple algorithms.
Most of the human work done in providing the construction information to the 3D software is mind numbingly obvious.

Most - but not all. 

But given that we have 3D software package that accepts Parts with construction information and that draws the garment using that information, you could write an algorithm that calculates the construction information, feeds it to the 3D program, allows the human to see it, see that the algorithm got it 95% right, and she can fix the other 5%. 
You don't have to write a GUI - just the algorithms and you would have have dozen programs you would work with, and hundreds of thousands of 2D patterns to feed on.

And when you have done that, you have leg up on writing the [billion dollar app](The-Billion-Dollar-App).


## Benefits to The Supply Chain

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































#  The Project

The solution wont make itself. Its needs  this project to get it done. It is a challenging project [but we might succeed](Why-we-Might-Succeed).

At its core it depends on the [network effect](Network-Effect), and in particular the benefits that algorithm providers can bring to the product Brands who are the data providers and data consumers. Having [Early Adopters](Early-Adopters) make data available for algorithm writers to experiment with to develop successful algorithms and to prove them, is the best way for data providers and consumers to have better products, which creates a [Feedback Loop](The-Feedback-Loop).


>sidebar![the project](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSLHGBVr0gv_-ZJLUvbhFITMI6NMZ4rIHddVIEgISTfIeCCZ7lyPw)


































































## Network Effect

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









## Early Adopters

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












































## The Feedback Loop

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





















































































## Priming The Pump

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



















































































## Breaking the Chain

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









































## Why we Might Succeed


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



























































#  Apps For Work in the Garment Industry

> Specifics about the factory

> FIXME: replace this with a prose paragraph summarizing the chapter, with quick-links for the reader-in-a-hurry








































































## The Garment Industry

> fixme. this is the outline only. Kirby has the lead. 

## Apps For Work in the Garment Industry – what is does for everyone
 (ie what it does for you) “a case study for a specific industry”
[especially point out “opportunities for new money making”]

* Why understanding the interactions between each sector is important 
* Understanding each sector
* Designer/Brand  Basics
* Product Development
* On-Demand Manufacturing Basics
* Retail Basics
* Apps for work Basics
* Historical issues brought forward…just faster!
* Understanding the players [highlight players who are onboard with us]
* Large Brands
* Medium Brands
* Small Brands
* Independent  Designers
* Design Schools
* Software
* Sewing Equipment
* Singer Pfaff Viking Husqvarna
* Sewbots
* Cutters
* The issues young designers face
* PaaT
* PaaT’s role and why it is critical
* What Paat Does
* Why open source is critical
* [open source vs open systems vs open data, vs proprietary vs profit vs open programming community]
* OnPoint Manufacturing 
*          RBT technology
* Mana Corporation
* The Apparel Retail market
* Retail (B&M)
* Online
*  moving the ‘selling of value’ to the Retail customer
*   a more vibrant market in designs, fabric, buttons, software, avatars, advice

* Manufacturing in the On Demand Business
*     Bot bidding, JIT fabric, JIT buttons, capacity utilization optimization

* What is coming down the pipe – what is?
* Avatar production
* Body Scanning
* High End  Scanners
* Fitness Scanners
* Home Scanners
* Handheld Scanners
* Virtual Scanners
*              Algorithms
* Sizing Problem
* 	size fiasco
* 	Understanding Fit and ease



















































































## The Role Of 3D

Humans are 3D objects. I assume there is no argument. 
The whole point of the garment industry is to create the 3D objects out of 2D objects, that somewhat cover up a 3D human object, with the appearance being one of the key success criteria.

Cars and Houses are 3D objects. The design of Cars and Houses using the their 3D representation is old hat. It has been done for decades.

The design of garments using their 3D representation is considered leading edge in the garment industry. Why?

It's not for the want of trying. There many companies offering software and websites that do it. One could question they permit "design in 3D" or just "view in 3D". There is more hype than reality about "customization".

But that is not that problem. [Designing in 3D isn't rocket science.](How-to-write-Software-To-Design-Clothes-in-3D)

These are algorithms. They are finding traction difficult, because they are starving for input and that lack consumers for their output. 
In a world that has hundreds of thousands of clothes patterns

> fixme LINK TO/FROM CSS McCalls Simplicity?????

, they are starving for input because those patterns aren't accessible - and they don't contain enough information (but they [can](How-to-fix-the-Construction-Information-Problem)).
And what's the point of personalizing a garment design in a world that has only long run manufacturing, and no On Demand Manufacturing?










## Virtual Scanners


A very simple definition of a virtual scanner is a computer program that takes minimal input such as age, height, weight from an Iris Project participant and compares it to a data base of thousands of previously scanned subjects.  It choses the closest match and returns those measurements from the data base subject to be used to compare and chose the closest pattern that would fit the participant.

Obviously the better the data base the better the results - to a point. 

Customer input is the other factor and it becomes a balance between accuracy and convenience.  Measuring a human body with a tape measure seems simple enough but in reality even the best tailors have difficulty and most measurements are fraught with errors. Therefore limiting customer input is critically important.

**The ultimate for an online retailer is for the customer to put in the least number of inputs and get the highest possible accuracy rate back. Make it as frictionless as possible.**

The Iris Report included two virtual scanners, the main one that was the basis for the report is from Human Solutions.  Human Solutions is a well established company in the Fashion world with a long history of working with and developing scanners and design software.

The second virtual scanner was from Perfect Fit a new company to the fashion world but a division of CFDRC.  They are a well respected scientific company doing research for the US military by studying certain effects on the human body. They have an extensive background on using and studying avatars.



## Potential Factory Apps


> fixme. change laundry list into whole sentences, with explanations. Kirby

Factory – 
* Production Planning
* Order Scheduling
* Outsourcing design/tech design work – app to post services needed to:
* Order/Product Lifecyle Management
* Inventory - WMS
* Human Capital Management
	* For both internal and partners
	* Time and attendance tracking
	* Company announcements
	* Org Chart
	* Professional development/Tutorials
	* ER -Escalation Report on factory, production, quality issues
* Quality Assurance/Accountability App
* Product/production throughput app – reporting through mobile dashboards
* Workforce Productivity
* Reports app (Sales, Opportunities, pipeline, forecasts, Iris participants, Products behind schedule, issue escalation management etc.)
* Customer Relationship Management
	* Ex. Instead of a static solution like Excel, why not a cloud-based app that can track customer name, information, preference, fit, personal STP, with marketing info and contact info, birthday, likes/dislikes, social media presence settings, real time uploaded from any device, anywhere – on the runway, in a fitting room, at a store, etc.
* Financial apps-
	* AR/AP
	* Invoicing – outstanding, paid, etc.
	* Inventories – ATS – Available to Sell
* Augmented Reality (order of operations, sewing instructions) app, should we really be writing and creating this?














































## Potential Industry Apps

> fixme. change laundry list into whole sentences, with explanations. Kirby

Industry – 
* Marketplace/Maker’s Space App (posting for trends, styles, news, how to’s, intel, what else?  Is this what Eloise, or whatever, should be?)
* Color - Pantone Color Finder
* Design inspiration (leveraging existing content, i.e. CSS craft vertical/patterns)
	* Fabric swatches
	* Mood Boards
	* Merchandising
	* Print, Graphics directory
* Design to cost app (i.e. real time insight into product variations while someone is designing a product – i.e. if I changed to this thread on this skirt what would happen to my BOM, delivery, fit, etc.)
* Forecasting and delivery app – also called ATP in EDI and eCommerce world
* Production and manufacturing outsourcing and availability – marketplace for both the brand/designer and production partner/manufacturer to post, see and bid on available need in the marketplace
* Logistics apps – production timeline and periodic status checks alerting brand/designer and consumer – tied in with manufacturing or production partners
* DTG printing apps – facilitating this burgeoning technology – perhaps a portal, allowing people to design and create on an app, see virtual representation, and ‘send to printer/manufacturer’
* Marketing Apps
* Fitting application
	* Either through entering personal measurements and a correlation engine to aggregated data measurements or, through a piece of HW to produce an avatar or VBR (Virtual Body Representation) to be used downstream in the personalization of a product
	* Create ‘my body’
	* Create a product fit to me
	* What else?
* File conversion app index
	* Enable multiple proprietary data sources to be exported and imported and/or linked or connected with 100% data integrity in either an upstream or downstream manner in the concept to commercialization of a product
* Sourcing App
	* What is ATS, ATP, delivery/manufacturing quotes, etc.
* Sustainability App
* Living wage/Fair Labor
	* Links to social sites for recognition and promotion of company culture and change of this industry’s worst practices – causal marketing benefits galore
* Security apps
* Gateway posting apps (Post to AMZ, Target, Pinterest, Instagram, etc. etc.)
* Virtual ‘try on’ apps
* Sketching/Drawing apps (Wacom, Microsoft)
* 3D Design App
* Zapier for the FAF world
* MDM (Master Data Management) apps – plug in’s to more specific and acute tools within specific categories and segments
* All should be Desktop, Mobile & Web apps – 














































## The choice challenge

Choice is a two edged sword.

It is Supermarket folklore that a consumer who sees only iceberg lettuce will not buy lettuce.

Presented with many choices of Lettuce the same consumer will happily buy the iceberg.

The consumer is not happy with hopson's choice.

It is marketing folklore that you should always offer a small, medium, and large, even though that most people will buy medium. The purpose of small and large is not for people to buy it. It is for making people comfortable buying medium. They feel that small is being cheap and scrimpy, and large is extravagant. They are comfortable. And of course the product and the prices have been designed that way because people are easy to manipulate. No matter what the price and value for money for medium is, the price of small and the price of large is designed to make you feel good about the price of medium.

The On-Demand Market will by its very nature generate vastly more choices. Choices can induce analysis paralysis. It is a problem facing Amazon. It will be worse for On Demand.

The first thing we humans look for in complex choices is a taxonomy. We categorize things. 

Early website search engines were human curated categorisation of websites. Here are a thousand, no a million, no maybe a billion web pages. How do I find the one I want? I look up the category that I want and the subcategory and so forth.

The intrinsic problem of categorization is that 
1. It's supposes to say the existence of a taxonomy.
2. it supposes that the consumer knows where with in the taxonomy to find the thing that they're looking for.

These forms of search engines were wiped out by Google. Just type something about what you're looking for and Google will take care of finding it.

The most striking conclusion to draw from that is that regardless of the technology used to assist making the choice, you can make a _business worth hundreds of billions of dollars_ by finding one. 

That's what it is like that in the on-demand world the chaotic Marketplace that generates will self-organize and that somebody's going to make a lot of money out of making apps for work that help people choose among the best choices.



Just like websites, the on-demand garment industry will make products hard to categorize. It's very easy to start the categorization. The garmentis definitely either for a man or a woman. Or maybe it's unisex. Or for a dog. Or a baby. 

And it can be definitely categorized by technical things. It's sleepwear. It's a gown. What do find the thing I'm looking for? Under women >> sleepwear >> gown. Or maybe it's gown >> sleepwear >> women. I am sure you have an absolute preference. The problem is: Does everybody else have the same preference?

And you can categorize the dress by whether it says "shift dress" or a "princess seam dress". Not only does this present the problem of the customer knowing where it fits in the taxonomy, it also requires them to know what a 'shift dress' and a 'princess seam' means.

And even you can get a known and acceptable taxonomy, what is the criteria that the customer is choosing between? 
If GUI helps her choose between all the colors of 'shift dresses', it doesn't help if the color was the first criteria (because the wedding/school/uniform says it says to be red) and is choosing between a Shift Dress and  a Princess Seam dress, that are on remote leaves of your categorization.

The Garment industry has one factor that maybe a great way out of this. 
Many garments are chosen by what they look like. 
In fact what they look like, particularly what they look like on the person who's going to wear them, is commonly the defining characteristic of the Preferred Choice.

This creates a wonderful opportunity for the machine learning app for work. Show handful of garments presented as they look on the consumer, and allow her to indicate which ones are Little chooser to the one she wants and/or which ones she doesn't like. 

Then present a different set of choices, that are more likely to be to be chosen. Repeat until the consumer buys something.

The advantage of this mechanism that it does not rely on categorisation. Whether or not the set of all possible choices can be categorized becomes larger but your relevant.

This app for work probably breaks down into several apps for work. 

The core smarts might be the decision engine that produces the choices based on the previous choices of that consumer. This would probably be the back-end app for work, that could be used with many different front ends.

Core component of the front end is the mechanism to present any given garment has it would appear on the consumer. That is to say customize to the consumers Avatar and presented with whatever interactivity or other smarts someone might invent.

Front ends would focus on the user experience for making choices. Perhaps it is Tinder-like swiping left and right. Maybe it's point-and-click. Most likely it is a human interaction mechanism yet to be invented.

And perhaps further back in the back end there is the entire internet of possibilities for garments that might be offered, or variations or customizations all of them such as fabric Library, or component Library four buttons or zippers or belts or collars, or Pockets or add ons to garments that have yet to be invented.


#  The OnPointManufacturing Factory

> Specifics about the factory

> FIXME: replace this with a prose paragraph summarizing the chapter, with quick-links for the reader-in-a-hurry








































































## On Demand Manufacturing Factory

The idea of an On-demand Manufacturing Factory is that takes in digital Specifications of product that needs to be manufactured and the factory manufactures it. It is clearly an job for automation but it is not necessarily automated or completely automated (see [Levels of Automation](Levels-of-Automation)) , but the absolute requirement is that it be possible to automate everything which means that specifications must be computer processable and provide directly or indirectly (i.e. by inclusion or reference) everything that needed to make the product.

The digital specification is a fully resolved A4W file (or the equivalent Part). Fully resolved means that all choices have been made. At one time the A4W may have said that it can made in Small, Medium or Large, in Red, White or Blue. The fully resolved A4W would say, for example, "Large", "Blue".

The manufacturing process is (or, at least can be) the same as a traditional manufacturing process. In the case of sewn garments, you take some cloth, cut it into pieces and sew the back together again.

On-Demand manufacturing differs form the traditional "Long Run" manufacturing because the quantity of garments made for each A4W is of the order of 1. (There's nothing preventing an A4W saying "quantity 100,000", but that's means it's not on-demand manufacturing; it's long run manufacturing, automated).

On-Demand manufacturing is not 1-Off manufacturing; It is 100,000 "1-offs". It differs from long run manufacturing not because of the volume, but because almost every item it makes is different.

fixme: so optimization is different
fixme: [On-Demand Pipeline Math](On--Demand-Pipeline-Math)























































































## The RBT System

## RBT (Recirculating Backbone Technology) System and Theory


At first glance RBT is a simple a transport system taking a garment from the cutters to each sewing operation and then directly to shipping.  But like many items that appear to be simple it is not. The algorithms that control the system are complex and the complexity is growing.

In this section we will examine the other aspects of the RBT system including efficiency, adding value, optimization specialization, load leveling, worker psychology, training and of course, where it is going in the future. 

There are several parts to the RBT system, 
1)  the ingestion – (we will come back to the problems cause by separating this out as a starting place).
2) the upper brain 
3) the backbones 
4) the ribs 
5) the operation stations 
6) the return backbones 
7) the lower brain 
8) the ramp to the upper brain 
9) the packing loop 
10) the useless connection*
11) the packing spur 
12) the packing station.  (we will come back to the problems cause by separating this out as an ending point.

Let’s get into the theory of the RBT.   The first and foremost important part is the “in-line” efficiency.  Almost everyone is aware that Henry Ford is attributed with developing the in-line system for its efficiency.  An in-line system is where a product flows from one station to the next station in sequence to maximize productivity and minimize waste and time between operations.  Nothing has been developed the matches the in-line system for efficiency. However, the biggest issue with the in-line system is the time it takes to change over to a new product. It can range into weeks and months in the automotive industry. 

Our RBT system has changed all that – we have the ability to get all of the benefits from “in-line” productivity but we can reconfigure the line every 1.5 seconds. It can and we do change over the line every second and a half all day long.   This continuous change over allows for many advantages.  The first advantage is the incredible diversity of products that can be run on the RBT.  This diversity also allows us to add value by giving each customer exactly what they want without disrupting the inline manufacturing and efficiency benefits.  This creation of value is incredibly important part of the on-demand and RBT System, “getting the customer exactly what they want when they want it.”

 
### Learning & Training
It is critically important that a company using the RBT system can get sewers up to speed quickly.  By separating each operation into a simple function it becomes faster and easier to train a new operator on that particular operation. Our goal at some point is to try and break down each operation so the new sewer could be trained to do the highest quality work in hours and not days. From there it would be up to the individual associate to decide whether they wanted to keep learning or specialize in just that operation. We do believe in the ranking system we’re each operator is placed in the category of learning, Bronze, Silver, Gold, Master.  Although that sounds quite simple it’s not because there are other factors that we have to weigh into the ranking.
The VIS system ( Visual Instruction System ).  At each sewing station there is a 22 inch touch screen monitor that allows the sewer the ability to get further instructions or call for help. When the tote arrives and is scanned in,  up pops on the screen a video of the two parts of cloth fabric that must be sewn together.  It gives them instructions on the type of stitch and hints and additional notes.  There’ll be a picture of the completed garment with highlighted outlines of the parts they’re working on,  there’ll be all the time information necessary, such as how much time has been allotted to sew  this operation,  it will tell them the best time they’ve ever taken,  the best time anyone has ever taken,  the best recorded time and the value of the operation in terms of standard dress functions.  In other words all the information they would ever need to complete the job.
optimization of cutting sewing shipping Future versions

>fixme …Dave – I think we should only say we are working on a completely different and new generation of machines.

### How does RBT work?
Let’s start with the cutting system.  Multiple cutters cut fabric into individual pieces by a robotic arm and are on a long flat table. These pieces are identified using a laser system  and put into yellow totes.  Each tote has a bar code license plate on either end that correspond with the individual job.  There is never more than one garment in each tote although there could be several totes for one garment.  Once the product is cut it is put onto the ingestion track of the RBT system. It now begins its journey through the system. It enters the RBT upper brain and continues down the raceway until it reaches a barcode reader.

At the bar code reader there is a query of the tote by the system.  It all happens in the blink of an eye. The RBT  system asks what the tote needs.  It responds by saying it needs a single needle sewer.  RBT responds to that with “we have 17 single needle sewers operating today what color thread do you need?”  The tote replies I need white thread.  RBT replies to that with we have five of the 17 single needles on white thread… what operation do you need performed?  At that point the tote replies. “I need the left sleeve of the Vera Leone wedding gown sewn to the body meaning I need a gold level sewer or above)  at that point the RBT replies that of the 17 single needles operating today five are on white thread and three are qualified”.  The tote askes what sewer will get me through the line fastest?”   to which the RBT will reply sewer at station 321 has the least amount of working front of her I will send you there. That whole exchange takes a blink of an eye.

The tote proceeds on the system to station 321 which is the third backbone the second set of ribs and station #1.   Once at station 321 the sewer will take that tote, sew the sleeve onto the dress and put the tote on the lower portion of the backbone so can recirculate back to the brain. 
At this point the tote will enter the lower brain until it reaches a ramp that will take it back to the upper brain and rejoin the rest the totes back to the barcode reader. The tote will continue to go around the brain until all the operations are completed.

Once the job has been finished and all the operations performed it will proceed to the packing Loop and then the packing spur and then straight into the packing system that will send it UPS, USPS or FedEx directly to the customer.








































## Levels of Automation



The principle innovative automation is [The RBT System](The-RBT-System) which automates the work-in-progress material movement. We have, of course, automated cutting of cloth cutting, and we have data handling and control systems that are  integrate the manufacturing operation under a single manufacturing supervision program that automate the control process far more than any other factory we know of. 

The OPM factory is not completely automated.
There are several areas which have no automated, and distinct reasons whyp  not:

1. [Picking](The-Picking-Problem) is the most obvious opportunity for automation with robotics. It is currently performed by a computer guided human, where the computer controls the display of Laser or a projector to tell the human exactly what to do. We have all of the information necessary to control a robot doing that action, and it does not require a sophisticated - with AI or Vision system - robot to do it. It merely requires a arm to go to specified X,Y coordinate, with a hand that picks up a piece of cloth, carry it to another specified X,Y and release it. We have not found a robot arm and hand that does the job we want. The problem with arms is reach. They cant get to all the X,Y's we need without getting in the way of other equipment. And problem with the hand is the need to pick up cloth, with damaging it, with 100% reliability, and a tolerance to imprecision that is the opposite to typical rootic arm requirements. BUt it is just a matter of time before this will happen.

2. Sewing. The quality of a seam produced by human seamstress outclasses the quality of seams produced without humans, and we expect this to be true for the foreseeable future (which isn't _necessarily_ that long). We see that Quality Assurance will require a human for even longer.

3. Packing and Shipping.  We do [order consolidation](Order-Consolidation) completely automatically. When an order of several garments arrives at the final packing and shipping station is is in a series of totes, that contain the order, the whole order, and nothing but that order, not matter how separated in time and space the constituent garments, or the parts of the garments, have been. However We look at leaders like Amazon and observe that while they automate materials movement, they use humans, not only to do order consolidation, but, like us, to pack and ship the end product. We don't know how to do that part with robots either!







































## On Demand Pipeline Buffers

On linear pipeline it is only possible (or at least only practical) to have buffers _between_ operations. The output from operation b can be stored in a buffer that is the input queue for operation c. In the RBT system it is practical, (and may be cheaper) to have a buffer that is shared by all operations. The Recirculator can "hold on to" a work item in its buffer until it is ready to be sent to an operation.

The advantage of a dedicated input queue for an operator is
1. No matter what happens to the rest of the system there is work available for that operator to do, at least until the queue is depleted.

1. The visible presence of a backlog of work is thought to be motivating for human operators.

1. In the case of a conveyor implementation, the hardware to make a physical queue is an unpowered passive dead-end section of conveyor, which is cheaper than an active powered section of conveyor.

The disadvantage of a dedicated input queue are

1. The production total TAT is increase by a factor equal to the average queue length. If the average queue length is 4 (say a 5 capacity queue aggressively replenished), then the total turn round for the manufacture of an item is 5 times what it would be without the queues. 80% of the end-to-end time would be spent waiting in a queue. If the average length is only a little over zero (by replenishing the queue just-in-time) most of the end-to-end manufacturing time would be actually manufacturing the item. Whether the increases TAT is important depends on the business model of the Factory. It always implies an increase in WIP (and therefore working capital). In the most complicated case, TAT made only matter at certain times. For example if the customer commitment is to ship the product in today's (only) Fedex pickup, and increased TAT only matters if increases the TAT of item beyond the Fedex. This can be managed by the system intentionally depleting input queues (and therefore decreasing TAT) as the shipping deadline approaches.

1. An operator who is motivated to work harder by a visible backlog of input does not increase the production of the factory; it increases the backlog of the next operation. Only if every operator works faster does the production of the factory increases. A more directly relevant visible motivating fact would be the operators output queue. An operator whose output queue is empty is potentially actually slowing down the total production. While a visibly full output queue would correctly indicate  that operator could take a bathroom break or help out an overloaded colleague without impacting the production of the factory.

1. Using a physically unchangeable fact to communicate a message is extreming high risk. If the operator interprets a full input queue as meaning job security and permission to slack off, there nothing you can do about changing the message. If an operator sees a near empty input queue as a premonition of a lack off, there's nothing you can do about the message. Messages should be communicated by a communication that can be changed, not by the potentially misleading or misunderstood interpretation of a physical attribute. For example if the system intentionally depletes input queues as the shipping deadline approaches, and the operators interprets the reduced input queue _as intended_ then they will slow down precisely at the time the business requires them to speed up. (Note that if you intending that a full input means "speed up", then you are *intending* that a non-full queue means "slow down".)


1. The downside of the cheap physical implementation of the input queue is that a decision to send work to that queue is a irreversible commitment. If the machine breaks or gets overloaded, or the operator takes a bathroom break, the system can re-route the work to what has become a better routing decision.

There is more compelling case of a dedicated output queue than a dedicated input queue.

1. It accurately signals the operator a need to produce,
2. If the release from the queue is controlled by the system it is as good a place as any to buffer work for which there is no immediately available destination, and the system could choose to release totes that it did not yet need in order to release ones that it did need. (Assuming it had somewhere else to store that them).

However on the whole conveyor belt dead-ends and dead-beginnings are regretted. In the case just described, there is a potential deadlock if the system has nowhere left to store the "not needed" totes, except in the queue that they are in, but it can't release them because it can't get them back into the "output queue".


The advantages of a shared buffer are:

1. If the structure of the system is such that a work item cannot be removed from an operator input queue, then the recirculator defers the decision of which operator to send the work to as late as possible, for example, to balance work load between two equivalent operators.

2. The whole buffer is shared all operators. This means the entire buffer can be consumed by the backlog for one operation. 
In the absence of visibility that's a problem, but the system knows that fact and needs to make it visible so that the backlog can be addressed. If it is not then it is diagnosed by [pleas for more totes](Pleas-for-more-totes). It means that the production system has a greater tolerance for deviations from the average, although it does not create an exemption from the [laws of pipelines](On--Demand-Pipeline-Math).

The physical implementation of buffer using conveyor system leaves much to be desired. Conveyors are very constraining. They are serial access devices - the order you get the item back is determined by the order you put them in. We use a loop as a buffer, and we use intersecting loops a sorting device. A random access WIP storage device would be much more flexible. [See AutoTotes](Chapter-x-Autototes).



















































































## On  Demand Pipeline Math

A manufacturing production line is a pipe: a series of operations done in a particular order.

>fixme draw diagrams

 a>b>c>d>e  _(fixme: draw nicely)_

In long run manufacturing the production line is set up at the beginning of a long run

for long run #1

 a>b>c>d>e _(fixme: draw nicely)_

for long run#2, the operations are re-arranged: customizing and/or omitting or/and changing the order of operations.

  a>D>b>e _(fixme: draw nicely)_

In On-Demand manufacturing the "design run length" is one. The rearrangement happens between each unit manufactured, so it is not practical to physically re-arrange the operations. Instead we have a physical topology equivalent to 

 
![pipeline](images/OnDemandOperations.png)

where is the Recirculator R  is able to route work to an Operator/Operation. This means that the production line as seen by any work item may be different for each succession item, without any actual physical changes to the production line.

btw, It is tempting the believe that you know in advance the beginning and ending on the production line. eg. garments start at Cutting, may be going to "Parts" first, and then go into the variable production system and finish with Quality Assurance and then at Shipping. You would be more  90% right, which in an automated system is the same as being 100%. Routing back to sewing and to cutting happens in exceptional situations. Exceptional situations happen every day.

A production pipeline is a fragile engine. It requires each part of the pipeline to work at the nice speed. No work at an operation can be performed until the previous work has done.

It's nice to believe that if one operator works faster the production line would produce more. It is not true. But the reverse is true: if one operator slows down the entire production slows down. The production line works at the speed of teh slowest operation: the bottleneck. Relieving the bottleneck by adding capacity for that operation increases teh production. Adding capacity any where else has no effect on production and is a waste of resources. Of course relieving a bottleneck just moves the bottleneck to another part of the pipeline. The ideal pipeline has both no bottleneck and bottlenecks everywhere - it is "balanced". (Which gets back to if one operation slows down everything slows down).

Operations have buffers. A stock of work ready to do - the output from the previous operation. 
[The Recirculator also has a buffer, which is effectively shared between all operations.](On-Demand-Pipeline-Buffers)

It is tempting to believe that these buffers and the branches and alternatives created by the Recirculator exempt the production line from the laws of pipelines. They do not. But they make them more complicated.

A linear pipeline without buffers obeys "what comes out is what goes in". What gets completed is what got started a fixed time ago.   Buffers permit a short-term limited deviation from the rule, but the rule applies absolutely over a period. You can start work faster than you complete it until all the buffers are full. You can finish work faster than you start it until you deplete all the buffers. The buffers cannot be more than full or less than empty. The average output over time T is exactly equal to the average input over that period a fixed interval earlier. T is B/N where B is the size of the buffers and N is the rate of completion through the pipeline. This is the "average Pipeline rule"

The branches and alternatives created by the Recirculator do not change the fact that each work item is in a pipeline of operations. The recirculator creates more opportunity to relieve bottlenecks (automatically) when there are alternatives (eg two operators who do the same job), but that does not break the pipeline rule - it just makes it more complicated to manage.

The pipeline rule does not just apply to individual work items; it also applies to groups of items. And it is true regardless of any meaning to the grouping. If you randomly label input items "A" and "B", the the "A" group of items will obey the average pipeline rule on their own. The average rate of A items going in will match the rate of A items coming out.

The relevant example is order consolidation. If the items belong to an order that will be shipped together, so that the items are not considered complete until all the items in the order are complete, the "orders" obey the average pipeline rule: the rate of orders being completed is the rate of orders being started. To be more precise, the rate of orders being completed (i.e. ready ship) is, on average, the rate at which **the last item of orders** is started. (Consider the "last item" being like group "A").

Note that in the RBT calculating the averages gets a bit hairy. For example, unlike a simple linear pipelines, items in RBT can overtake.  We may start item A and then B, but it possible that B will be complete before A. This means the TAT for the order of A and B is better if the slower item is started first. This is important if TAT is important. It is also important because items consume buffer space - at least at the end while waiting for the rest of the order.

An RBT system can have **multiple bottlenecks**.  A simple linear pipeline can be balanced (every operation has equal loading), or bottlenecked (one operation is running slower than the rest, and slowing the pipeline down to its speed), and there's coincidental case of more than one operation the exact same speed that's slower than the rest. But an RBT system can have multiple non-coincidental bottlenecks because the products flowing through the RBT system have differnt paths. If some products are

 a>b>c>d>e _(fixme: draw nicely)_

and some are

  a>D>b>e _(fixme: draw nicely)_

then 'c' might b the bottleneck for the first set, but obviously cant be the bottleneck for the second set.

It is possible, for example, that 'c' is the bottleneck for producing the first set, "D" is the bottleneck for producing the second set, and 'b' is the bottleneck for the total factory production.

Manufacturing "1-off" has costs - the set up of machines for the specific product. In "long Run" this same setup cost is amortized across a large number of pieces to the point it is negligle. In On-demand manufacturing, the amortorizatin can be in between. An On Demand product may be unique but its button holes may the same as a large number of other unique products. This means the scheduler (and the recirculator) can conspire to send products to the button-hole machine that do not require the machine to be re-configured for each product.  The biggest gain in amortization is going from 1 to 2 - it halves the unit cost - it's all diminishing returns thereafter.

Therefore the RBT can optimise production by choosing when to start items and how to sequence operations.

However the [full use of capacity and on-demand manufacturing are antithetical.](Utilization-vs-On-Demand)























































































## Humans in Automation

> To err is human. To really screw things up requires a computer.

> But to really really screw things up, requires a computer and a human.

Anyone engaged in automation needs to understand the role of humans.

## Humans in the Factory
The great thing about having humans involved is that when things go wrong they will be doing their level best to get the work done anyway.

The other thing you need to understand is that when things are going right they will do their level best to get the work done anyway, possibly in spite of how the system is designed to work.

In some cases this means they're doing their level best to screw it up.

It's not their fault. It's not their job to understand the automation technology. An example: the PLC sends totes on a conveyor belt and diverts it at branches in the conveyor  at places known as Diverts. The PLC's definitive knowledge of what tote is where is rather limited. It only knows for certain where at tote is where there are automatic barcode readers.

At other locations there are IR beams that are broken by a tote passing, which inform the PLC that there is a tote but _not_ which tote it is. Conveyors work fairly predictably so the PLC determines which tote broke the beam by knowing the speed of the conveyor and the order and time that it sent the tote. 

So when a human decides to pick a tote off the conveyor belt study it's content for a few seconds and then put it back she has destroyed the plc's knowledge of where that tote is. When it hits the next bean either the PLC wont know which tote it is, or it will believe that is a different tote, and may send it to the wrong place. 

My dog learn that she could have the house door opened for her if she jumped up at the window next to my desk.
She also learnt that it only worked if she danced a little circle on her path between the window and the door. Without the circle the door would not be opened by the time she got there. Only if she performed this act would the dog god open the door when she got there. Of course this was really due to the time it took me to get from my desk to the door. But the ritual dance was a fixed part of her behavior. 

If she wanted to be on the other side of an electric fence, she would go to very particular places along the fence line in order to push her way through to otherside. She had learned that it hurts to push yourself through an other places, but not at those places. 

Dogs learn superstitions, and so do humans. The humans in the factory will notice certain patterns of the machinery that your programming is controlling, and will act accordingly to those superstitions. Sometimes, like the electric fence, there's a good reason for doing it and sometimes like the circle on the way to the door it's unconnected to the reality. 

## Decision-making humans.
Humans who are used to making decisions do not like having computers make those decisions. 

It's important to understand how humans make decisions. 

> He shot an arrow into the air where it lands he does not care 

... But he will declare that wherever it lands as being the target he was aiming for.

The first and most important role for humans making decision is to avoid making it clear what it is they are trying to do. That means they can declare whatever happens as a success. 

Given a complex decision with many facts and complex interelations between those facts, and most particularly it those facts are represented as number and relationships represented as equations, the normal human decision-making process ignores all that stuff. [They make their decisions with their gut.](https://youtu.be/2X93u3anTco?t=111) And their gut makes good decisions. They know that because their gut tells them. 


This means human decision-makers to distain facts especially when they are precise and in the form of data. They are not interested in rule or relationships among the data. In fact they will frequently declare that the date is wrong. And a hundred percent of the time will declare that any conclusion drawn from the data is wrong. They know that because there's gut tells them.

After the fact, when the results of their decision are in, they will studiously avoid studying data that measures the result against the target. (which has, of course, never been declared), and their use of data is limited to cherry picking results that show they were right.

![executive use of numbers](http://www.anecdote.com/blogimages/dilbert_20strategic_20planning1_small.jpg)


To give a specific example, (modelled closely on a real life instance), suppose human decision maker needed to predict the result of a coin toss. 

They make predictions 10 predictions, and get 6 right. Obviously they are good at this, and can report the 6 right cases as proof of their perfection, and don't report the other 4 cases.  

They will be insulted at the suggestion that a business decision is never as a random as a coin toss, nor can algorithms know their business better than they do.  People who used to be stock brokers knew that too.


In studying the volume of sales of titles for very low volume titles, one might observe a certain title that sold one copy every month for the last 12 months. Someone would argue therefore that you could have safely predicted the sales of that volume after the third month. And therefore we could have safely printed 9 copies after the third months and have them sell over the next 9 months. 

>sidebar
> In analysis the sales of books right down to the level a particular title selling (or not) in a particular store on a particular day, you get to an event frequency that is so small it could be neglected - >treated a zero - in most other circumstances. I came across a model that did neglect it. It didn't work very well for the book industry.>
>
>They would not look at the number of titles that sold one copy for each N months and then didn't. I observed (using actual statistics) that there was absolutely no predictive value in historical sales for low >volume titles.
>I showed (using "equations") that the most effective treatment of the sales of low volume titles was _as if_ they were random events. Of course the idea that an important event - the most >important event - in your business should be treated as if you knew nothing about it and should be treated like a coin toss in an anathema. It is insulting. It is also correct.
>
>Consider for example Pi (3.14159... ) is a fixed property of euclidean geometry. It is an exact number that requires an infinite number of digits to be expressed precisely. It is known to millions of digits, and all the digits are knowable. They never change.  However if you didn't have the computing power to compute and you had to guess the trillionth digit, your best strategy is to randomly guess any digit from 0 to 9.  More interestingly, if you had to chance to gamble on getting right, you should accept any odds better than 9 to 1. That would be the correct business strategy. You would treat the answer as a random number even though is absolutely fixed and knowable. However the equivalent situation to a business person is not acceptable.

## How Automation Software Engineers should deal with humans
### Humans in the factory
1. If possible, avoid having them
1. If necessary to have them, treat them like Robots. Give them clear instructions on what they should do and monitor compliance. Given them good tools to do what they need to do, above recognize that if they don't do what you need need them to do **it's your fault** not theirs.

## Human decision Makers
1. See above, if possible.
2. Give them what they think they want.
     1. Show them all the data, optimized by the software
     2. Allow them to change all the decisions.
     3. Show them the results.








































## Conveyor Problems

Conveyor belts, as means to flexibly move WIP among production operations, leaves a lot to be desired.

1. They aren't scaled for the problem.

2. They are noisy, heavy engineering, high energy consuming industrial dinosaurs. In particular they consume energy and produce noise and wear out themselves, even when they are not achieving anything useful. While it is physically possible to stop the conveyors, or sections of conveyors, when they have nothing to do, the act of starting requires klaxon warnings that will drive the humans in the factory nuts. Conveyors and their supporting engineering are huge in comparison to their payload, and the consume large amounts of floor space because they can't turn abruptly.

3. Almost every point on them and every physical item (eg rollers, diverts) is single point failure for all or a substantial part of the factory.

1. The technology they are built out off is archaic. The PLC is a computer that pretends to be a cascade of relays (eventually cascading to actual relays), designed primarily to make electrical engineers turned "relay programmers" feel comfortable. The PLC, as a computer, in measurements other than the number of real relays attached, the size of the box it lives in, and the price, is smaller than the server that "serves" it by a factor between 1  million and 10 million. Whether or not using relays as an abstraction for programming is a good idea (it isn't), "relay" programmers are dying off. In our case, unfortunately, [literally](Michael-Johnson). Servers are generally not good at having a relay attached, nor reading real time data signals, but a $35 Raspberry PI with a $30 Motor HAT does it just fine. The PLC controls the actions of the conveyors (and therefore the totes running on them) by servos triggered by a mixture of electrical systems and compressed air, and some that are TCP/IP attached. In a modern architecture they would all be modular control systems signalled by TCP/IP.  

1. They are inflexible. A Conveyor goes from A to B; that never changes. If there is a branch in the flow of work it was engineering in, at considerable expense. We made [some mistakes](Conveyor-Mistakes) in the design of the conveyors that are really hard to fix after the fact.

The obvious implementation is  WIP (a tote and it's contents) carried by an Autonomous Guided Vehicle (ie computer controlled moving totes). We call these "[autototes](Chapter-x-Autototes)".































## Conveyor Mistakes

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





























## Ideal Conveyor Based On Demand Factory

> fixme spider diagram would be good!

Building the [experience](Conveyor-Problems) and [lessons learned](Conveyor-Mistakes) of the first On Demand Manufacturing factory, I'd prefer the next factory to use [Autototes](Chapter-x-Autototes). 
If if that's not possible, this is the way I would design a Conveyor based factory.

The logical topology would be a spider (though not necessarily 8 legs). 
The center (the body of the spider) would Brain V2.
The legs would be the backbones like the existing factory, with totes flow out on the top and back on returns underneath, with, of course, and automatic drop at the end, not a dead end.

The function of Brain V2 is to pick a returning tote and put it on to an outgoing tote. 
I envisage a "Turntable" come "Elevator". A kind of Lazy Susan with muscle: an "Athletic Susan"?
Incoming totes would held at the end of the return, with others accumulating behind it.
When the Brain pointed its turntable/elevator at that return, that tote would be released on to the turntable, which would rotate and rise to point the tote at a particular out-going conveyor, on to which the tote would flow.

The brains storage's capacity in the incoming returns. It the brain wanted a tote which was not a tote at the front of a return, it could take the tote and send down any spider leg, just to get it out of the way, and then repeat until it gets to the tote it wants.

I would replace the barcode/readers with RFID chips and readers, or equivalent technology, which is cheap per tote, and much cheaper than the barcode reader per reader. 
I would have readers much more liberally distributed, and particularly anywhere the a human could touch the tote.

Ideally ribs would hold just one tote, and some relative inexpensive technology might available to "push off" passing tote into the machine/operators rib. Where there is an operator, it possible that the "inexpensive push off technology" is the human.

The server would signal (e.g. by a light or sound) when a passing tote is for that operator, she would take it if she could, the sever will know whether she did, and if she didn't can send it around against send it to another person, including possible one that is just a little further down the same spider leg.

All operations operations performed on the garment - on the content of the tote - would be machines/operators at some point on a spider leg. That's cutting and shipping and all operations in between.

It includes at least one operation that has no operator: the one that receives two totes and returns totes one the content of both and one empty.

The physical topology might not have to be the same as the logical topology - the spider legs might be bent, or non-uniformly spaced, to accommodate big equipment, such as cutter, or squeeze in sewing machines or meet OSHA requirements. 
One could even that could more than one spider body, with one leg shared, so that work can be more widely shared, or more efficently partitioned.


















## OPM Software Structure


The core of the software that runs the OPM factory manufacturing operation is this:
```
SELECT destination_code
FROM
     [tables that describe the state of the factory]
WHERE barcode=barcode_just_read
 and  [rules-for-what-is-allowed]
ORDER BY
      [a expression for the priority for what is best
            to do next if there is a choice]
LIMIT 1
```

You will notice that the Factory logic is written in SQL, and, apart from a whole bunch of housekeeping, comes down to a single statement.
That statement is executed when a tote passes under the Brain Barcode reader and the barcode is reported to the PLC, which reports it to the server, and asks "where shall I send this Tote?".

The server then has up to 1 second to respond with a destination code, that PLC will use to route the tote to a destination position in the factory - typically a sewing machine. 

Our destination codes are simple minded. A destination code of 321 means "take the third exit(3), then take the second exit(2) turning right(1).


But I'm getting ahead of myself.

The factory is run by a Server. (Actually a small server farm for redundancy and backup).
One of the jobs of the Server is to give the humans the illusion that they are running the Factory, but they aren't. The server is running the factory.

The server has Agents all over the factory that are its eyes and its hands. 

All agents are in a poll loop reporting to the Server what has happened (possibly including 'nothing') and asking the Server what to do next (which might be 'nothing').

* Where the agent is acting for the server to control a human, or a projected display to provide information to a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server. 

* Where the agent is acting for the server to control program that has no API but a GUI intended for a human, the agent is a Javascript program running in a browser in a SetTimer/Ajax loop reporting to the server, and handshaking with an AutoHotKey program that  observes and controls the GUI.

* Where the agent is acting for the server to control the Allen-Bradley PLC, the agent is a Java daemon  running in the server that chats through a JNI interface to a C program that chats to a device driver written in C that chats with the PLC using an Allen-Bradley private protocol.

* Where the agent is acting for the server to control the Zund Cutter, the agent is a Java daemon that chats using HPGL over TCP/IP to the cutter.

In all cases the agents activity is canonicalized to to "this happened; what shall I do now?". We use the power of Java to act as the Traffic cop that can talk to anything it needs.

Therefore the operation of the Server in response to an Agent Poll is

1. Record what happened in its 'state of the factory'
2. Decide what to do next by interogating the now current state of the factory.
3. Record the decision of what to do next, into the state of the factory so that appropriate agent will know what to do in due course.
4. Construct, from the State of The Factory, the instructions for the agent that asked, for it to do what the server wants done next by that agent.

All of the four steps are  writing to or reading from the Server's record of the State of The Factory.

The server may, at times, have to be rebooted, or the application software may get restarted, but the physical Factory cannot be re-booted. We don't have the luxury of switching it off and switching it on again. Even if the power goes down, the pieces of cloth that are in totes, perhaps partially sewn, and totes on the conveyors, and will still be in their positions after the power outage, or a server reboot or an application restart. We don't scrap the work-in-progress nor send them all back to their starting positions, un-sewing the seams and joining back the pieces into a whole roll.

Therefore it is obvious that the Server's state of the Factory is maintained in non-volatile storage.

As the SQL statement at the beginning of this section makes clear, the database engine's native functionality is incredibly powerful in executing the operational decisions for the factory, with great flexibility and real-time optimization.

An early version of this software used Java to walk through the processing of an Agent poll. It rapidly became obvious that the Java code was almost exclusively marshaling and unmarshaling of java variables into SQL values. Therefore we moved the entire processing into a SQL Procedure, which executes the 4 steps enumerated above. 

And so the entire manufacturing operation software is described by this:

> fixme: draw a picture.

However, this is the process for manufacturing garments. Before we can do that we have [to work out what we should manufacturer](OPM-Ingestion-Process), which is where [Apps For Work](Apps-For-Work) quite literally come into the process.








































## OPM Ingestion Process

The purpose of the [OnPointManfacturing Factory](On-Demand-Manufacturing-Factory) is to manufacturer garments represented as a [Digital Product](The-Digital-Product), and more specifically the file format we call an [App-For-Work](Apps-For-Work).

The content of the A4W that is delivered to an On Demand Factory should not be specific to the particular factory it is delivered to. The ingestion process is the set of steps translating from what the product should be into how this particular product should manufactured using the specific supplies, tools and people available to this factory.

While no two factories will be identical (even identical factories aren't identical the moment they take on workload), we should expect that the types of operations performed in the ingestion process would be similar, and typically be composed out of existing programming, possibly with factory-specific parameter values. This programming is in the form of Apps For Works functions.

The OPM Ingestion process starts with as instance of an [Apps For Work Manager](A4W-Managers) subclassed to notice registering Apps-For-Work and push them through the Ingestion Process, which means successively applying [Apps-For-Work Functions(Function-Parts-and-Apps-For-Work), in a sequence specified using [Part piping](Function-Part-Piping)  to add content to the A4W that is needed to manufacture the garment in this particular factory at this time.

These functions are currently OPM specific functions, but this in the place in the process where third party Apps4Work functions would get inserted.

For example, imagine that a Garment carries the semantic for a Part within the garment that "This part is a collar". Collars can either be made on a Collar machine, or can be sewn from parts. A given factory instance may or may not have a collar machine, and one collar machine might require different instructions from another collar machine. An enterprising App programmer might create an A4W that decomposes the "Collar" into the pieces and seams that are reuired to make the collar; another might construct the specific instructions to operate a specific type of collar machine.

These Apps would be executed in the ingestion process driven by OPM's [Apps For Work Manager](A4W-Managers).

In the current implementation of the [OPM factory's software](OPM-Software-Structure), in which the operation control of the manufacturing is performed by SQL programming, the end of the OPM managers ingestion process is to pass the JSON of the final A4W to SQL. The JSON represents a complete but static (unchangeable) representation of the garment to be manufactured.

The general information flow in OPM is

1. Do house-keeping for the new orders. (Record that they exist, due dates, etc.)

2. Manu Explosion. An Manu is the unit of manufacturing. It represents that pieces that will go into one tote at the beginning of the manufacturing process (after cutting). The degenerate case is that a manu is equal to a item for sale that the customer purchased in an order, but the general case is that she ordered several different items, in various quantities, and for items that may be composed of several garments (eg. a pants suit is a jacket and pants), that are composed out of several fabrics (which, obviously, can't be cut out the same roll of cloth, and therefore will initially go into a different totes). The manu explosion "explodes" the order into all of the manus required.

3. Product Specification translation. This translates the external specification of the product into internal specification of the product. The target specification is  whatever is called for by OPM designers and the tools that they used internally from whatever external designers used. In the origins of OPM this required human intervention for a class of product, which creates data needed for production and data for the translation process (which happens without human intervention). The purpose of Apps4Work is, from the manufacturing point of view, to eliminate this manual intervention.

3. Operations compilation. Each manu is attached a list of operations that must be performed sequentially on this particular manu for manufacturing. This defines the particular type of machine and/operator that is required to perform the operation and variable parameters for that operation that are specific to this manu. It does not define the specific machine or operator since that will be chosen in real time, just in time.

4. Pre-manufacturing testing. When the manufacturing process involves the used of software tools that are opaque (have no API at all, including none that can interrogate the tool) the system is forced into brute-force testing by running the step in advance to check for success. Failure of pre-manufacturing testing allows the manu to be put aside while waiting for the humans, and other production to continue.

3. Manufacturing Planning. Given the set of all Manus that have not started manufacturing, the server plans that relative priority for manufacturing them. The prioritization is:

    1. [Order Completion controller](Order-Consolidation). This is special prioritization overriding all other considerations, including manual override, in certain circumstances to prevent the factory deadlocking.

    2. Manual override. This permits the humans who think they know better than the automatic planning to act on their gut. This usually screws things up which prevents further occurrences.

    1. Promised Completion Date/Time.  For the On Demand Business this is always the number one priority. If the system isn't delivering product on or before the committed time, it isn't an On Demand Business. But there are two important additional considerations that prevents the prioritization being simply FIFO and allow other prioritazatin considerations to show throught.

        1. The promised Completion Date/Time can be (and almost invariably will be) quantized. For example, shipment trucks leave the Factory at fixed intervals. All packages leaving the Factory on the same truck are shipped at the same time (Well Duh!), so differences in the promised date/time for two orders that result in the orders being shipped on the same truck are irrelevant. Therefore the promised date/times can be quantized to the times that shipment trucks leave.

        2.On Demand Factory can [base-load](Base Loading On Demand Manufacturing). This results in some proportion of the throughput of the factory having promised date/times that are longer out than "now".

    2. Fabric. It consumes less cloth and less cutting machine time if multiple manus are cut at once. Since I have [yet](On-Demand-Printing-of-Fabric) to find a way to cut blue pieces and red pieces out of the same roll of cloth, we group together manus with same fabric requirement. 

    3. Order. Keeping manus from the same customer order together, other things being equal, reduces likelihood that the [Order Completion controller](Order-Consolidation) will take command.

    4. order group. (which is in effect the unquantized promised date/time). This keeps manus of orders from the same group together, other things being equal.

4. Realtime Manufacturing control. This is, in essence, [this SQL statement](OPM-Software-Structure). But hidden in the details of that statement, primarily in `[a expression for the priority for what is best to do next if there is a choice]` is dynamic scheduling of the factory's work load. The reasons for doing this are:
    1. The availability of equipment and operators.
    2. Optimization of the sequence of operations performed by a machine, in particular, a thread change or other change in operation parameters for the machine that requires set up time, decreases that throughput of the machine and operator. Therefore, other things being equal, it is better to process operations require the same thread or same value of the setup parameter.
    3. Bottleneck management. The business requirement is to operate the factory as efficiently as possible, and human instinct is to observe idles resources and feed them work to do. As usual, human instinct is wrong. You cannot increase the throughput of the factory by feeding work appropriate to underutilized resources. All that does is increase the backlog behind the bottle-necked resources. All focus on increasing the throughput should be on relieving the bottleneck. If possible re-deploy the underutilized resource to help with the bottleneck operations. Given knowledge of the flexibility of the resources this can be done automatically. Though humans, given control, usually deadlock the factory.
    3. Adherence to manufacturing priority. The optimization of work through cutting is largely based on fabric type. Some of the optimization through sewing is based on thread color. Often manus with the same fabric have different threads, especially when thread is used as highlighting, or used to attach contrasting items like buttons or trim. And manus with the same fabric and same thread do not necessary have the same manufacturing priority (eg promised date). And even if all those factors match, they may belong to different orders, and should be completed one order before the other to limit [factory deadlocks](Order-Consolidation).

The difficultly in performing Realtime Manufacturing control in the current, conveyor based, OPM factory is that the PLC doesn't ask the right question. 
The PLC sees at a tote and asks "what shall I do with this tote?". A better question would be "which of the totes that are waiting for operations shall I send to where?". A simple minded server response might to the question asked by the PLC might send a low priority tote to the bottle-necked resource and be forced to send the next tote, which might be high priority and require the same resource to the wait list.

It is obvious that an [autotote](Chapter-x-Autototes) implementation would not have that problem. The server would know that it has a crowd of autototes waiting for work, and would send the one that it chose to the workstation that it chose. The PLC can't do that because it can only see the one tote that just passed under the reader and it can only route that one tote.

But programming can fix this, not unlike how programming turns "pull" protocols into "push" protocols.

The server maintains a list of the manus, and the totes they are in, that are "in play". 
It determines among them the importance of getting their work done. It has operational parameters which are the number of totes that it can keep on the conveyors without deadlocking or crashing (the extreme limit) and without degrading performance (the practical limit) and without starving the machines (the lower limit). 
It identifies the totes up to the practical limit that are the highest priority. 
Lower priority totes are not dispatched to do work, but are side lined. 
Before the total number of totes gets to the deadlock limit it discards low priority totes send them to the inactive tote store. 
It tracks high priority totes in case they get lost (humans!), or otherwise stuck in the system. 
It also closes entry of new work into the system to prevent overload or deadlock, but will open entry if a high priority manu is stuck behind the gate, as might happen to honor human designated priorities or for [Order Completion](Order-Consolidation) to prevent deadlock.
This may cause a flood of low priority manus to come in also, but they not will be dispatched for work, and likely will be sent straight to the inactive queue.

Before the number of totes that are in play falls below to operation minimum, the system calls for the next higher priority totes to be released from the inactive store.
In the current OPM implementation the entry to and exit from the inactive store requires human intervention and is therefore error prone. 
(By definition, since the system is calling for action when it cant keep the totes in a mechanically controlled state).
Typical human failure modes are
1. Not doing the action when called for.
2. Removing the wrong tote
3. Replacing the wrong.
4. Unable to find the right tote.

The first is mitigated by alerting the humans, with an escalation path, and then, of necessity, handling the cascading overload of the system which will in due course, at its limit,  stop all production. That will be noticed.

The second is mitigated by sending the totes to a unique place and stopping them there. 
And it is corrected by the system noticing the absence of a high priority tote.

The third is fail-safe. A lower priority that is placed on the system, will to back to the active store.

The system can provide only limited help for the fourth human failure mode. 
It can report to the human where the tote was last seen and last sent to. 
This helps especially if it was not sent the inactive store. 
But the inactive store is necessarily human organized and cannot be seen by the system.
The system can assist the organization, by for example, instructing the human to put inactive totes in named piles and to retrieve the whole of the pile by name, using the fail safe behavior.


It considers


> fixme. more?






























## Order Consolidation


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
A simple example of a deadlock would be circulation totes on the [brain](OPM-Terminology) being prevented by totes entering the brain. It deadlock because it cant get rid of totes. This is why roundabouts in Europe
give precedence to cars that are already on the roundabout over those trying to enter. 

One of Bill Barnes skills is designing conveyor systems that don't deadlock. Obviously that simple brain deadlock is handled like a roundabout. But the complex interconnecting conveyors create far more, and more subtle, opportunities for deadlock, all of which are prevented by Bill's design and [Michael's](Michael-Johnson) PLC programming. (Thank you, Bill and Michael).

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

































#  On Demand in the Book Industry

> fixme add summary of this chapter






## Evolution of the Book Industry

> FIXME these are Kirby's words. My (Dave) problems with this: (a) where does it fit in the flow of the book (b) where's the "so what's"? ie. how so we use these facts to make points about what we are doing 

# Evolution of the book industry

My involvement in the on-demand sector started in the book industry, it wasn’t called that in those days, it was called just in time JIT a name used in the automotive business.  We had an old family company that printed books in long runs, the “on the shelf “ model.  And in those days it went from shelf to shelf to shelf – as many as 5 times the books were packed up and moved to the next set of shelves. Once printed they shipped to the publishers warehouse,  from there they could go to the distributors warehouse, from there they could go to the wholesalers Warehouse, the DC warehouse and finally to the stores shelves for a customer to come into the retail store and buy.   The number of times a book is touched is quite appalling. Not only is the waste horrendous, the cost to the environment was staggering.  At one point 55% of all softcover books were being brought back ( yes, back through all those steps!) and destroyed – and 35% of all hardcovers were being brought back and destroyed.  What a horrible mess, and when you hear the reasons why it was such an unavoidable and tragic waste.

And worse the publishers had no idea how many were out in the supply chain and how many were heading home,  the inefficiency was mind blowing and no one seemed to care.
To achieve an early version of “on-demand” one customer allowed us to print all or part of the order ( a 1.2 million copy order each year) as long as we have one tractor trailer load ready at all times so that we could deliver within hours of them demanding a shipment.  We knew very early on that more and more the publishers would want their books delivered faster. The problem was that everything was stacked against short runs, from equipment, the paper mills, training, the “that’s the way we have always done it” mind set – it was a staggering hurdle to clear.
We knew we had to start somewhere but there was no road map so we started in the two areas we enjoyed the most – computers and manufacturing equipment.

We realized very quickly that by focusing on a single format would enable us to streamline many parts of the manufacturing process. We chose the size 6” x 9” size format ( Tom Clancy / John Grisham type authors size) because we thought it was one of the most common sizes and we could get two other common sizes out of the same size of paper size and all you had to do was change one piece of equipment. to accommodate those two sizes    (6 1/8 X 9 ¼   and  5½  X 8 ½ and in the startup phase you need as much business as you can possibly got get. 

> (dave) so this is a link to the (as yet undocumented) 20x20 principle?

We then focused on driving equipment through the use of computers and automating set-up.  Painful first steps and a very rudimentary beginning.

 The concept worked beautifully the books were being delivered in some cases in 24 hours.  At our opening we  bused in a group of publishers from Boston - took pictures of their arrival and an initial part of the tour,  and after lunch we handed them a hard cover, cloth bound book with those pictures bound inside -it was a neat trick and got a lot of attention.  (keep in mind that the rest of the book had been preprinted and was ready to be bound - just waiting for that one 32 page signature of photographs from earlier in the day. 

In the end we made a blundering mistake by not telling the world about our capabilities until after we had open we hearing. We had kept this magnificent plant shrouded in secrecy right up until the moment it opened.  This fantastic new tool was not easy to sell.  We had to teach the publishers how to use it and take full advantage of its capabilities. Keep in mind that at that time publishers had almost no visibility into the supply chain of where the books were going and what books for coming back.  Visability was zero – worse then any Canadian blizzard.  It was a crazy complicated and very inefficient system and a lot of it remains even today.   But it was also the start of something – ColdLogic and a friendship that has spanned almost 20 years, and the start  See the introduction of Dr. Dave Pullin and IBM.

> big point here shouldn't be me, it should be the "100% utiliation 6 week backlog" vs "on Demand"

Unfortunately it takes months and months for the publishers print cycle to test and approve the use of a new plant,  and the burn rate was too much to sustain and eventually we had to sell out.  The exciting part was that we proved that we can deliver books much faster than before.  

We learned so much in those days, but it is a drop in the bucket to what we know today, and I am not sure we have even begun to scratch the surface. 


















































## Lightning Source

> Kirby's words. daves problem: where does it fit and what's the the 'so what?'

# Lightning Source – Ingram Content

Well we were experimenting with using old Technology to drive print runs to be shorter and shorter there was a upstart Group in Nashville Tennessee headed up by John Ingram. I have the opportunity to go down and witness the start up which coincidentally was being started in the singer sewing machine cafeteria on the day that I was there there were 17 highly paid IBM executives _(dave: not plausible unless 'executive' means anyone in a suit which means any IBMer at a customer location)_ running a printer the produce two books an hour four in the two hours that I was there. I had to met I was a little baffled as the breakeven seem to be an impossible goal. John assured me it would work someday.  A few months later John called and offered me a position the opportunity to run Lightning Source  (LSI) I took the position because of John’s confidence.  Upon reflection it was crazy – the company had lost a ton of money and I didn’t know the capability of the staff.  Little did I know I would be just a small part in a band of misfits – the most brilliant misfits I know!  I really had no idea that we could build LSI into the largest Book manufacturer in the world. When I arrived I found already in place, thanks to Ed Marino, an unbelievable management team.   We really were a rag tag Group of misfits that somehow gelled together to form a fantastic team…and I loved every day of my time at LSI.  

*Rumour has it* _(dave: we cant say that. We have to assert that it is true or not say it or say something we can say)_ that LSI currently has the ability to ingest over two million files per day. In the garment industry file ingestion takes at least two weeks per file. We need to get that down to one to two seconds, and with no human involvement. 

All aspects of the on-demand sector need to be sharing the same goal, working at the same pace. _Dave:why? it's not obvious why this is true, so give a reason_ The six major software companies in the sector work in silos. _dave: you flipped from books to garments__ Their respective software platforms cannot communicate with each other. For example, one may use the collar bone as the base measurement, while another uses the top of the spine. Likewise, the design group doesn’t communicate with the pattern group, causing confusion, manufacturing mistakes, and delays. But when the company is producing one product every two months, the delays are inconsequential. The goal is for the software companies to coordinate so that their products are compatible, which will reduce the time to production while also reducing the necessary touch points.

One challenge in converting the industry, much like it once was in the book business, is the cost versus value argument. The industry is structured to focus on cost, particularly in corporate financials and employee compensation. But this ignores the value and over all cost savings when an initially higher unit cost is absorbed as part of inventory consolidation, reducing time to market, and immediately available inventory fulfillment. 

The philosophy is one of “on the shelf” versus “on demand and direct to customer.” Both models could be considered successful, depending on how one measures. _dave: too vague. They ARE successful, and the measure is the correct one, not a matter of 'maybe' or 'chose the ,measure that works'_ The “sweet spot” is to determine how much inventory needs to be on the shelf to entice the purchase, and how much needs to be fulfilled on demand and direct to consumer to make the sale. This shits the focus to customer satisfaction, i.e. providing consumer with the garments they want in the sizes they need, making products both readily available and with the right fit. The primary difficulty is that we cannot measure sales that don’t happen, which makes it difficult to estimate market size and anticipate the “sweet spot.”

In addition to the sales and fulfillment argument, the dramatic reduction of waste and the eco-friendly approach to reduced inventory and direct fulfillment should be explored.



















































## Misunderstanding Book Returns

 Printing a copy of a book and then pulping it, is an obvious waste of money and resources. Others things being equal, it should be avoided.

"Book Returns" run at the order of 50% of the copies printed. If this could be avoided, other things being equal, there is a substantial savings in money and resources.

These two statements are not the same, and the clue is in _"other things being equal"_. You can work out the difference by understanding all the mechanics of the book industry supply chain, but there is another way to understand what is going on.

Firstly it dangerous to assume that people don't know what they are doing.  Well-established long-term surviving publishers run at returns of the order of 50%. They know that they are doing. Doing it is obviously not a fatal flaw in their industry. Otherwise they'd be dead. But they may not know why they are doing it, because evolution doesn't give out brownie points for knowing _why_, but only for _doing_ what enables you to survive. 

Secondly, let's look at the industry in a different way. Ask "What if it were free?".  Suppose that the cost of manufacturing an additional copy of a book was zero. How many copies would a rational publisher produce? The answer is infinity and his return rate would be asymptotically close to 100%. Infinity is hard to deal with. So suppose that the cost was just above zero; at least enough so it was worth having procurement look at the grand total. They wouldn't order infinity, but they'd have to ask "when is enough". What would be the criteria to stop making copies even though the cost is negligible?

> sidebar
> "What if it were free?" is an example of a thinking technique, from the general set called "Outlier Analysis". If you want to understand the effect of changing some parameter, plug in an extreme value and see you can figure what would happen, and then back off the extreme value and see if what you observe the extreme effect existing, probably less extremely, with the less extreme parameter.  If is very useful in Physics. consider the vexing question: if you holding a heavy object while sitting in a boat on a lake, and you throw the weight overboard, does the level of the water in the lake go up or down or stay the same. You can do all the Archimedes stuff, or you can ask what would happen if the heavy object was a Black Hole. In about 2000, the question "what if it were free?" to contact your customer (forecasting email taking over from snail-mail). The typical executiove response to thquestion was to argue about whether email is actually free (it isn't; $2/million emails isn't free; snail-mail costs about $2/piece), but the correct response would have to predict Phishing attacks.


When do you stop making copies of your "Lost Cat" poster? When there is no where else to post them. When do you stop making more copies of your book, when there is no where to put them that has any chance of being sold. When the cost is tiny, but not zero, you put them everywhere you can where the probability of sale covers the tiny cost of the copy.

Publishers are behaving rationally in response to the economics of book manufacturing were the cost of manufacturing a copy is a small fraction of the retail price. The 50% return rate is a reflection of the number of places that exist that have a probably of a sell that justifies the (small) cost of placing a copy in there. 
The reason published appear to largely unconcerned about return rates, is that they actual don't care about return rates.

Of course [On Demand Manufacturing](On Demand Manufacturing) turns this upside down.

One of the problems of getting publishers to behave rationally (in their own interests) for On Demand books was their lack of understanding of why they have 50% returns, and, in particular, the management structure in place that reflects that reason.  Of course they have someone who is motivated to avoid spending $infinity on copies of the book, but who is generally motivated to provide a large number of copies at least cost, without much concern about returns. That person looks at On Demand Manufacturing and rightfully scoffs at it. It is so absurdly expensive compared to "one more copy" in long run manufacturing,  he is not even going to talk about.

The second problem is the guy that __should__ be talking about it: the executives concerned with sales. They were concerned with the sales of the next Harry Potter or Stephen King or John Grisham. They are looking at sales of millions of copies of one title. Why should they be interested in the sales of title that might amount to a dozen copies in a year?

Publishers are skilled at selecting, publishing and promoting Best Sellers. Why would they spend their time  on a title may sell a dozen copies in a year.

And why should they listen to a data-nerd who says that they should treat the sales of books as random numbers?

While publishers may be great at publishing and promoting a Best Seller, the available evidence suggests that they are appalling at selecting Best Sellers. A single anecdote is sufficient to disprove the hypothesis that publishers can predict book sales: John Grisham was turned down by 28 publishers before one agree to publish his. Many best seller authors have similar stories. A huge proportion of published books turn out to be sales dudes.

It is likely (through not yet provable) that the best mechanism for a publisher to select which books (of unpublished authors) to publish would be random selection. Which is insulting to those whose job it is to select them. Even though it is true.

For titles whose most recent  print-run is now exhausted and the sales rate is small, it is **provable** that the best strategy is to treat sales as random numbers. That is insulting too.

And a dumb pricing mistake made that harder.

Suppose I offered you the change to play a game. You guess a number between 2 and 12, and I roll a pair of dice, and if the total matches your number, I will pay you $1. That's the whole game. You can play the game as many times as you want. What's your strategy? Do you need to work out the probably of guess the number right, in order to decide on your strategy? Do you need a strategy for choosing the "guessed" number? No. You just play the game as many times as you can. Sometimes you win $1; sometimes you don't win $1. There's no downside. You play the game a million times, you get some fraction of a million dollars. 

But if I charged you to play the game, if I charged you different amounts for the number you choose, or paid out different amounts depending on the number that came up, or if I offered you many different patterns of charging, now you have a decision to make. Not only to you have to decide which choices are best, you also have to decide whether it is worth playing the game at all. Even if you could work out that it might be cash positive, you have have to guess whether its worth figuring it out. You have bigger fish to fry.

So the tactical pricing mistake was to make it a decision. To price it so that it might not be profitable, or so that it would profit only if the publisher "chose" the right titles. Of course it flattered the publisher to imply that he could make that choice, ignoring the reality that he could not. It insulted the publisher by implying that his extensive industry knowledge was no more valuable than random number generator, even though that was true.

"what if it were free?" - if cost nothing to make a title available "On Demand", you should roll the dice as many times as you can. It is not a decision. Sometime you will win and sometimes you will not win, but you will never lose.

Of course, _making it_ **cost** nothing to make a title available "On Demand" was a considerable effort but really piggy backed on the movement of all books into digital format, perhaps spurred by e-books, but also a necessary part of modernizing the book industry. Making it cost nothing means making all the work be done by computers and not people. ("If we touch it, we lose").

Making it *cost* nothing, but *pricing* above nothing is a strategic blunder akin to Google charging for Web Searches.


***
Homework: how does this relate to the Garment Industry?
* Is the cost of manufacturing the garment actually the factor that should dominate the industries thinking?
* Isn't it closer to "free"?
* Do we fill any shelf we can with product that has a chance of selling? 

* We don't pulp our returns, we pulp our margins.


































#  The Part Interface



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
* see [The Part Interface - javadoc](http://apps4work.info/javadoc/co/a4w/api/Part.html) http://apps4work.info/javadoc/co/a4w/api/Part.html

That does not, of itself, make it able to be programmed to understand any data because all data has a deeper level of semantics. It's one thing to understand that the value of a name value pair is a number. It is another thing to understand that the number is the X part of a coordinate or the age of the designer or the size of the shirt. Deeper level of semantics is dealt with by [schema](Types-and-Schemas).








































































## The Part Interface   Principles


This is *why* the Part Interface is what it is.

The `Part interface` is how programs deal with the Object content that's in an A4W. Programs do not deal with an A4W directly, other than being the object of `SaveAsA4W` and `OpenA4W`.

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

1. Part interface enables, and implementations are encouraged to use, "lazy" evaluation. A "Lazy Part" holds a value but the Part need not determine what the value is until it is actually requested. A Part can make know what type of value it holds even if it is not evaluated. A Part can detect the absence of a value without computing its value.
`if(part.part("x").value()==null)` evaluates the value of x and then discards it, whereas 
` if(!part.has("x"))` enables the part to implement 'has' without necessarily instantiating the value.
     

1. The Part interface returns iterables, not collections. Collections require the implementation of size() as a method on the Collection, which implies that the existence of all the members of the collection have been known.

* see [The Part Interface - Details](The-Part-Interface---Details)
























































































## The Part Interface   Overview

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




















































































## The Part Interface   Details



A `Part` is an `Object` (in the programming sense) that is normally known about by programmers and manipulated by programs. The `Part interface` is how programs deal with theat `Part` Object content that's in an A4W. Programs do not deal with an A4W directly, other than being the object of `SaveAsA4W` and `OpenA4W`.

If you are a provider of data then your job is to present data at the `Part Interface`. If you are a consumer of data then your job is to read the data from the `Part Interface` (of a `Part` that you will be given as a parameter).

![Part Interface](images/PartInterface.png)




















































































## Traversing a Part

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



















































































## Writing a Part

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



















































































## Writing a Part From Scratch

> fixme: the examples, recheck them, see PartFromStructureTest, check and correct _name, _valuetype etc. in or not in the examples)

## PartFromStructure

This is designed to be useful when you know ("in your head") the content of a Part, you just need to write it down so that it appears as a `Part`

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

















## Writing a Part Wrapper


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





















































































## Mutability of Parts

_Can a Part be changed?_

The `Part interface` includes methods that change the information stored in a Part.

If you use a standard implementation of a Part then it typically starts empty and you fill it up with information, so, obviously you need `public` methods to fill a Part up.

If you write your own implementation of a Part, where and how it gets it's information from is entirely up to you.

When you have filled up a part with information, you may choose whether a client program is allowed to change the content of the Part. If you permit changes, you return `true` to `isMutable`. If you do not permit changes, you throw `ImmutablePartException` if and when the client program issues a call that would require changes to the `Part`.

### Immutable `Part` vs Immutable `value`
A `Part` is connection between a `name` and a `value` (of a particular `valueType`). Primitive valueTypes are intrinsically immutable. Consider parts "first_name->(String)Dave" and "weight->(Number)200". The String "Dave" and the number "200" are intrinsically immutable. You cannot change "Dave" into "John" or 200 into 100.  HOwever you may be able to point the name "first_name" to a different String and/or the name "weight" to a different number. **A `Part` is mutable if it allows you to point its name to a different value.**

A `value` may also be mutable. (non-smart)-Primitives are not. Smart-primitives, Arrays, and Objects are composed of primitives, and therefore are technically mutable, and choose to expose their mutability if they want to. Exposing mutable `values` and/or sharing mutable `values` has benefits, but also dangers.

The immutability of a `value` can be determined by asking the valueType(). `part.valueType().isMutable()` is *not* the same as `part.isMutable()`.



















































































## Writing a Mutable Part

### Optional Data changing Methods
A `Part` can chose whether to allow clients of the `Part1 interface` to change the `Part`. If it does, then it should override the informational method `.isMutablePart()` to return `true`; and must override one or more of these methods to accept changes:

1. `.set(valueType,value)` change the value type and value that `Part` represents. 

The remainder of the method apply only if the `Part` permits subordinate parts, ie a PartObject and PartArray or a SmartPart. [fixme: would appendProperty(part), setProperty(part), etc be better naming?]

2. `.append(part)`  adds the argument part as a subordinate property of the `Part`.

2. `.set(part)`  replaces any existing property with the arguments parts name with the argument part as a subordinate property of the `Part`.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(part)` removes any existing property with the argument that `equals(part)`.



















































































## JSON and the Parts Interface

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


















































































## Exception Handling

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

 





















































































## Extending Parts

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






























































































## Function Part Piping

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




















































































## Function Parts and Apps For Work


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




















































































## Instantiating a Part Using the Part Factory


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



















































































## Remote Parts and Remote Functions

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




















































































## Types and Schemas

### tl;dr; 
NVH's on their own aren't enough to modularize the semantics of the data. We need to describe semantics from the  "leaves" (tends to be tend to be called "types") , to  the whole tree (which tends to be called "Schemas") **and** all the way from leaves to the whole tree.

***

### JSON Types, Java Types and Classes, XML descriptors
In JSON a "type" refers to the set of permitted leaf values: `null`, boolean (ie `true` and `false`), number, string, and the two JSON non-leaf types Objects and Arrays.

Java could be said to have roughly the same thing, and uses the same term "Type" for it, but morphs (in ways that aren't technically described by "morph") into "Classes", including "generic Types", and Java blurs distinction between 'type' and 'class' and 'primitive', as well as the distinction between Intelligent Design and Evolution by trading off clean design with upward compatibility of language and/or JVM implementations.

In JSON and XML and many others, there is a concept of a formal description what a data item is or should be or must be, separate from what a data item actually is. The description is often called a "Schema".

And in all modern cases data descriptions are computer readable, and typically expressed in the language they describe (JSON Schemas are expressed in JSON), but not always (I'm looking at you "DTD").

The general notion underlying all of this is that somewhat general purpose, useful, programs can be written when facts about the data can be understood from descriptions and do not have to be built in the programs. So that a single program has much greater applicability.

But Schema's and Types tend to gravitate to the extremes. "Type" tends to be "leaves", while "Schemas" tend to be a whole Tree.

### Modularity: Types at all levels
The interests of modularity, and therefore the economics and practicality of written useful general purpose programs, are better served if the concept of data descriptions is stretched all the way from leaves to the whole tree so that every branch from trunk to twig potentially has a modular "schema" of that section of the tree. This makes possible for a program that knows how to do intelligent things to that particular type of branch, without needing global knowledge of the tree.

For example, suppose there exists a Schema for a "Sewn Product". An instance of a Part in that schema might be a Skirt. The schema includes pattern pieces (but, unlike a dxf file, not _just_ the pattern pieces) and the pattern pieces are expressed in 2D graphics elements. A program that does not understand a Sewn Product, can navigate the Sewn Product schema and locate parts designated as "graphics". There are obvious useful intelligent actions that the program can make, such as draw the graphics or allow a user to adjust the graphics by gestures that work on visual representation. This is much more useful than showing the numbers that make up the graphics, or allowing changes to the graphics by editing the numbers. That program can work on the graphics of a pattern piece inside a Skirt that this an instance of a sewn product, but it could equally well work on the graphics that represent the position of your desk and cadenza in you office.

But there's more to a Sewn Product than pattern pieces. Consider a closure - such as a zipper - for example. A schema for a closure might occur within a Sewn Product schema, and a schema for graphics might occur with the schema for a closure. The graphics might represent the open and closed states of the closure, or maybe an animated gif of the opening and closing action. A program may understand "closure" or "Zipper" without having to understand "Sewn Product", or may be understands "multi-state" part with different graphics for each state and a "current state".

This is a relatively simple example, but the same technological approach works for more complex problems. Imagine, for example, selling your new fancy zipper (aka Aqua Closure) installed in a wetsuit to the US navy by showing a 3D photo-realistic movie of a performance of the aqua-closure when a driver drops in the sea from a lifeboat. 
Or imagine the day when your competitor can do it, but you can't.

The result of this is that big problems get broken into smaller problems that are both easier to solve (cost less to make a solution), and have broader applicability (worth more, makes more money), and therefore better ROI and are more likely to come into existence.

In the `Part Interface` types and schemas are manifested as [ValueTypes](ValueTypes).



## ValueTypes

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




















































































## Technical Characteristics of ValueType objects

## A `ValueType` Object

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






















































































#  Apps For Work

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





































































## Data vs Function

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






















## A4W is a Portable Object

__It is an "Object" in the Computer Science meaning of the word__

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

This is similar to  a design decision that The program must be written in Java, but it is not quite the same. Although I guess 99%+ of the work done in  JVMs is from byte codes compiled from Java, there are other languages that have compilers that compile to the byte codes of a JVM.  [Wikipedia](https://en.wikipedia.org/wiki/List_of_JVM_languages) lists 48 program languages (20 "existing[^languages] " and 28 "new" languages) that compile to bytes codes for a JVM. As long as these produce valid .class and .jar files, they are just as good for the A4W as .class and .jar files produced by compiling Java.

[^languages]:
Ada , Arden Syntax , COBOL , CFML, Railo, Lucee, Open BlueDragon, Common Lisp , CLforJava, Cypher , JavaScript , Nashorn, Mercury , Oberon , Pascal , MIDletPascal, Oxygene, Perl 6 , PHP , Prolog , TuProlog, Python , R , Rexx , Ruby , Mirah, Scheme , Kawa, SISC, JScheme, Tcl , Visual Basic



















































































## A4W Technical Structure

* An A4W is a file - it can be manipulated using well known file operations such as copy, delete and attach to email
* An A4W contains a collection of files, in a collection of folders, so it is actually a file in a well-known specialized format - a ZIP file. It can be created by "zipping" a folders, containing the appropriate files and folders.
* (Fixme: the following is true but not yet useful. It depends on significant function derive from the JAR's Main program.) An A4W is "executable" meaning that it can be interpreted as a program by an appropriate programming system; specifically by a (Java Virtual Machine) JVM. To make this possible, the A4W is a specialized form of ZIP in a well-known format - a Java ARchive (JAR) file.
* An A4W is "browsable"  specifically it can be deployed in a Web Application Server and browsed from a browser To make this possible, the A4W is a specialized form of JAR file in a well-known format - a Web ARchive (WAR) file.
* An A4W is a "service" (fixme: better word?) - meaning that Server functions can be applied to it. This requires a Web Application Server that has been enabled for Part Servicing, and the A4W WAR file created so that it is a "service". see [Making an A4W a service](Making-an-A4W-a-service).



















































































## Making an A4W a service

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



















































































## Technical details for A4W registration


As a creator of Parts you do not need to worry about the structure of an A4W file. It is all taken care of by the default implementation of [co.a4w.create.A4wCreator and its supporting classes](co-a4w-create-A4wCreator).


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

















































































## A4W Managers



The purpose of a A4W Manager is to permit many A4W's to inter-operate in a server. (Actually "in the internet"?).

An A4W Manager shows a human (via a browser) many A4W's and permits the user to operate on them, with actions including:

1. Install an A4W. (i.e. get it from somewhere and make it appear to be "here")
2. Choose an A4W. and, may be "Open it". ie. get it to show itself, and do whatever it does for a user.
3. Choose more than one A4W and make a relationship between them. The simple case being "choose _this_ (function) A4W and apply it to _that_ (data) A4W".

The way that the A4W Manager shows that choices of A4Ws and the way that it permits the human to manipulate the A4W's (eg. point and click, drag and drop, cut and paste, hand gestures, voice control, line commands, scripting, etc) is entirely up to the particular A4W implementation.

An A4W Manager is a specialized form of A4W Function.
The implementation of an A4W Manager is an A4W that contains a Part that is a specialized Part Function. That is to say it is that function that this particular Part has that makes it special; there is nothing special about how it is made into an A4W or used as an A4W. [fixme. the exception is the first manager which has to be bootstrapped in the creation process.] Therefore an A4W manager might be acquired, installed and opened just like any other A4W. Since this typically involves using an A4W Manager, there is the "bootstrap" exception. The first A4W manager on a server must be installed without an A4W manager, so the Web Application Server's WAR deployment mechanism must be used. This gives the Server owner control of the system; for example by deploying an A4W Manager that does or does not permit the installation of 'user' A4W Managers.

























































































## co a4w create A4wCreator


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






















































































#  Thoughts Testimonials and Criticisms

We invited participants in the audiences for this book to read the drafts and to contribute their "Thoughts, Testimonials, and Criticisms" - no holds barred. This is what they said.

> fixme 

#  Autototes

Conveyor belts as means to flexibly move WIP among production operations leaves [a lot to be desired](Conveyor-Problems).

The obvious implementation is what we call "autototes". WIP (a tote and it's contents) carried by an Autonomous Guided Vehicle ("AGV" ie computer controlled tote mover). We expect such devices to primarily fix the "flexibility" problem. An AGV can be instructed to go from A to B, regardless of whether or not that journey has even been done before, for any A, B  that has been defined to the system, or, perhaps, learnt by it. The computer control system would have flexibility to take WIP to where it's needed, limited, as it happens, only by ['Traffic Management'](AutoTote-Traffic-Management).
That would include just telling the device to go to sleep where it is, until the control needs to go somewhere. A feat that cannot be achieved with a tote of a conveyor.

[AGVs on the market](AGV-Problems) don't address our needs, so we have [specified](Autototes-Requirements) and [designed](Autototes-Technical-Design) our own.




















































































## AGV Problems

The problems with all existing implementations of AGVs are:

1. They aren't scaled for our problem. They carry 100 times the payload that we need, and their intended product development is that the next version will carry 1000 times more payload than we need.

2. They are either very high tech devices that deliver the payload to a position with high accuracy, or they are low precision that expect a human intervention at the beginning and end of their journey. Typically they are intended operate in a highly dynamic environments and have sensors and smart software to let them do it.



1. While in principle it does not matter that they have payload capacity way beyond our needs, more precision beyond our needs, nor smarts & sensors beyond what is needed in a controlled factory environment, these things make them expensive, and that matters.

1. They are expected to be low-volume products and are therefore a high priced. A low-volume product carries a high amortization of the fixed costs in its unit cost, and therefore the cost is high. And since the cost and price is high, they are low volume devices. Essentially a self-fulfilling decision.

1. Because they are expensive there would be only a few in the factory. 

1. Having only a few, mean they would be points of failure, if not single points of failure. Because they are expensive, having a few spare AGVs in case one breaks would be uneconomic.  This means they have to be very reliable; which makes them more expensive.

1. Having a bunch of them sitting recharging their batteries would be economically painful. Which means their battery system needs to higher capacity (which typically means their motors need to be high powered to carry the extra batteries - a rapidly diminishing returns).



## Autototes Requirements

We envisage a new breed of AGV, an "Autotote", something that owes more to a [Roomba](http://store.irobot.com/default/robot-vacuum-roomba/) than a [Kiva](https://vimeo.com/113374910):
>sidebar: [How much do Kiva robots cost?](http://www.mwpvl.com/html/kiva_systems.html)
> A "startup kit" of robots, for a small warehouse operation, costs is in the order of $1 million to $2 million. A typical warehouse setup with say 50 - 100 robots costs between $2 to 4 Million. A large warehouse operation with say 500 - 1,000 robots can cost in the order of $15 million to $20 million.

1. It is a high volume product. Priced so that people will buy a lot, so that its development costs of amortized over a large number of units. (Which implies and requires that it fulfils a high volume need).

1. It is built out of commodity parts. For example, an on-board computer like a Raspberry Pi - which starts at $5. Motors might be the in-wheel motors used in [electric skateboards](https://www.youtube.com/watch?v=hLWSiO-JQjg), which may also be the source of battery technology. In general, it should ride upon the rapidly developing consumer technology, (see new the [competitor](https://youtu.be/ELVJSqdO25Q?t=49) to the top electric skateboard, at a quarter the price). THis is analogous to the development of RAID disks.

2. It is at the low end of all goals. It carries a relatively small payload; it positions with accuracy of inches not microns; it requires a relatively control physical environment.  It is reliable enough, but cheap enough to have a bunch spares for when it breaks or when it needs to charge its battery.

1. It can pick up and put down its payload (the tote) without human intervention. This allows for fully automated processes such as:
    1. Storage - a large number of totes (with content) can be cheaply stored in a limited space when they contain work that its currently not to be processed.
    2. Combining the content of two totes into one tote (presumably using a separate pieces of machinery)
    1. Connecting to another tote handling system, such as existing conveyors


## AutoTote Traffic Management


There's an interesting exercise for programmers: how to route autototes across the factory floor?

The trivial solution of just let them go in a straight line from where they are to where they need to be, with local collision avoidance, is intuitively wrong.  This was the traffic management system in the Place De Concorde in Paris when I first drove there in 1976. A dozen roads opening on to a large open area, and every driver driving in a straightline to their target exit. It's produced the expected result. Chaos and deadlock.

The most likely best answer is, ironically, to invent "conveyors", or "roads", so that the autototes travel in a disciplined fashion, analogously to how drivers are supposed to drive cars, but with the benefit of global knowledge and control. More like driver-less cars could be. Unlike conveyors the "virtual conveyors" could be reconfigured as needed, as do things that real conveyors can't (such as cross in 2D), and could do some of the tricks that driver-less-car-only roads will be able to, such a prepare a gap in traffic so that an autotote can cross the flow, with no slowing down and minimal clearances.

Should be a fun algorithm to develop for a programmer wishing to get started on driver-less car operations.





## Autototes Technical Design

The [Autotote](Chapter-x-Autototes) is a combination of hardware and software, designed according to good [system design principles](How-Software-Works). That means that hardware provides a set of 'primitive' operations that the software composes into the desired operation. 
In modern hardware technology that means the hardware does not perform 'logic' operations using relays, levers, or interlocks, or similar mechanical devices if the logic can be handed to the software to perform.
On the other hand the 'hardware' is burdened with providing not only the 'hands' (and muscles) for the software, it must also be the eyes (sensors) of software.

Our design assumption is that an autotote's on board computer will be a [Raspberry Pi (RPi) ](https://en.wikipedia.org/wiki/Raspberry_Pi) or equivalent, (although an alternative might be an [Arduino](https://www.arduino.cc/) with a greater dependency of on a central server for logic and data).


The Connection characteristics of the RPi conveniently define the respective responsibilities of the software and hardware.

|Layers|
|:---:|
|Software|
|Raspberry PI with GPIO Pins, Motor HATs and ADCs|
|Hardware|

The hardware provides a chassis, with wheels, motors that controlled to perform moving and turning, with power (battery and charging mechanism), mechanics that can be composed into the pick up and put down operations, the mount, power (5.5V) and connections to the RPi, and sensors sufficient for the  RPi logic to deduce the instructions for the hardware.

RPi software can read 0 vs 3.5V-5.5V as 0/1 on the GPIO pins, and similarly set them. Motor HATs translate GPIO settings into [PWM](https://www.arduino.cc/en/Tutorial/PWM) voltages (eg -12V to +12v) and ADCs convert 
input of 0 - 5.5V to a binary value (0-255 or 0-[65535](https://en.wikipedia.org/wiki/65,535)).

There is  a wide range of sensors available for the RPi, and they are remarkably cheap. Typically of the order of $2, quantity of 1, retail, for example, for a sensor that measures distance 10cm-2m with and accuracy of 2cm.
But for example a light sensor is $2 for 20, and a laser diode $2/10. A (stationary) LIDAR is $30.

So, for example, the parts cost of placing 10 laser/detectors to monitor movement of mechanical arms to pick up and put down the tote would be $3.


## Hardware

1. *Frame, Wheels*, steering, for stability and movement
1. Tote *pickup*/attachment mechanics
1. *Motors *for movement, steering, pickup
1. *sensors *- position, movement, near something, at somewhere,
   pressure (eg tote present), ~weight (tote has content) ~distance (from
   something), battery voltage
1. *power* - battery, charging mechanism/hookup - power wiring to
   motors, steering, sensors, computer
1. Computer case, *mount*, wiring,  switches

## Software

1.  *Network* communications
1.  *where* am I?   [*globally*: eg  at X,Y near sue's desk, at not X1,
   Y1 near jane's desk]  Informs Server [can compute from own sensors] or
   told by server (building senses it's robot)
1.  where are other things [ data from server]
1.  Where should I *go* [instruction from server] [eg goto  X1,Y1 near
   jane's desk]
1.  *Path* to get there [locally computed or server instructions]

 ## *Movement* loop:

1.   move wheels/steering
1.   is something in way? report, replan, startover
1.   where am I?
1.   am I there?    [eg at X1,Y1 near jane's desk]
1.   , else loop

## *Picking* up loop

1.   move wheels/steering/ pickup mechanism
1.   where am I ? [local sensors]
1.   am I there?   [eg at desk top]
1. , else loop
1.  have I picked up a tote, does it have [no] content as expected

## *Monitoring*
1. check battery, other sensors, report, 
1. go to charging station as required, 
1. go for maintenance,
1. Positioning support, eg, beaconing its id

## *Server*
1. Positioning support,  reading building-level sensors, to find robots position/id,  
1. keep "map" up to date, inform robots.
1. connect factory knowledge to tote movement, instruct robots
1. calculate paths, positions, hold points,
1. Resolve exceptions
1. Queue priority, tote storage

## *General requirements*
1.     Passive pickup/dropoff points:
    1. cheap and low tech
    1. preferably not powered (no motors), definitely not smart.(no computer, no network). .
    1. easy to install. eg hook on wall/desk. Shiny sticker to locate it.
1. tote - standard totes.
1. robot. commodity parts. "cheap" but expect to be most of the cost.
1. building. cheap to kit out. "plug and play" (sticker on wall, not cut wire in concrete).

Nowe take a laugh at my [prototypes](Autotote-Prototypes) designed to prove that I can't do anything mechanical.





## Autotote Prototypes


I have made and tested three prototypes

1. [Prototype 1](Autotote-Prototype-1) was to test mechanical ideas for the design.
2. [Prototype 2](Autotote-Prototype-2) had motors and computer and was intended to actually operate under manual control or computer control.
2. [Prototype 3](Autotote-Prototype-3) addressed the failures of prototype 2.

Some of the challenges left are [sensors](Autotote-Sensor-Challenges) and [charging](Autotote-Charging)




## Autotote Prototype 1

The purpose of the first prototype was

1. To test the idea that an Autotote does not need to to pick up a tote, _and put to it on the autotote, and take the tote from the autotote_ and put it down. It only needs to pick it up and put it down, as long as the "picked up" position can also be the transport position.

2. To test the tricycle configuration for the wheels, with a single drive & steering wheel, and two passive wheels, an with the wheels approximately in the footprint of the tote. Robots experts poo-poo tricycle designs, because they are less stable than four wheels designs, and so tip over in difficult terrain. But we don't have difficult terrain; we have fairly smooth, horizontal, level, concrete factory floor. Concentrating the active behavior into a single wheel should have cost benefits, and in particular is far less demanding on the wheel infrastructure to travel in a straight line (which is the tote's most frequent activity) than a pair of active wheels (plus one or two dolly wheels) that must be turn in _exact_ consistency to move in a straight line. It seems obvious to me that we should design the activity that is most common to be the easiest activity for the device to perform.

3. To test whether a tote can be held by it's lip. THe industry standard totes have ~0.5 inch plastic lip at the top on all four sides. The prototype is holding the tote with two steel prongs under the lip on the short side. The tote in the picture is full of papers and weights ~3.7 Kg, and is considerably heavier than a tote loaded with a garment working-in-progress.

4. To see if I could assemble something out of bits of the factory conveyor system and I could find in the factory!

![](images/autotote_prototype1.jpg)

The test result was positive. A tote, fully loaded, would hang on a static hanger consisting of a steel H with the top of the H in the tote's lip. The prototype autotote could pick up the tote on to its own H (with the pickup mechanism operated by hand), and moved (by hand) and turned (by hand) on the factory floor without tipping or dropping the tote.

As seen in the picture the physical structure with 3.7kg payload sags a little, but I see that as a failure of my mechanical abilities.





## Autotote Prototype 2

The second prototype was physically constructed by a pro. The design is my fault.
The purpose of this prototype was

1. To test a tote pick up mechanism. THis was a steel H shape, with the top of the H fitting the lip of the tote. The H was attached to a screw thread (from a 3D printer) such that a motor turning the screw moved the H up and down. Note the thread in 36 inches long, even the movement necessary to pick and put down the tote is ~ 1 inch. BUt the long thread, which introduces minimal extra cost, would allow the auto tote to hang the tote at a range of heights, such a set of hangers on a wall.

2. To move and turn the tricycle configuration using real wheels, motors attached to the single active wheel, using battery powered motors. The wheels we standard "robot wheels". The motors were commodity geared motors (small fast reversible electric motors geared to whatever RPM required, available as a single unit for less that $20. The turn mechanism was a single motor, very low RPM, turn the "fork" that held the rive wheel. The Drive wheel was power by a pair of quite low RPM motors driving a single axle. The pairing worked (in the sense that they did not bind - I feared that that inevitable variations in speed or start up would cause one moptors to bind the otyher - by they didn't).

3. To mount and connect an onboard computer (RPi) to control the motors (from commands received over Wifi) and therefore have the device operate standalone, and so use as a development/test vehicle for smarter programming.


![](images/autotote_prototype2.jpg)

The test result was negative.

1. The motors were not capable of moving the wheels under the required load. This is either under-powered motors or over-demanding load. That load was unnecessarily high problem because the autotote was build in steel and was heavier than I intended.

2. The steering mechanism worked - in the sense that the motor could turn the steeering wheel, and the steering wheel steered the autotote.

3. The pickup mechanism failed. The weight on the screw causes the nylon screw thread to bind, and heat and melt.

I was unable find commodity motors to upgrade the power. I discovered the viscous feedback loop in the design process. Bigger motors and heavier and they consume higher currents (the next level motor I could find was 10-100 times increase in current, and 10 times the weight); higher currents require bigger batteries which weight more (the prototype use LiOn batteries, which are light), heavier batteries (possibly lead-acid batteries which are heavy) requires bigger motors. This suggests that find the right sized motor and corresponding battery is a critical design issue.

Providing there was no load (wheels in the air), the RPi with the appropriate Motor HAT, and the programming, successfully controlled the speed and direction of the wheels, under battery power for both  motors and RPi. (The LiON battery is available in a form the delivers 5.5V for the RPi and 12V for the motors).






## Autotote Prototype 3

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










## Autotote Sensor Challenges

The autotote sensor needs are

1. To know where it is in the factory. The autototes's job is to go from A (where it is)  to B (where the tote needs to be picked up from or taken to) so The Factory Positioning System (FPS) is to tell it where A and B are in the factory 2D space, and to know where it can and cannot travel to get from A to B. Knowledge can be distributed between the server and the autotote in many ways. The server might only tell the auto where B is, or it may give explicit instructions at the level of "start Motor 2", or some immediate level of abstraction. This does not matter from the point of view if the information required from the sensors.

2. The autotote needs to know where it is relative to nearby objects. In driving a car, the GPS system tells you which city you are in, which road you are on, which junction you are approaching, but it does not have sufficent accuracy to tell you how to turn the corner without hitting the curb, nor sufficient information to tell you how to avoid hitting the pedestrian crossing the road. Therefore I assume the autotote needs sensors to provide local knowledge accurate enough to miss a fixed obstacle, to "dock" with target, and to avoid hitting a moving object, that cannot be provided by the mechanism that tells it where it is in the factory. I assume that fixed objects (like columns and table and targets) will be known (eg to the server) having been discovered or programmed at initialization. I assume the autototes and the server will know about the presence of other autototes and control interactions, so that a collision would be only result from a malfunction or a bug in the programming. I assume the only other moving object is a human, or human controlled device (a vacuum cleaner), and that the role of the autotoe is to detect it, stop, and wait for it to get out of the way. I also assume that the design speed of the autotote is 60 ft/min which means collisions with humans would not cause injury, and which under OSHA rules means it does not need sensors. (Compare with conveyors which have  speeds of 80-100 ft/min but take longer routes).

3. It needs to manage docking, pick up and put down of a tote. This means spotting the hanger in 3D, but probably broken into a 2D spotting (all hangars would have a marker at a fixed height), and a 1D vertical spotting.

4. It needs sensors to measure the health of itself, such as battery charge status.

5. A wide variety of inessential, but useful if affordable, sensors are possible to enable the autototes to confirm that it is operating correctly. For example an RFID reader to check the identity of a tote that it is holding, or a pressure sense to check the it is holding a tote, or to check the weight of the contents.

At the time of the prototype "internal GPS systems" were not adequate to needs so the DYI FPS system used an IR LED on the top of each autotote, switched by the RPi to flash the Autotote's identifier, and spotted RPi's with IR camera's ($30 add on) in the factory ceiling (A Pi in the Sky). Multiple PIs in the Sky collaborate to cover the factory area, and communicate with each other and/or the server to distribute the location information.

Docking was design as a [class II](http://www.lasersafetyfacts.com/laserclasses.html), or safer, laser at each docking point (so hangers require power by not intelligence or communications), and the autotote has a horizontally bi-lateral sensor pair that concentrated the laser light into one of two sensor light sensor groups (several light sensors wired in parallel for each sensor, wired in a bridge configuration with the other group, and an ambient light sensor for scaling), to determine which side of the target laser the autotote was pointing, with the control logic using the autotote's single wheel steering perpendicular to the direction of travel to adjust the autototes direction, and, when necessary perform a horizontal scan for the target. 

The same or another at the target height of the hanger, using a vertically bilateral sensor pair, attached to the H, and the autototes vertical movement to scan for and hone in on the right height.

Depending on the functionality and reliability of the motors other sensors may be required. A stepper motor might be used to turn the steer wheel, or a sensor may detct the position of the wheel, or just critical positions, such as "straight" and "ninety degrees left/right of straight".  Stepper motors are more expensive, more complicated, and have them selves to be calibrated. A fixed sensor that "sees" the wheel is at the center of the autotote may be more reliable and/or cheaper.

In general there is a design tradeoff between precision mechanics and sensors. Given high precision mechanics, the control software could order the mechanics to "go 10 feet straight forward" and rely on the accuracy of the 10ft and the "straight", but in general there will be an error in both the distance and the length. Alternatively the control software can turn on motor(s) that it expects to achieve approximately the effect of "go 10 feet straight forward" and then change the setting in accordance with feedback from sensors, until the sensors say that the desired position is achieved.
With cheap sensors and expensive mechanics, the latter would seem likely to be the better economics.

The autotote should have sensors for detecting objects in front of it as an emergency protection, and might have auxiliary sensors for confirmation. For example, a pressure sensor under the tote enables the software to confirm that it has picked up a tote, or put down a tote, and give it an approximation of the weight of the content. This would enable it to detect exceptions, such as dropping the tote, an expected tote not being there, and if the content is grossly incorrect.




## Autototes Motor Design

THe autotote's critical design parameter is cost. Motors are a significant part of the cost, and of the weight. The motor that are used, the more weight the drive motor has to carry, and the bigger the battery it requires (and so the bigger the drive motor).

It has three requirements for movement:
1. Drive
2. Steer
3. Lift (the vertical movement of the tote pickup mechanism), which is also uses the drive and steer to position in the autotote the horizontal plane  to dock on the tote).

## Single Motor Design
Therefore the autotote design has only one motor. 
The critical idea is that **we only need to do one of these motions at a time**. 
At the speed the autotote moves we can afford to stop the drive wheel in order to point the steering in a different direction. The docking mechanism positions the the autotote the horizontal plane by a series of movements of either steering or drive, and then will lift without steering or driving.

In general, the single motor design is a motor (reversible, speed controllable), and three solenoids or other computer operated electro-mechanical devices that enable the onboard computer to control which of three rotations the motor is driving. Effectively three computer operated clutches.

One design for achieving the single motor design is the Tricycle.

## Tricycle Design
Tricycles suffer from in stability on rough terrain, but we don't have rough terrain.

The advantages are:

1. A single wheel can be used for driving and steering. With the other two wheels being passive. This _might_ complicate the mechanics, but it creates the opportunity for a single cleanly component that does the two jobs. 

2. It does not require precisely synchronized (stepper) motors, with exact matching wheels, and grip, in order to go in a straight line. A tricycle goes in a straight line by pointing the steering/drive wheel in the straight direction and driving the drive wheel. It requires no ongoing precise synchronization. Most of the life of an Autotote is spent going in a straight line. It does not make sense to use a design for which the most common action is "hard".

3. The tricycle drive/steering wheel can be turned to 90 degrees from straight. In that position the driving the wheel move the autotote perpendicular to normal traval direction. This is the action required for positioning the autotote accurately for docking on a tote. (it works best if the steering/drive wheel is at the end of the autotote with the tote hanger/lift. This is the opposite end to that used in the prototypes).

See how [the one drive wheel can be used to power the steering](Autototes-Self-Turning-Wheel).

See how [the one drive wheel can be used to power the tote-hanger lift](Autototes-Power-Take-Off-Wheel).

## Motors vs Sensors
Typically the motors in a robot are stepper motors, which enables the computer to control exactly way much the motor moves.
Steppers motors are more complicated, and likely to be more expensive, and less reliable, than ordinary motors.

An alternative to a stepper motor is an ordinary motor plus a sensor. Instead of the computer telling the stepper motor how many steps to move, it tells the ordinary motor to move (using a known, repeatable, voltage and duration) and a sensor _measures_ how much movement happened. The computer can then calibrate its voltages and duration to get a repeatable behavior, and/or it can provide the voltage until the sensor returns the movement that it wants.

The advantage of this (apart from the assumed cost advantage) is that the sensor can sense what actually happened rather than the computer assuming that it got what it asked for.

For example, a sensor the measures the rotation of the drive wheel is closer to measuring what is wanted than measuring the movement of the motor that drives the wheel. Even better would measuring the movement of the autotote over the floor (Prototype 3 attempted to do that using a mouse), because the purpose of the drive function is to move the autotote, not to make the motor or wheel go round.

Similar the steering motor's purpose might only be to position the steering wheel in 2 positions - straight and 90-degrees to the right (90 degrees to the left is the same as 90 degrees to the right with the drive wheel running backwards). A Micro-switch or pressure sensor at each end of the travel would be sufficient to tell the computer that the desired effect has been achieved.



## Autototes Self Turning Wheel

This is a proof of concept that a drive wheel can be used to turn the steering (specifically between straight and 90 degrees, but the same concept can be used for other degrees of turn.

![Self Turning Wheel](images/self-turning-wheel-POC.gif)

The drive wheel (on the right) is mounted on forks like a bicycle front wheel.
It has a rod along a radius which in normal driving would run free of the axle/wheel (and therefore not turn) but can be locked to the drive wheel by a solenoid. In the POC the rod is modelled by flat iron and the solenoid is modelled by a screw.

When the drive wheel is drive forward with the rod locked the end of the rod is forced against a runner (Alumium strip held on with Duct Tape)
which is shaped so that the rod is pushed outwards and that turns the wheel around in the forks.

The POC does not handle the full 90 degrees because the runner isn't formed quite well enough, but the concept is proven.

For the concept to work in the opposite direct there has to be a runner on the other side of the rod.
So a real implementation would probably be a rod (rather than a flat) running in a slot in the runner.
The shape of the slot in the runner is the locus of the end of the rod when the wheel and the required steering are moved as required, but without the runner. The locus is the yellow line in the diagram below.

![The locus is the yellow line](images/self-turn-wheel-path.png)

and can be seen here: [https://youtu.be/zc8b2Jo7mno?t=174](https://youtu.be/zc8b2Jo7mno?t=174)

## Autototes Power Take Off Wheel


This is a sketch of a means of using the turning of the drive wheel to take off power from to move the payload lift.

![Power Take Off](images/autototes-power-take-off.png)

The drive wheel is mounted on forks like a bicycle front wheel. It has a rod along a radius which in normal driving would run free of the axle/wheel (and therefore not turn) but can be locked to the drive wheel by a solenoid.
The rod is limited to movement of 90 degrees from horizontal to vertical (although it could be a smaller limit)


When locked and the drive is turned 90 degrees the rod turns to the vertical position. THe rod is longer than the radius of the wheel. At the end of the rod is a "foot". When the rod gets to vertical, the foot lifts the drive wheel off the ground. The foot is shaped to make this a smooth operation.

The movement of the rod also pulls down a pulley wheel to contact the drive wheel.

With the rod in the vertical position, and the locking solenoid unlocked, the drive wheel can be driven without moving the autotote, while the pulley wheel raises or lowers the tote hanger.

Locking the solenoid and driving the wheel in the reverse direction moves the foot off the ground and the wheel resumes normal driving.

## Autotote Charging

[Autototes](Chapter-x-Autototes) run on batteries. The size of the battery (and therefore the weight) is a critical design parameter. 

The smaller the battery the more often it needs to be charged, which means the more time an autotote spends idle at the charger.

And the charging mechanism is a necessary part of the Autotote design (and cost).

## Avoiding unique Docking Mechanism for Charging

To avoid extra cost in the autotote for a mechanism for docking to a charging station, the design is to re-use the tote docking and picking mechanism.

A tote is picked up by it's lip, using the top of an H shape. The resting state of a tote is hanging from a fixed H shape (a hanger), and the traveling state is hanging from an H shape on the autotote.

To perform charging the tops of the H shape on the autotote are metallic and are the conductors for charging. A modified tote, a "charging tote", has conductors in its lip, so that when autotote docks as if it is going to pick up the "charging" tote, the conductors make conduct and the autotote charges. The contacts on the front lip are wired to corresponding contacts on the back lip, and the hanger's H delivers charging power to the back, to be feed to the front, to feed the autotote. 

Obviously the charging tote is wired to a electricity source as so can't be moved away. It is fixed to it's hanger. And therefore the autotote has to stay idle while it is charging.

In the limit every tote could be so wired, and every every hanger could be a live charging station, so an autotote could get some recharge whenever it delivered a tote, waiting there, charging, until it needs to go elsewhere. This may reduce autotote travel significantly. It does not have to go to a charging station (and consume battery power to go there). It cannot afford to go there for just for a brief period since it which might cost it more in battery consumption than it gained in charging.

## Charging on-the-go



The usuage time to recharge time ratio is an important design parameter. The LiPo battary on my cheap drone lasts for 5 minutes and takes two hours to charge. The means the drone spends 95% of its life idle, waiting for charging to complete. Extra batteries can improve this, but, for an autotote, this requires an automated mechanism for swapping out batteries.

Instead we propose to use the one piece of mechanics we already have: the tote pickup/put down mechanism.

Batteries (at least LiOn and LiPo batteries) are sufficiently small and light (and arguably cheap enough), for a tote to be modified so that it contains a battery.

Using lip contacts on the "live" static hanger, the tote could be wired so that its on-board battery can be charged while it hangs on the hanger, and with little electrical trickery, could charge autototes battery when picked up and in transit to another location, and/or drained for transport power instead of the autotote's battery. 

In the limit every tote hanger could be a charging hanger and every tote could have a battery.
This would minimize the battery capacity that the autotote had to carry around (but trading it for the battery in the tote), but with the effect minimizing the out-of-use time for the autotote to be idle being charged. 

In effect this is a mechanism for the autotote to swap out its battery, but without requiring an extra physical mechanism to do the swap.  It mitigates the effect of long charge times since totes spend 80% or more of their time hanging from a hanger. And it permits smaller batteries, since the battery-in-the-tote needs to hold little more that the energy required for the autotote to move the tote to the next station, and the battery in the autotote needs to hold little more than the energy to move, without a tote, to the next tote source.

Tote Traffic Management would already be attempting to eliminate non-loaded autotote movements as much as possible,  and to minimize station-to-station distances, since both consume time and battery power. This would also minimize the necessary size of the battery, which reduces the weight of the autotote, which reduces the required size of the motor, which reduces the necessary size of the battery. So, in this case, we have beneficial feedback mechanism.

The extra cost of the battery in the totes would be migrated by the reduced size battery in the autotote, and the higher utilization of the autototes, especially if the autotote operated 24x7, meaning that less autototes are required.

In an non-24x7 operation, say single shift, without on-the-go-charging autototes might be required to recharge out-of-shift to avoid in-shift idle time. This means the batteries have to be big enough to last the whole shift, and therefore require big enough motors, which requires bigger batteries. This is a vicious amplification we can avoid with on-the-go charging.

Depending on the economics and charging specifications of the batteries, it would be possible for only some of the totes to carry batteries and/or only some of the hangers to be charging hangers, with the Traffic Management software handling the details to keep autototes having power.





## Autotote Factory Initialization

An essential element of the objective of the autotote is that it is cheap, which goes hand-in-hand with it being a high volume product.


For the auto tote to be a high volume product the deployment of autototes in a factory has to be as simple as possible.

An autotote has mechanisms that can be used to do this. It knows where it is in the factory it knows when it's about to bump into something and it can locate a Target point if it's near it. 

Initially it may know where it is, but it does not know where the factory is or where the targets are. The expensive, hard, way to get that information is for a human to configure it. The cheaper way is to let the autotote use the mechanisms it has to discover the factory layout and the targets.

The infrastructure necessary in a factory to deploy is enough pies in the sky to cover the space, and targets each defined by the small laser beam.

The next problem is providing the system with enough information to be able to route the autototes across the factory, without hit obstacles, and to any defined target.

This can be done by a discovery process. A single Autotote in a special discovery mode can use the existing Hardware to create a map of the factory. 

Left alone and prevented from escaping the factory the discovery Auto toad would move around the factory essentially at random, and probably rather slowly, encountering and mapping out areas that it can't go, and spotting and remembering the position of targets. 

The PIs in the Sky would spot the discovery Autotote and align their sections of the factory using the points where the autototes appears in more than one PI in the Sky's view.

The results of the discovery would be a map that could be presented to a user who would label the targets. She might also declare zones that are physically open to the autototes to be forbidden, and perhaps give hints tohe traffic management about where autototes ought and ought not to go.

Customisation of the system should be limited to the process that says when and where a tote should be taken.

There are plenty of opportunities for new algorithms. For example the definition of a distribution center is that it takes in packages remixes them and send them out. 

The process for storing incoming packages it could be as simple as take it from the incoming point and put it somewhere. The process for retrieving them is go get it from wherever you put it and take it to the processing area. The intermediate placement positions are irrelevant as long as the system remembers. And the system can remember a lot more complicated or arbitrary placements then a system that requires humans to fetch them.

In the case of a factory similar to OnPointManufacturing, where the work is taking through a series of steps, it implies some custom application equivalent to the OPM Software Structure, that is basically saying "I done this step on this thing what should I do next?"


#  Conclusion

Concluding Arguments – which are …? Call to action?

> FIXME: replace this with a prose paragraph summarizing the chapter, with quick-links for the reader-in-a-hurry





































































## Appendix

Appendix

this also includes stuff that probably wont be in the book, and stuff which has not found its place yet.








































































## Contents

> This Contents page is generated automatically from [_sequence.md](_sequence.md) on Sat Oct 20 15:05:28 EDT 2018. Do not edit this page.
1. [Home](Home)  (335 words 0 FIXME)
## [Chapter-x-The-Story-in-One-Page](Chapter-x-The-Story-in-One-Page)  (1458 words 0 FIXME)
## [Chapter-x-TL-DR-For-Software-Engineers](Chapter-x-TL-DR-For-Software-Engineers)  (433 words 0 FIXME)
## [Chapter-1-The-Problem](Chapter-1-The-Problem)  (430 words 0 FIXME)
1. [Our-Small-Problem](Our-Small-Problem)  (786 words 0 FIXME)
1. [The-Picking-Problem](The-Picking-Problem)  (1092 words 0 FIXME)
1. [The-Big-Problem](The-Big-Problem)  (727 words 0 FIXME)
1. [How-Software-Works](How-Software-Works)  (1397 words 0 FIXME)
1. [Hardware-mindset](Hardware-mindset)  (660 words 0 FIXME)
1. [We-Can-Do-Better](We-Can-Do-Better)  (611 words 0 FIXME)
1. [Leaving-Money-on-the-Table](Leaving-Money-on-the-Table)  (971 words 0 FIXME)
1. [Value-in-the-Supply-Chain](Value-in-the-Supply-Chain)  (364 words 0 FIXME)
1. [The-Billion-Dollar-App](The-Billion-Dollar-App)  (927 words 0 FIXME)
1. [Utilization-of-Programming-Talent](Utilization-of-Programming-Talent)  (330 words 0 FIXME)
1. [Getting-Paid-for-Software](Getting-Paid-for-Software)  (3005 words 0 FIXME)
1. [Economics-of-Software](Economics-of-Software)  (840 words 0 FIXME)
1. [Economics-of-Robots](Economics-of-Robots)  (433 words 0 FIXME)
1. [IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way)  (489 words 0 FIXME)
1. [The-Incumbent-Dilemma](The-Incumbent-Dilemma)  (1076 words 0 FIXME)
## [Chapter-x-The-On-Demand-Business](Chapter-x-The-On-Demand-Business)  (69 words 0 FIXME)
1. [Technology-Driven-Opportunity](Technology-Driven-Opportunity)  (1854 words 0 FIXME)
1. [Making-the-On-Demand-Business](Making-the-On-Demand-Business)  (2486 words 0 FIXME)
1. [On-Demand-Manufacturing-Costs-More](On-Demand-Manufacturing-Costs-More)  (547 words 0 FIXME)
1. [On-Demand-is-not-for-Everything](On-Demand-is-not-for-Everything)  (457 words 0 FIXME)
1. [Introduction-To-The-On-Demand-Business](Introduction-To-The-On-Demand-Business)  (518 words 1 FIXME)
1. [The-On-Demand-Sectors](The-On-Demand-Sectors)  (224 words 0 FIXME)
## [Chapter-2-The-Solution](Chapter-2-The-Solution)  (283 words 0 FIXME)
1. [Strategy](Strategy)  (1475 words 0 FIXME)
1. [eco-systems](eco-systems)  (647 words 0 FIXME)
1. [Algorithms](Algorithms)  (849 words 0 FIXME)
1. [Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work)  (859 words 0 FIXME)
1. [The-Digital-Product](The-Digital-Product)  (1353 words 0 FIXME)
1. [Apps-For-Work](Apps-For-Work)  (881 words 0 FIXME)
1. [Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects)  (705 words 0 FIXME)
1. [Programming-System](Programming-System)  (451 words 0 FIXME)
1. [Why-Java](Why-Java)  (495 words 0 FIXME)
1. [The-Production-Process-diagram](The-Production-Process-diagram)  (1393 words 2 FIXME)
1. [Canonicalization-of-Data](Canonicalization-of-Data)  (1490 words 0 FIXME)
1. [How-To-Get-Paid](How-To-Get-Paid)  (938 words 0 FIXME)
1. [Open-Product-Licence](Open-Product-Licence)  (852 words 0 FIXME)
1. [How-to-write-Software-To-Design-Clothes-in-3D](How-to-write-Software-To-Design-Clothes-in-3D)  (668 words 0 FIXME)
1. [Construction-Information](Construction-Information)  (1429 words 0 FIXME)
1. [How-to-fix-the-Construction-Information-Problem](How-to-fix-the-Construction-Information-Problem)  (832 words 0 FIXME)
1. [Getting-Started-with-Construction-Information](Getting-Started-with-Construction-Information)  (739 words 0 FIXME)
1. [Benefits-to-The-Supply-Chain](Benefits-to-The-Supply-Chain)  (731 words 0 FIXME)
## [Chapter-3-The-Project](Chapter-3-The-Project)  (93 words 0 FIXME)
1. [Network-Effect](Network-Effect)  (391 words 0 FIXME)
1. [Early-Adopters](Early-Adopters)  (473 words 0 FIXME)
1. [The-Feedback-Loop](The-Feedback-Loop)  (314 words 0 FIXME)
1. [Priming-The-Pump](Priming-The-Pump)  (299 words 0 FIXME)
1. [Breaking-the-Chain](Breaking-the-Chain)  (1297 words 1 FIXME)
1. [Why-we-Might-Succeed](Why-we-Might-Succeed)  (1237 words 0 FIXME)
## [Chapter-4-Apps-For-Work-in-the-Garment-Industry](Chapter-4-Apps-For-Work-in-the-Garment-Industry)  (21 words 1 FIXME)
1. [The-Garment-Industry](The-Garment-Industry)  (270 words 1 FIXME)
1. [The-Role-Of-3D](The-Role-Of-3D)  (221 words 1 FIXME)
1. [Virtual-Scanners](Virtual-Scanners)  (259 words 0 FIXME)
1. [Potential-Factory-Apps](Potential-Factory-Apps)  (199 words 1 FIXME)
1. [Potential-Industry-Apps](Potential-Industry-Apps)  (398 words 1 FIXME)
1. [The-choice-challenge](The-choice-challenge)  (926 words 0 FIXME)
## [Chapter-5-The-OnPointManufacturing-Factory](Chapter-5-The-OnPointManufacturing-Factory)  (21 words 1 FIXME)
1. [On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory)  (256 words 2 FIXME)
1. [The-RBT-System](The-RBT-System)  (1186 words 1 FIXME)
1. [Levels-of-Automation](Levels-of-Automation)  (414 words 0 FIXME)
1. [On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers)  (1013 words 0 FIXME)
1. [On--Demand-Pipeline-Math](On--Demand-Pipeline-Math)  (1171 words 6 FIXME)
1. [Humans-in-Automation](Humans-in-Automation)  (1387 words 0 FIXME)
1. [Conveyor-Problems](Conveyor-Problems)  (401 words 0 FIXME)
1. [Conveyor-Mistakes](Conveyor-Mistakes)  (3751 words 1 FIXME)
1. [Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory)  (516 words 1 FIXME)
1. [OPM-Software-Structure](OPM-Software-Structure)  (847 words 1 FIXME)
1. [OPM-Ingestion-Process](OPM-Ingestion-Process)  (2099 words 1 FIXME)
1. [Order-Consolidation](Order-Consolidation)  (1387 words 3 FIXME)
## [Chapter-x-On-Demand-in-the-Book-Industry](Chapter-x-On-Demand-in-the-Book-Industry)  (7 words 1 FIXME)
1. [Evolution-of-the-Book-Industry](Evolution-of-the-Book-Industry)  (919 words 1 FIXME)
1. [Lightning-Source-–-Ingram-Content](Lightning-Source-–-Ingram-Content)  (723 words 0 FIXME)
1. [Misunderstanding-Book-Returns](Misunderstanding-Book-Returns)  (1518 words 0 FIXME)
## [Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface)  (347 words 0 FIXME)
1. [The-Part-Interface---Principles](The-Part-Interface---Principles)  (688 words 0 FIXME)
1. [The-Part-Interface---Overview](The-Part-Interface---Overview)  (328 words 0 FIXME)
1. [The-Part-Interface---Details](The-Part-Interface---Details)  (103 words 0 FIXME)
1. [Traversing-a-Part](Traversing-a-Part)  (185 words 0 FIXME)
1. [Writing-a-Part](Writing-a-Part)  (603 words 1 FIXME)
1. [Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch)  (440 words 1 FIXME)
1. [Writing-a-Part-Wrapper](Writing-a-Part-Wrapper)  (491 words 0 FIXME)
1. [Mutability-of-Parts](Mutability-of-Parts)  (282 words 0 FIXME)
1. [Writing-a-Mutable-Part](Writing-a-Mutable-Part)  (153 words 1 FIXME)
1. [JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)  (875 words 0 FIXME)
1. [Exception-Handling](Exception-Handling)  (297 words 0 FIXME)
1. [Extending-Parts](Extending-Parts)  (817 words 0 FIXME)
1. [Function-Part-Piping](Function-Part-Piping)  (210 words 0 FIXME)
1. [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work)  (220 words 0 FIXME)
1. [Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory)  (735 words 0 FIXME)
1. [Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions)  (269 words 0 FIXME)
1. [Types-and-Schemas](Types-and-Schemas)  (778 words 0 FIXME)
1. [ValueTypes](ValueTypes)  (669 words 2 FIXME)
1. [Technical-Characteristics-of-ValueType-objects](Technical-Characteristics-of-ValueType-objects)  (559 words 3 FIXME)
## [Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work)  (625 words 0 FIXME)
1. [Data-vs-Function](Data-vs-Function)  (541 words 0 FIXME)
1. [A4W-is-a-Portable-Object](A4W-is-a-Portable-Object)  (1065 words 0 FIXME)
1. [A4W-Technical-Structure](A4W-Technical-Structure)  (227 words 2 FIXME)
1. [Making-an-A4W-a-service](Making-an-A4W-a-service)  (223 words 1 FIXME)
1. [Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)  (140 words 0 FIXME)
1. [A4W-Managers](A4W-Managers)  (317 words 1 FIXME)
1. [co-a4w-create-A4wCreator](co-a4w-create-A4wCreator)  (111 words 3 FIXME)
## [Chapter-x-Thoughts-Testimonials-and-Criticisms](Chapter-x-Thoughts-Testimonials-and-Criticisms)  (32 words 1 FIXME)
## [Chapter-x-Autototes](Chapter-x-Autototes)  (163 words 0 FIXME)
1. [AGV-Problems](AGV-Problems)  (300 words 0 FIXME)
1. [Autototes-Requirements](Autototes-Requirements)  (334 words 0 FIXME)
1. [AutoTote-Traffic-Management](AutoTote-Traffic-Management)  (213 words 0 FIXME)
1. [Autototes-Technical-Design](Autototes-Technical-Design)  (716 words 0 FIXME)
1. [Autotote-Prototypes](Autotote-Prototypes)  (55 words 0 FIXME)
1. [Autotote-Prototype-1](Autotote-Prototype-1)  (406 words 0 FIXME)
1. [Autotote-Prototype-2](Autotote-Prototype-2)  (519 words 0 FIXME)
1. [Autotote-Prototype-3](Autotote-Prototype-3)  (396 words 0 FIXME)
1. [Autotote-Sensor-Challenges](Autotote-Sensor-Challenges)  (1020 words 0 FIXME)
1. [Autototes-Motor-Design](Autototes-Motor-Design)  (749 words 0 FIXME)
1. [Autototes-Self-Turning-Wheel](Autototes-Self-Turning-Wheel)  (258 words 0 FIXME)
1. [Autototes-Power-Take-Off-Wheel](Autototes-Power-Take-Off-Wheel)  (223 words 0 FIXME)
1. [Autotote-Charging](Autotote-Charging)  (878 words 0 FIXME)
1. [Autotote-Factory-Initialization](Autotote-Factory-Initialization)  (523 words 0 FIXME)
## [Chapter-x-Conclusion](Chapter-x-Conclusion)  (25 words 1 FIXME)
## [Appendix](Appendix)  (21 words 0 FIXME)
1. [Contents](Contents)  (753 words 122 FIXME)
1. [Contents-Kirby](Contents-Kirby)  (230 words 0 FIXME)
1. [index](index)  (320 words 0 FIXME)
## [Glossary](Glossary)  (1000 words 2 FIXME)
## [Chapter-x-People](Chapter-x-People)  (1 words 1 FIXME)
1. [Kirby-Best](Kirby-Best)  (205 words 1 FIXME)
1. [Bill-Barnes](Bill-Barnes)  (6 words 1 FIXME)
1. [Michael-Johnson](Michael-Johnson)  (5 words 1 FIXME)
1. [Nicole-Woodis](Nicole-Woodis)  (2 words 1 FIXME)
1. [Matthews-Take](Matthews-Take)  (2455 words 0 FIXME)
1. [Dave-Pullin](Dave-Pullin)  (873 words 0 FIXME)
## [Chapter-of-stuff-that-needs-to-find-a-place](Chapter-of-stuff-that-needs-to-find-a-place)  (2 words 1 FIXME)
1. [Value-Proposition](Value-Proposition)  (658 words 0 FIXME)
1. [Frequently-Asked-Questions](Frequently-Asked-Questions)  (3795 words 1 FIXME)
1. [FAQs-Big-Picture](FAQs-Big-Picture)  (750 words 0 FIXME)
1. [FAQs-Making-Money](FAQs-Making-Money)  (578 words 0 FIXME)
1. [FAQs-Smart-Programming](FAQs-Smart-Programming)  (547 words 0 FIXME)
1. [FAQs-Technical-Questions](FAQs-Technical-Questions)  (592 words 0 FIXME)
1. [Kirby-Questions-And-Answers](Kirby-Questions-And-Answers)  (170 words 0 FIXME)
1. [Webinar-Questions](Webinar-Questions)  (664 words 0 FIXME)
## [Chapter-of-stuff-that-is-likely-not-going-to-be-in-the-book](Chapter-of-stuff-that-is-likely-not-going-to-be-in-the-book)  (2 words 1 FIXME)
1. [implementation-notes](implementation-notes)  (14 words 0 FIXME)
1. [Part-Diff](Part-Diff)  (60 words 0 FIXME)
1. [Use-Cases](Use-Cases)  (101 words 0 FIXME)
1. [Changing-Style-Size](Changing-Style-Size)  (1066 words 0 FIXME)
1. [VDY-3D-file-parsing](VDY-3D-file-parsing)  (265 words 0 FIXME)
1. [Converting-Measurements](Converting-Measurements)  (451 words 0 FIXME)
## [Chapter-x-To-Do-List](Chapter-x-To-Do-List)  (548 words 0 FIXME)


## Contents Kirby

The On-Demand Sector for Dummies!

1.	Preface
2.	Introduction – “Creation to Customer …faster”
3.	Terminology
4.	Introduction To the On-Demand Sector
5.	Cold Logic, IBM and Lightning Source
6.	Understanding the two models “On the Shelf” or “On-Demand”
7.	Understanding
      1.	On-Demand
      1.	One off
      1.	Long run
8.	How we got here what are the critical issues? ( what are we solving for?)
9.	The issues in each sector
10.	Why understanding the interactions between each sector is important 
11.	Understanding each sector
      1.	Designer/Brand  Basics
      2.	Product Development
      1.	On-Demand Manufacturing Basics
      1.	Retail Basics
      1.	Apps for work Basics
12.	Historical issues brought forward…just faster!
13.	Understanding the players
      1.	Large Brands
      1.	Medium Brands
      1.	Small Brands
      1.	Independent  Designers
      1.	Design Schools
      1.	Software
      1.	Sewing Equipment
      1.	Singer Pfaff Viking Husqvarna
      1.	Sewbots
      1.	Cutters
14.	The issues young designers face
15.	PaaT
      1.	PaaT’s role and why it is critical
      1.	What Paat Does
      1.	Why open source is critical
      1.	OnPoint Manufacturing 
17.	Mana Corporation
18.	The Apparel market
a.	Retail
b.	Online
19.	What is coming down the pipe
20.	Body Scanning
      1.	High End  Scanners
      1.	Fitness Scanners
      1.	Home Scanners
      1.	Handheld Scanners
      1.	Virtual Scanners
21.	Understanding Fit and ease
22.	Other studies
23.	Market Research
24.	Internet
25.	Internet Marketing
26.	Website Design
27.	Concluding Arguments



















































## index

> Index of files. This page is automatically built on Sat Oct 20 15:05:28 EDT 2018. Do not edit it
1. [A4W-is-a-Portable-Object](A4W-is-a-Portable-Object)
1. [A4W-Managers](A4W-Managers)
1. [A4W-Technical-Structure](A4W-Technical-Structure)
1. [AGV-Problems](AGV-Problems)
1. [Algorithms](Algorithms)
1. [Appendix](Appendix)
1. [Apps-For-Work](Apps-For-Work)
1. [Autotote-Charging](Autotote-Charging)
1. [Autotote-Factory-Initialization](Autotote-Factory-Initialization)
1. [Autotote-Prototype-1](Autotote-Prototype-1)
1. [Autotote-Prototype-2](Autotote-Prototype-2)
1. [Autotote-Prototype-3](Autotote-Prototype-3)
1. [Autotote-Prototypes](Autotote-Prototypes)
1. [Autotote-Sensor-Challenges](Autotote-Sensor-Challenges)
1. [Autototes-Motor-Design](Autototes-Motor-Design)
1. [Autototes-Power-Take-Off-Wheel](Autototes-Power-Take-Off-Wheel)
1. [Autototes-Requirements](Autototes-Requirements)
1. [Autototes-Self-Turning-Wheel](Autototes-Self-Turning-Wheel)
1. [Autototes-Technical-Design](Autototes-Technical-Design)
1. [AutoTote-Traffic-Management](AutoTote-Traffic-Management)
1. [Benefits-to-The-Supply-Chain](Benefits-to-The-Supply-Chain)
1. [Bill-Barnes](Bill-Barnes)
1. [Breaking-the-Chain](Breaking-the-Chain)
1. [Canonicalization-of-Data](Canonicalization-of-Data)
1. [Changing-Style-Size](Changing-Style-Size)
1. [Chapter-1-The-Problem](Chapter-1-The-Problem)
1. [Chapter-2-The-Solution](Chapter-2-The-Solution)
1. [Chapter-3-The-Project](Chapter-3-The-Project)
1. [Chapter-4-Apps-For-Work-in-the-Garment-Industry](Chapter-4-Apps-For-Work-in-the-Garment-Industry)
1. [Chapter-5-The-OnPointManufacturing-Factory](Chapter-5-The-OnPointManufacturing-Factory)
1. [Chapter-of-stuff-that-is-likely-not-going-to-be-in-the-book](Chapter-of-stuff-that-is-likely-not-going-to-be-in-the-book)
1. [Chapter-of-stuff-that-needs-to-find-a-place](Chapter-of-stuff-that-needs-to-find-a-place)
1. [Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work)
1. [Chapter-x-Autototes](Chapter-x-Autototes)
1. [Chapter-x-Conclusion](Chapter-x-Conclusion)
1. [Chapter-x-On-Demand-in-the-Book-Industry](Chapter-x-On-Demand-in-the-Book-Industry)
1. [Chapter-x-People](Chapter-x-People)
1. [Chapter-x-The-On-Demand-Business](Chapter-x-The-On-Demand-Business)
1. [Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface)
1. [Chapter-x-The-Story-in-One-Page](Chapter-x-The-Story-in-One-Page)
1. [Chapter-x-Thoughts-Testimonials-and-Criticisms](Chapter-x-Thoughts-Testimonials-and-Criticisms)
1. [Chapter-x-TL-DR-For-Software-Engineers](Chapter-x-TL-DR-For-Software-Engineers)
1. [Chapter-x-To-Do-List](Chapter-x-To-Do-List)
1. [co-a4w-create-A4wCreator](co-a4w-create-A4wCreator)
1. [Construction-Information](Construction-Information)
1. [Contents](Contents)
1. [Contents-Kirby](Contents-Kirby)
1. [Converting-Measurements](Converting-Measurements)
1. [Conveyor-Mistakes](Conveyor-Mistakes)
1. [Conveyor-Problems](Conveyor-Problems)
1. [Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects)
1. [Data-vs-Function](Data-vs-Function)
1. [Dave-Pullin](Dave-Pullin)
1. [Early-Adopters](Early-Adopters)
1. [Economics-of-Robots](Economics-of-Robots)
1. [Economics-of-Software](Economics-of-Software)
1. [eco-systems](eco-systems)
1. [Evolution-of-the-Book-Industry](Evolution-of-the-Book-Industry)
1. [Exception-Handling](Exception-Handling)
1. [Extending-Parts](Extending-Parts)
1. [FAQs-Big-Picture](FAQs-Big-Picture)
1. [FAQs-Making-Money](FAQs-Making-Money)
1. [FAQs-Smart-Programming](FAQs-Smart-Programming)
1. [FAQs-Technical-Questions](FAQs-Technical-Questions)
1. [Frequently-Asked-Questions](Frequently-Asked-Questions)
1. [Function-Part-Piping](Function-Part-Piping)
1. [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work)
1. [Getting-Paid-for-Software](Getting-Paid-for-Software)
1. [Getting-Started-with-Construction-Information](Getting-Started-with-Construction-Information)
1. [Glossary](Glossary)
1. [Hardware-mindset](Hardware-mindset)
1. [Home](Home)
1. [How-Software-Works](How-Software-Works)
1. [How-to-fix-the-Construction-Information-Problem](How-to-fix-the-Construction-Information-Problem)
1. [How-To-Get-Paid](How-To-Get-Paid)
1. [How-to-write-Software-To-Design-Clothes-in-3D](How-to-write-Software-To-Design-Clothes-in-3D)
1. [Humans-in-Automation](Humans-in-Automation)
1. [Ideal-Conveyor-Based-On-Demand-Factory](Ideal-Conveyor-Based-On-Demand-Factory)
1. [IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way)
1. [implementation-notes](implementation-notes)
1. [index](index)
1. [Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory)
1. [Introduction-To-The-On-Demand-Business](Introduction-To-The-On-Demand-Business)
1. [JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)
1. [Kirby-Best](Kirby-Best)
1. [Kirby-Questions-And-Answers](Kirby-Questions-And-Answers)
1. [Leaving-Money-on-the-Table](Leaving-Money-on-the-Table)
1. [Levels-of-Automation](Levels-of-Automation)
1. [Lightning-Source-–-Ingram-Content](Lightning-Source-–-Ingram-Content)
1. [Making-an-A4W-a-service](Making-an-A4W-a-service)
1. [Making-the-On-Demand-Business](Making-the-On-Demand-Business)
1. [Matthews-Take](Matthews-Take)
1. [Michael-Johnson](Michael-Johnson)
1. [Misunderstanding-Book-Returns](Misunderstanding-Book-Returns)
1. [Mutability-of-Parts](Mutability-of-Parts)
1. [Network-Effect](Network-Effect)
1. [Nicole-Woodis](Nicole-Woodis)
1. [On-Demand-is-not-for-Everything](On-Demand-is-not-for-Everything)
1. [On-Demand-Manufacturing-Costs-More](On-Demand-Manufacturing-Costs-More)
1. [On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory)
1. [On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers)
1. [On--Demand-Pipeline-Math](On--Demand-Pipeline-Math)
1. [Open-Product-Licence](Open-Product-Licence)
1. [OPM-Ingestion-Process](OPM-Ingestion-Process)
1. [OPM-Software-Structure](OPM-Software-Structure)
1. [Order-Consolidation](Order-Consolidation)
1. [Our-Small-Problem](Our-Small-Problem)
1. [Part-Diff](Part-Diff)
1. [Potential-Factory-Apps](Potential-Factory-Apps)
1. [Potential-Industry-Apps](Potential-Industry-Apps)
1. [Priming-The-Pump](Priming-The-Pump)
1. [Programming-System](Programming-System)
1. [Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions)
1. [Strategy](Strategy)
1. [Technical-Characteristics-of-ValueType-objects](Technical-Characteristics-of-ValueType-objects)
1. [Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)
1. [Technology-Driven-Opportunity](Technology-Driven-Opportunity)
1. [Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work)
1. [The-Big-Problem](The-Big-Problem)
1. [The-Billion-Dollar-App](The-Billion-Dollar-App)
1. [The-choice-challenge](The-choice-challenge)
1. [The-Digital-Product](The-Digital-Product)
1. [The-Feedback-Loop](The-Feedback-Loop)
1. [The-Garment-Industry](The-Garment-Industry)
1. [The-Incumbent-Dilemma](The-Incumbent-Dilemma)
1. [The-On-Demand-Sectors](The-On-Demand-Sectors)
1. [The-Part-Interface---Details](The-Part-Interface---Details)
1. [The-Part-Interface---Overview](The-Part-Interface---Overview)
1. [The-Part-Interface---Principles](The-Part-Interface---Principles)
1. [The-Picking-Problem](The-Picking-Problem)
1. [The-Production-Process-diagram](The-Production-Process-diagram)
1. [The-RBT-System](The-RBT-System)
1. [The-Role-Of-3D](The-Role-Of-3D)
1. [Traversing-a-Part](Traversing-a-Part)
1. [Types-and-Schemas](Types-and-Schemas)
1. [Use-Cases](Use-Cases)
1. [Utilization-of-Programming-Talent](Utilization-of-Programming-Talent)
1. [Value-in-the-Supply-Chain](Value-in-the-Supply-Chain)
1. [Value-Proposition](Value-Proposition)
1. [ValueTypes](ValueTypes)
1. [VDY-3D-file-parsing](VDY-3D-file-parsing)
1. [Virtual-Scanners](Virtual-Scanners)
1. [Webinar-Questions](Webinar-Questions)
1. [We-Can-Do-Better](We-Can-Do-Better)
1. [Why-Java](Why-Java)
1. [Why-we-Might-Succeed](Why-we-Might-Succeed)
1. [Writing-a-Mutable-Part](Writing-a-Mutable-Part)
1. [Writing-a-Part](Writing-a-Part)
1. [Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch)
1. [Writing-a-Part-Wrapper](Writing-a-Part-Wrapper)


## Glossary

> Note this glossary is sort of automatically generated (and sorted) from Kirby's glossary.xlsx, omitting internal use only terms.

> fixme: getting a complete glossary ( at least finiding the words, if not the description) and linking the pages to the glossary (and vice versa) should be a delegatable task (and partially programmed).

> fixme: let's make this a glossary and and index - ie refs to the pages that refer to the glossary word.

***

### 2D
generally referring to designing on a flat surface or a flat pattern

### 3D
generally referring to three dimensional display or designing




### Auto tote
a Roomba type transport system that replaces conveyors to transport totes between cutting sewing packing and shipping




### Cloth Characteristics
All the details on a type of cloth - necessary to form lay rules 

### Ease
The distance between the body and the clothes - purely a subjective calculation on how tight or lose a person wants to wear their clothes. measurement and how a person wears their clothes 

### Electronic pattern
a digital version of a paper pattern


### Fit  model
A person ( or form) used for the first pattern of a new design

### flat Pattern
generally a piece of paper used to show the cutter where to cut

### Garment
a piece of clothing


### grading
adding different sizes to a pattern 

### Grading rules
the rules used to increase and decrease the size of a garment - the black magic of the industry - some companies consider this their secret sauce.( which is a little silly as anyone can by a set of their products and measure.

### interface
(in programming) a set of rules by which independently written programs can communicate coherently. (Specifically in Java programming, a named definition of a programming interface, formally written so that a Java compiler and a JVM can enforce the rules.)

### JSON
 a widely accepted standard syntax for character representation of a Name/Value/Type hierarchy  supporting types that can be Object Array String Number Boolean or Null

### JSON Schema
a draft RFC for a JSON schema schema.

### Lay Rules
information about the cloth characteristics - such as grain direction, composition, face up, etc. etc. Could be the first major Super App

### Lectra
Fashion Software company - dominates Europe - many silos

### Lucy
Measuring theory - named after the "first human" -  the thought is that if Lucy was inside you that every measurement to your skin surface would be Lucy plus the measurement 

### Marker
Set of shapes (polygons) of 2D pieces that are to be (“unmade Marker”) or has been (“made marker”) laid out as small as possible length of a given width in accordance with some limitations.


### NV Pairs
Name-Value Pairs; common programming construct in which values are associated with names; eg “size=6”

### NVH
Name Value Hierarchy; name value pairs in which some of the values themselves may be collections of named value pairs, recursively forming a potentially infinite hierarchy.

### NVTH
Name Value Typed Hierachy: an NVH in which the Values are explicitly or implicitly typed – which means it is determinable whether the value is intended to be, for example,  a number, a string, or a complex type such a polygon or a sewn-product.

### Object
A programming concept that models entities (i.e. things) such that any conceivable entity can be modeled.



### order of operations
the sequence in which a garment is sewn together - a key  part of the instructions needed by RBT - currentkly created by the launch team.

### Part
In Paat programming, a specialized Object that implements the Part Interface, that imposes essentially no limitations on the Entities that can be represented.

### Part interface
A programming interface by which independently written programs can communicate coherently, in terms of a named, typed, value hierarchy.



### Piece
Ambiguously used to mean either a single piece of cloth by out of a roll of cloth, or complete garment.



### Recommended RFC
The highest form a acceptance of a practice in the Internet community.

### RFC
Request For Comment. A document that is the crucial part of the accepted mechanism for gaining acceptance of the practice as accepted or recommended practice in eth Internet community.

### Schema
Metadata (data about data) that describes the expected and/or required arrangement of data, such as names and value types in a NVTH. The schema is effectively the T of the NVTH. In modern programming practice, schemas are computer readable (as opposed to human readable textual descriptions), and typically nerdy practice Schemas are written in the language they describe, so there is a “schema schema”.

### Schema Schema
A formal definition (ie schema) of a schema.

### silo
A software program within a suite of software programs - much like excel is part of the Microsoft Office suite. Usually used to describe , a program or suite of programs that DO NOT play nicely with other programs but failing to provide interfaces to enable data to be transferred in and out of the “silo”.

### stp
 A file format developed by PaaT that contains, or can point to, any information ever needed for that garment or object. The file format is a specialization of a WAR; specialized by adding sufficent information to be used in Yorick.


### TLG - the last GUI
A User Interface that is operates on a Name/Value/Type/Hierarchy expressed in JSON, which can, in principle, handle with appropriate behavior any entity.


### Typed JSON
a Paat specialization of the JSON schema that extends 'type' to 'anything', by describing the 'anything' with a Schema.




### WAR file
A specialization of a ZIP file, that contains the data and programs need to run a Web Application in a Web Application Server.


### Yorick
Code name for a STP-aware Server, and a collection of initial STP operators, specificatin a Manager that handles multiple STP including “noun” STPs and “verb” STPs, and applied verbs STPs to noun STPs.





















































































#  People


>fixme
























## Kirby Best

> fixme

Kirby is the president and chairman of Purchase Activated Apparel Technologies and also the chairman of Cold Logic which has dedicated the past 35 years to revolutionizing the book manufacturing, book supply chain and publishing information analysis industries.

He is the past President and CEO of Lighting Source Inc. the worlds largest digital print on demand book manufacturer, and a division of Ingram industries. Kirby was the founder and CEO of Royal Book Manufacturing– A company that optimizes the book manufacturing process for speed, efficiency, and cost. Kirby has served on several boards including the Book Manufacturers Institute. He has written articles for trade journals, published several books and spoken at industry shows worldwide on future trends in the manufacturing and information analysis industries.

Kirby focuses on creating value for the customer through creating fully customizable on-demand and products using the finest material possible.

Prior to his business career, he represented Canada in many world championships. He was the driver of Canada one – the four-man bobsled team– and also participated in the biathlon, speed and freestyle skiing teams for Canada. Biking, Soaring and Polo are his top three sports today. He has four sons– all of which enjoy challenging him at everything.



## Bill Barnes

> fixme. task assigned to Kirby.





























## Michael Johnson

> fixme, assigned to Kirby.





























## Nicole Woodis

> fixme

















## Matthews Take




We live in an on-demand world the way we, especially as Americans, consume, travel and entertain depending upon services and organizations that can give us what we want, when we want it, and how we want it.  




Universally, statistics show that births outnumber deaths by more than 2 to 1 daily, and thus, yes, globally we continue the trend of overpopulating our planet.  The $3 Trillion-dollar global [Garment Industry](https://github.com/apps4work/co.a4w/wiki/The-Garment-Industry) is in great need of adopting the technological advancements in digitization and automation that other global industries have benefitted from for years in order to drive progress and new efficiencies in this industry.  At last check, most people on earth wear clothes and continue to increase the demand for fashion and apparel products.  Whether it be in work wear, haute couture, ready to wear, active wear, maternity, special occasion, children’s wear and the list of segments goes on; of course, some sectors continue to grow faster than others, however, the net/net is: more clothes will be made in the future especially in the this age of consumerism and personalization, but the pressing questions, how, who and what methods will change the luddite mindset that infects this industry and causes it to shy away from the adaptation to existing and new technologies in the market place?  What new methods, technologies and avenues can this industry take to increase productivity, while meeting the specific needs of the ‘new’ consumer as brands, retailers and designers bring and sell clothes in this global market?




 The biggest apparel brands in the world like Nike, H&amp;M, Inditex, LVHM, Adidas, Uniqlo, Hermes, VF Corp. surely understand this and yet essentially all these brands, and virtually all other smaller and emerging brands operate from an inefficient concept to commercialization paradigm that was developed decades ago.




Think this isn’t true?  




Just research, or rather, ask any individual from a design or product development apprentice to an executive at one of these organizations, or similar, how long it takes to introduce a new product to a consumer.  Many companies we’re familiar with work off time horizons between 6-14 mos. and the industry leader in the global enterprise segment is Inditex, where it has been said to be able to get a new product to shelf (not the consumer) in as little as 3-4 weeks, but this is certainly not their entire SKU count.  It is easy to witness [the garment industry designs clothes the wrong way](https://github.com/apps4work/co.a4w/wiki/IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way) Additionally, the caveat with this is the ‘newness’ of the style that is said to hit this time mark (i.e. carryover style - incl. link?).  Related to this, sustainability, environmental awareness and living wage practices are not considered in this equation, and yes, overdevelop and the consequent mark downs at retail, still affect the most prominent of brands, retailers and designers.


[Why does this continue to happen](https://github.com/apps4work/co.a4w/wiki/Why-does-this-continue-to-happen%3F)

(Address why this is?) 




There are several reasons why this design, production and go-to-market model is still in existence and we will take a tertiary look at some of the contributing factors, however, by no means will we fully peel back the onion, so to speak, as surely it will have most crying over the dysfunction that remains in the concept to commercialization chain.  The incumbent technologies that many in this industry employ, and the tragic lack of connectedness between seemingly complementary solutions is one of the driving reasons for this bootlessness.  Instead of driving ourselves into a state of utter melancholy and despair if we dove too far into this quagmire, we will explore a different approach to manufacturing (relying on digitization and automation), that of which has been proven quite successful in other industries and a paradigm that is incredibly popular and pervasive, not only in this country, but around the globe. This model is what is termed the on-demand, just in time, or quick response model (<anchor id="_Hlk524016046"/><ulink url="https://www.youtube.com/watch?v=lkguVjS_WrE&amp;feature=youtu.be">nothing entirely new</ulink>). 




Related to that, it should know that much of the content in this book has been written by ‘2 boomers,’ gentlemen with no foundational apparel industry experience, and a flare for not caring about styles, what’s popular, what isn’t, etc. and perhaps most important, traditional production conventions and norms (especially the existing models that hamstring the industry). This proves to be a strength and on occasion, a weakness.  Both gentlemen evangelized and steered early adopters of the [On-Demand Movement](https://github.com/apps4work/co.a4w/wiki/The-On-Demand-Business)   to create a whole new paradigm in the book printing/publishing industry. The on-demand model that they instituted drove a new market and increased profitability and efficiencies in what was once an extremely slow to move, unprofitable and waning industry.  One wrought with waste, lost profits and dead inventory. 




As someone with experience in both the retail and production aspects of the apparel and fashion industry, I can attest this is not a too far different state of wellbeing, or lack thereof, from the book printing industry before on demand turned it on its ear.  I hear the conversations that swirls around at industry mixers, global trade events, fashion consortiums/shows and the like.  I read agendas for group groveling sessions and seeing the plaguing questions constantly published related to how the industry gets better, faster, more profitable, able to meet the demands of the consumers and so on and so on and so on…  More so, there seems to be so much empty rhetoric on exactly how, who and what truly innovative and connected solutions, both technology and apparel companies, are implementing to bring their products to market in a more profitable and sustainable manner, breaking from this antiquated, cumbersome and destructive model.  Consequently, we all who keep a pulse on this industry, have witnessed the penalties and loss that has been <anchor id="_GoBack"/>suffered, and continues to paralyze many players in this industry, because they have chosen not to evolve their businesses, by refusing to seek out and embrace a more future proof, updated model (that being, producing a garment, once it is sold vs. producing a garment, based on arbitrary forecasts and predictions of some future state of consumer demand for a specified good which may or may not sell at its projected and profitable price point).




Einstein said, “Insanity Is Doing the Same Thing Over and Over Again and Expecting Different Results…” 




Is this damn industry ever going to change, or just keep up with the platitudes?  Is the technology and services that are ‘provided’ to and that the industry is predicated upon ever going to change, be truly innovative?  Will some white knight hackers ever understand the amount of money that could be made to drive disruptive opportunity, and consequently, create applications that will ‘connect’ the disparate tools that all major in emerging brands in this industry use to design, market, produce and sell their products?  Seriously, anyone, anything going to really change the way one day your flip phone was replaced by typing on a phone via a large piece of glass?  Now, that’s change, and who could argue, that wasn’t successful and perhaps influential???




We know and are familiar with the long forecasted, stale products, ‘broken design, produce and hope to sell at MSRP’ model in the fashion and apparel industry.  The brands and retailers that still prescribe to this archaic model benefit from pigeonholing themselves and their consumers into an outdated, and frankly, dead model, however, the upside for them they believe is in focusing on the cheaper aspects of this existing model (mention Supply Chain practices???), and yes, they usually do not pay attention to, or fully comprehend what <ulink url="https://www.investopedia.com/terms/u/unitcost.asp%20">unit cost</ulink> is.  Furthermore, they are risk averse and don’t want to fully pursue the value and increased profits of offering something curated and chosen by the consumer, produced by them utilizing an on-demand methodology.




These are the laggards that are avoiding the subscription economy and the ones who’ll ultimately go the way of the dinosaur in this new age of retail in fashion and apparel.




Also keep in mind again this model of on-demand is <ulink url="https://www.youtube.com/watch?v=lkguVjS_WrE&amp;feature=youtu.be">nothing entirely new</ulink>!  For years thought leaders have talked about driving this type of business model in the global fashion of and apparel industry.  Given this isn’t a completely new concept, it should not be that challenging to fast forward and push the on-demand revolution, as is simply makes some much financial sense in several regards.  Furthermore, it doesn't necessarily require massive venture capital or technology services or a viral marketing scheme, it simply requires identifying the barrier(s) and finding a way around it – we have done this with OPM and PAAT.  And, as the industry realizes that this on-demand model is gaining momentum, which is has in recent years, more lemmings will follow this more profitable and progressive model.  




Although who knows?  If we use history as our guide, something must give, and there will be more reticence in the near future than acceptance, so let’s see and cheer for the innovators who want to modernize and the forward thinkers who want to seize the opportunity and understand the myriad of benefits on-demand can most assured provide.




So, getting back to our main objective, what does on demand really mean and given the claim made above regarding its pervasiveness, where does it, or rather, doesn’t exist?




While they are not to confused, on-demand, from my/our perspective shares its existence thanks in part to both the subscription and sharing economy.  Maybe there will be more on this later, maybe not, either way, back to On-Demand.  Those two other concepts are something for you the reader to think about and consider… 




Have you ever heard of Spotify, Starbucks, Hulu, StitchFix, Grub Hub, Pandora, Lyft, Airbnb, TaskRabbit, Netflix and the list goes on…???




Think about the world we live -- you need your dog walked and fed, you want your car washed, you want to listen to a song that was your favorite in high school, you want a custom made latte, someone to mount shelving in your garage, there is an app to enable all of these products and services to be brought to fruition, data stored somewhere to enable this; organizations, individuals and solutions at the ready, with inventories of product and/or data, services to meet your personalized and immediate requests, made and executed upon or delivered specifically for and to you-




BUT, do you really know what on demand means, and if this is so prevalent, then what is up with this industry??? (revisit w/opining later)




On demand means the consumer has the ability to choose a product or service (or create one themselves) from their favorite brand or organization, personalize their order and not be forced to settle for something that maybe isn't personally curated to their tastes or desires.  The concept of on-demand also assumes that the aforementioned consumer receives that good or service in a relatively small amount of time.




Think about it, on demand companies such as Spotify, Grub Hub, Pandora, Netflix, Hulu even your local cable company…what do you want to watch, hear, eat, and so forth?  Think is doesn’t exist, think again!




On demand is also going above and beyond normal customer expectations by making a service or product distinctive and offering new and existing partners and clientele not just what you think they'll want now, but things that you believe they could want available to them in the future – look at the Starbucks model, how many types of lattes, tea, blended drinks, smoothies, etc. can you on-demand order for yourself (86k+ combos)? This mind you started with basic coffee, or to some, brown caffeinated water.  In 1971 Starbucks was created, as a coffee bean roaster, named after a famous character in Moby Dick…they sold no coffee, coffee drinks and the like for the first several years of their existence.




However, about 10 years after their humble beginnings one of the founders of Starbucks hired a marketing guy named Howard Schultz, and shortly thereafter on a business trip to Milan, Schultz had his ‘ah-ha’ moment visiting and watching how cafés there operated.  Then in 1987 the owners of Starbucks decided to sell, Schultz wanted it to drive his vision, consequently raised money (buying SBUX for approx. $3M) on the promise of opening an additional 125 stores in the next 5 years, and well, you know where this goes from here…on-demand, personalized products, sold at a premium price, AND delivered quickly.  AND, if it’s not done right the first time, it will be done however many times till the customer is thrilled to pieces.  How’s that for a foundation to create a <ulink url="https://en.wikipedia.org/wiki/Net_Promoter">NPS?</ulink>




On that note, on demand also has to do with immediacy -- meaning not in an hour or not in 3 weeks you really can't say a service, or a product offering is on demand if you cannot provide what is being demanded when it is being demanded, or can you, and what is a reasonable amount of time based on the good or service you are offering? (Opine answer, 5 business days in this industry)




Before we jump into the benefits this could offer the fashion and apparel industry, let’s go back for a moment and look at the hospitality sector and specifically the restaurant industry.  For the On-Demand provider there's also tremendous value in this because it does not leave enough space or time for a potential customer to look elsewhere for what he or she believes may be a better option than your service and/or product, this gives the on-demand provider a major competitive advantage.  Of course, this presents its own challenges for the vendor.  Think about maintaining inventories of scale, warehousing and the logistics of picking it up and shuffling supplies and inventories back and forth through third parties, the goods and or services which you offer that comprise your value-added offering of being an ‘On-Demand’ business.  Of course, this is considering an ODMing provider will be offering variations, different styles or, let’s say metaphorically, menu items, ordered on demand and in a quantity the end consumer wants.




(What is there was a connected community/ecosystem and/or network where all of these ‘ingredients, being thread, fabric or bread, salmon existed and where accessible)?  Develop this more?




Do you know who consistently lands at the top of the list yearly when America’s best restaurants are rated?




Need to discuss more the TCF model…




***




We are in the process of and then uncovering it we feel that digitization in automation -- this especially in the fashion apparel industry. 




As opposed to, something that is personalized. For now, we'll just talk about so examples would be hospitality industry also 




The most popular restaurant in America 




SUPPLY CHAIN AND INVENTORY STOCK COULD BE MOST CRITICAL FACTOR




COTTON, T-SHIRT- MANUFACTURING EXAMPLE – WTF?!?






## Dave Pullin

I am Dave Pullin and I am weird -- if only because I regard 'weird' as a compliment.

I come from an unbroken lineage of ancestors, many of whom were farmers, including my father, and my siblings, and everybody I knew as a child.

My mother describes my childhood, not in terms of my incessant inclination to take things apart to find out how that worked, but her relief the first time I put something back together so that it worked. (If she knew what I has actually doing her relief should have been that I didn't burn the house down or electrocute myself).

Then I became weird by doing something normal. I went to university and got a degree. I was the first person in my family to do; it wasn't normal.  But for the son of a farmer who didn't finish grade school and a mother who was notoriously bottom of her class, I kinda hit the ball out the park. I went to one top universities in the world - Cambridge - joined the Cavendish Laboratary - one of the Physics departments in the world, and was top of my class in Theoretical Physics. 

I feel a little like Forrest Gump. 
I didn't know the weird looking guy I met on the stairs every day as a result of our synchonized coffee habit until I recognized his picture in the Cambridge Evening News when he won a prize. It was a foreign prize, so it only made the back page. It was Brian Josephson and he'd won that year's Nobel Prize for Physics. 

During my time at the Cavendish, the eight members of department became Nobel prize winners (and, ironically, none since that time). 

I met the guy in a cafeteria whose lack of control over his arms made spaghetti a really bad choice of meal. I encountered him later in life when, as IBM UK's Director of Software I had programmers working on how he would control a computer when he lost remaining small ability to move a finger. They were developing cursor control based on eye movements.

Stephen Hawking's predecessor as Lucasian Professor of Mathematics was, of course, Isaac Newton, so when the department boasts of the achievements of its alumni includes the discovery of Gravity, black holes, splitting the atom, and, interesting for my future career, the invention of computers - Charles Babbage.

Stephen Hawking's successor as Lucasian Professor of Mathematics was another student working for my thesis advisor, Professor Richard Eden. He formulated Super String Theory. I discovered from Richard's autobiography that Richard did not consider him to be his smartest student. Modesty forbids ...

More interestingly, as physics fan, I discovered the Richard's doctorate advisers were Wiener Heisenberg (of the "uncertainty principle") and P.A.M Dirac (of his eponymous equation) and he worked with the famous names of Physics (Einstein etc).

So, under Richard's supervision, I acquired a PhD in a weird combination of economics, computer modelling, statistics and game theory, as a founder member of the Energy Research Group, described in the annals of Cambridge University's Cavendish Laboratory, as "weird for a physics department". 

Having spent most of my time as a PhD students making computers do clever things, I decided to become a programmer as a real job.

So I am a software guy. I started as a programmer, and then worked my way through 'everything software': architecture and design, technical planning, management, product management, direct sales, channel sales, worldwide marketing, corporate strategy, director, VP, general business manager. 

I was the Product Manager for version 2 of the product IBM and Microsoft colluded to monopolize the market for PC operating systems, although they had fallen out before V2 became relevant (at least that's my legal defense). 
I discovered how smart Bill Gates was at writing contracts and how ingrained in IBM was the idea that only hardware mattered. 

And then I became IBM UK's "Chief Microsoft Hater" and learnt at first hand - at the receiving end - the tricks used by Microsoft to arbitrage its monopoly into more monopolies.

I got into offshoring software development before it was fashionable and I discovered, while delighting both programmers and customers, that I could make obscene margins selling really smart super-hard-working programmers in former-Soviet-Union countries. Those programmers later became super-high-paid programmers by, unfortunately,  assisting banks  on Wall Street rob other banks.

And then I became a hands-on programmer again; because I remembered that I started in this industry because I like that making computers do things . As such I bring a fairly unusual perspective on problems - an executive point-of-view armed with a current detailed practical knowledge of the technology that we can use to solve real world problems effectively and pragmatically.

I have a starred first-class honors degree in Theoretical Physics from Cambridge University, and MA, and a PhD in a weird combination of economics, computer modelling, statistics and game theory, as a founder member of the Energy Research Group, described in the annals of Cambridge University's Cavendish Laboratory, as "weird for a physics department". 

In my spare time I oversee the operation of a couple of horse farms run by my daughters, provide technology consultancy for a few small companies, and move dirt.




# f stuff that needs to find a place

> fixme

























## Value Proposition


More than 35 years ago Autodesk developed and introduced what was considered a ‘new’ file extension
called DXF, it allowed their solution AutoCAD 1.0 to communicate with other CAD systems...the last
update to this ‘solution’ was 11 years ago. Still, the FAF industries still rely on this archaic method to
develop their products and it is this type of communication and feckless interoperability between
technologies that is stifling the industry.

PAAT aims to solve this massive issue and all the technology connectivity issues that plague this global
industry. Similar to how the AppStore and Google Play solve problems and empower the smartphone
user, and at large, our world – our model is open and agnostic, and doesn’t necessitate invention of any
new cumbersome, enterprise technologies; this can all be realized through our SmartTechPack , .stp file
format.

Like the downloadable/instantly accessible software application market, we too, are allowing a piece of
software to be put into a space with other software and to function seamlessly and completely, no 1x
API only connections. We are taking this model and constructing an ecosystem for the fashion,
footwear and apparel sector. Today, the myriad of different tools and emerging solutions of the future,
and the benefits of efficiencies and profitably they promise, are severely stifled and in most cases,
entirely negated by the gross amount of dysconnectivity in this global industry. From textile design, body
scanning solutions, product development, production, fabric/color management, supply chain partners,
logistics, e-Commerce and on. The industry has been crippled by importing/exporting routines, analog
processes, essentially, non-interoperability. The PAAT network will create new efficiencies across the
value chain, between disparate solution providers. Our call of inclusivity spans the likes of educational
institutions, brands, retailers, technology providers, environmental and sustainability leaders and all else
in the middle of, or, on the margins of this multi-trillion-dollar industry.

Data is the new currency, the new speed and our era’s most valuable asset. The apparel industry and its
technology constituents have the technology to connect the concept to commercialization chain TODAY;
this could be done now. PAAT envisions leveraging data and organizing it into an all-encompassing
‘name value type hierarchy’ (this is nothing new in the technology software arena, frankly, it’s been
going on for decades). More technically, we have an open source utility (.STP) which is organizing
schemas and sub schemas of different programs. Within this open ecosystem, smart software will
receive a garment’s data and understand through ML (Machine Learning) and AI (Artificial Intelligence)
what else is needed to complete the garment, or even ‘sell’ the garment, through a congruence and
aggregation of all the technology solutions that brought this product to fruition. This will in turn quicken
the production stream, speed development times, address the fit epidemic, drive greater sustainability,
democratize software for the educational sector, digitize and automate this oftentimes antiquated
industry – and more. The productivity gains these connections will foster will revolutionize the FAF
industry.

One of the aspects that makes our effort so compelling is that no ‘new’ software has to be invented.
Imagine this industry no longer being hamstrung with the kludge, inefficient and incomplete data

transfer protocol of the DXF-AAMA, ASTM conversion routine. Furthermore, think of every component
and silo in the concept to commercialization chain, no longer being disconnected, but rather, seamlessly
connected. The key to this is in the creation of a network effect, again a time honored concept. With
data that is securely accessible to programmers and organizations, we can change this industry for the
better and for all; the brands, retailers, technology companies, coalitions, students and all related.

Join us in truly utilizing the existing tools, solutions, programs and technologies of today in leveraging
the data that exists to create a more profitable, responsible, equitable and environmentally conscious
FAF industry; it’s an agnostic and open network which rewards all participants; please gain further
understanding of our mission and the .STP by reviewing our FAQ’s and Technical Schematic below.






















## Frequently Asked Questions

> fixme - this is turning into an awful structure for information. Reader cant find the question let alone the answer.

1. [Big Picture FAQs](FAQs-Big-Picture)

1. [Making Money FAQs](FAQs-Making-Money)

1. [Smart Programming FAQs](FAQs-Smart-Programming)

1. [Technical Questions FAQs](FAQs-Technical-Questions)





[FAQs](FAQs-this subject





1. **What does "deeper level of semantic definition" mean?**
Answer:  Any given part has a set of named properties and each property has a value. The "deeper" level is a
definition of what particular names and types of values are expected for any particular type of Part. For
example, an expected 'name' might be 'color' and the expected value might be a RGB value like #ff
(which is the RGB for 'red'). The "semantics" are that the letters c-o-l-o-r represent what people mean
by 'color' and the value is interpreted as what a screen display means by RGB.





1. **Do you provide all the "deeper levels of semantic definition?**
Answer:  “Deeper semantics,” could be articulated as an infinitely iterative Russian Stacking doll, and there are
potentially an infinite number of interested parties. Rather than attempt to boil an infinite ocean we
have broken the problem into a series of palatable steps:
First where is the “data.” Answer: in the A4W
How can my program read it? Answer: The Part Interface
What does the data available on the Part Interface mean? This means various parts, which,
at a minimum my program can see the name, and the value, and possibly understands what it
means. In many cases names that it does not recognize refer to things it does not need to
understand. For these, obeying the minimal rules of being a good-citizen-program (“Don't touch
things you don’t understand”) will work to limit the complexity and support future extensions
non-disruptively.
For some particular operations, your software will necessarily have to understand the
semantics of some part of the data. We intend to facilitate you and some other software
providers, with the same interest set, coming to a consensus on how to represent those
semantics as a Part for that interest. Or, maybe we have already done it, and you can use what
the consensus determined. The consensus is represented as a Part schema. You are free to
define your own Part schema, but you may be limiting interoperability if you do.
If it turns out that we get more than one Part schema for an area of interest, a program must
be written - essentially, a “wrapper” that converts one to the other. While this may not be a
perfect solution, it is a pragmatic solution in an imperfect world. The critical role of the A4W is
that the questions “how does the converter get control,” “where does the converter get the
data to convert from,” & “where does the converter put the converted data,” all have a simple
answer.

1. **Is there a typical level of effort that can be gauged or estimated to ‘integrate’ SW into the A4W system?**
Answer:  There are two parts in the journey between your data and the A4W, and sizing the effort depends
more on “where” “your data” is.
Example: if “your data” is represented in an XML file. XML represents an object structure with named
parts and values, entirely analogous to the Parts Interface (and to JSON - this is not a
coincidence)! Making your data be accessible over the Parts interface, is a matter of parsing your XML
(Open Source XML parsers are readily available) and mapping the XML parser’s output to the Part
interface. This was just a couple of days work for a programmer new to XML parsers and the Parts
Interface. But now it has been done, and it available as Open Source, thus, reducing the effort for any
other case where data is available as XML. If you accept data as XML, then you already have a parser
that turns that data into a program object structure. It should be relatively straightforward for you to
interface from the Part Interface to your program object structure.





1. **Does an A4W have a User Interface?**
Answer:  The provision of UI’s for A4Ws is expected to be associated with programs that add-value to the
A4W. Basic UIs are provided to get started. There are basic User Interfaces for users to produce A4Ws and
to view, and possibly edit, an A4W. User Interfaces to produce an A4W are line commands that construct
an A4W file from commonly found files, such as a DXF file, and basic classes (Java programs) to handle the
file. This is like the ZIP line command. Instead the ZIP line command could be used to construct an
A4W. User interfaces for consuming an A4W are GUIs that allow the user the see and explore the content
of the A4W. The GUI is available as a desktop GUI (by executing the A4W as a JAR file). A browser based
GUI is available when the A4W is deployed, as a WAR, into a servlet container such as Tomcat or
Glassfish. The line command UI that creates A4Ws inserts default (or improved) classes and files to
create the GUIs for the user to see and explore the content.





1. **Does the A4W have standards, if so, who and how are they agreed upon and created?**
Answer:  The A4W is built on many established standards - such as the ZIP file, Java programming, Open
Packaging Conventions, the JAR and WAR conventions, etc., and uses and supports many data content
standards - such as JSON, XML. Product specification information standards at the Parts interface are
established by agreement and practiced among stakeholders.





1. **How is the A4W accessed?**
Answer:  The UIs provide human access to the content in an A4W. The major direction of the A4W is accessed by
programs. A Java program can access an A4W by treating it as a JAR file (i.e. adding it to the classpath of
the program). More typically, a Program would access A4Ws provided to it dynamically. For example, a
server would be set up to receive A4Ws (to perform some value-added function on them). The
programming that it has access to accesses the A4W and “listens” for new A4Ws being deployed and then
reads the content using the Parts interface.





1. **Where is the A4W hosted and who maintains it?**
Answer:  Each A4W is a file and can be kept wherever a file can be kept: on a disk drive, on a thumb drive, on a
file server, attached to an email, etc. When it is being manipulated by a program it would typically be
kept in a server running a Web servlet container. Note that a “server” doesn’t necessarily mean a big
computer. A $35 Raspberry PI happily runs Tomcat. But if the A4W calls for Photo-realistic rendering you
may need more horsepower.





1. **What Web servlet containers are there?**
Answer:  (See Web Container - Wikipedia)
Open source Web containers
Apache Tomcat (formerly Jakarta Tomcat) is an open source web container available under the
Apache Software License.
o Apache Tomcat 6 and above are operable as general application container (prior
versions were web containers only)
Apache Geronimo is a full Java EE 6 implementation by Apache Software Foundation.
Enhydra, from Lutris Technologies.
GlassFish from Oracle (an Application Server, but includes a web container).
JBoss Application Server (now WildFly) is a full Java EE implementation by Red Hat Inc., division
JBoss.
Jetty, from the Eclipse Foundation. Also supports SPDY and WebSocket protocols.
Jaminid contains a higher abstraction than servlets.
Payara is another Application Server, derived from Glassfish.
Winstone supports specification v2.5 as of 0.9, has a focus on minimal configuration and the
ability to strip the container down to only what you need.
Tiny Java Web Server (TJWS) 2.5 [1], small footprint, modular design.
Virgo from Eclipse Foundation provides modular, OSGi based web containers implemented using
embedded Tomcat and Jetty. Virgo is available under the Eclipse Public License.
Commercial Web containers
iPlanet Web Server, from Oracle.
JBoss Enterprise Application Platform from Red Hat Inc., division JBoss is subscription-
based/open-source Java EE-based application server.
JRun, from Adobe Systems (formerly developed by Allaire Corporation).
WebLogic Application Server, from Oracle Corporation (formerly developed by BEA Systems).
Orion Application Server, from Iron Flare.
Resin Pro, from Caucho Technology.
ServletExec, from New Atlanta Communications.
IBM WebSphere Application Server.
SAP NetWeaver.
tc Server, from SpringSource Inc.

1. **Are there redundant solutions in the A4W (multiple providers of CAD, PLM, etc.)?**
Answer:  Many competing solutions exist within the A4W framework and possibly within a single A4W. The goal
of the A4W is to enable competing solutions to have the data available so that they can compete, and
provide value, and get compensation in relation to the value provided.





[FAQs](FAQs-this subject





1. **Is there a developer community for and to support A4Ws?**
Answer:  Yes, we have begun to build and support that community.





1. **What happens if somebody maliciously replaces my registration in an A4W with their own registration ID? Do I lose money?**
Answer:  No, he creates an A4W that cannot be manufactured. Your registration ID (and the A4W ID, together)
identifies the secret that’s stored in the vault. It is the secret, not the ID, that is necessary to
manufacture the A4W. If one replaces it with their own ID, and references their own valid secret, that
means your value-add has been “out-bid” - the customer has decided that your value-add isn’t worth
what you charge, and that individual has developed the A4W in a different direction. This makes the
individual your competitor, not someone nefarious.





1. **How are my company’s solutions monetized with A4Ws?**
Answer:  A4W’s are commercialized once a product is made and consequently each ‘lending’ vendor that has
contributed their specific data to this resultant process will be remunerated.





1. **Who determines how much my company gets paid?**
Answer:  You do. You set the price for your contribution; but, as in any market, the buyer decides whether to
pay the price you ask or forgo the benefit you provide.





1. **If a SW company releases bug fixes, new versions, etc. are there any repercussions with existing integrations into the A4W?**
Answer:  No. An A4W physically contains some data and programming, and it can reference other data and
programming that is not physically in the A4W file. That which it physically contains (including any bugs)
remains unchanged until some action, such as rebuilding with new classes, happens. (i.e. Applying a bug
fix). That which is not in the file, is in some server somewhere on the internet and changes when that
server changes it. An integration can mean creating A4Ws that reference a particular server (by placing
basic or custom classes in the A4W). Those A4Ws depend on the server and the interface to the server
remaining in existence. It is easy to write a program that can “save as an A4W” to “final values” in an A4W,
so that the dependency on things that might change, is removed (and also the ability to change when
things change is removed - one can't have it both ways).





1. **Are there “Versioning” issues w/A4W’s?**
Answer:  An A4W is a particular version of that A4W, and contains standard classes of a particular version. An
A4W that is refined by a program can be considered a latest version of the A4W. Think of this like editing a
file. You can edit the file and save it, or you can make a copy and edit it, you can edit it and save it with a
new name (“save as”). All of these operations can be performed on an A4W. (“Can be” because it’s up to
the Editor program as to whether it offers these functions). The “standard classes” in the A4W would
have the current version of those standard classes that are available to the program that is doing the
“save” or “save as.” Thus, it is possible to replace old versions of the standard classes, or with custom
versions of them. When an A4W is deployed at a server, the standard classes and the A4W “concierge”
classes in the server, recognize the version (and other attributes of the A4W) and may choose to wrap the
incoming A4W to make it behave differently. For example, the Concierge classes may recognize a V1 A4W
being deployed on a server that expects only V2 A4Ws, and, therefore, wrap the V1 A4W in a PartWrapper
that makes the V1 A4W look like a V2 A4W.





1. **What industry consortiums, governing bodies, etc. support the A4W protocol?**
Answer:  We are currently engaged with many of the leading technology providers in the industry and will be
adding to this network and releasing partnership updates regularly.





1. **What makes the A4W framework specific to a Garment?**
Answer:  Nothing, except for agreements on specific deeper semantics. For example, if the A4W contained the
specification of a helicopter rotor blade, it needs additional semantics than for a cocktail dress, but the
same A4W/Part Interface works for both.





1. **The A4W seems more complicated than early “standards.” Why isn’t it just a file (like a DXF file or a ZIP file or a Word doc or an XML file or a JSON file or a HTML file)?**
Answer:  Firstly, it is a file, but it is reasonable to say that it’s not “just a file.” The principle difference is that an
A4W contains “programming.” That difference, and other differences, are because software engineers
have learnt a lot about handling data in the decades since “standard files” first became commonplace.
“Files” used to be compact, often binary and therefore cryptic. This may have been shortsighted, but
certainly fitted the cost of computing back in those days. The cost of storage, transmission, and
processing is now, quite literally and without hyperbole, multiple millions of times cheaper than it was a
generation ago. So back then information was packed as tightly as possible. Remember all that money
we saved in the 1980’s by not storing the first two digits of the year, and then spent in the 1990’s
preparing for Y2K? By consuming extra storage and processing - now virtually cost free - the data can be
far more self-describing, which means programs can be more robust and accepting to changes.
Programs can, for example, locate the information they want, without being confused by information
that has changed since the programming was written. They can often harmlessly ignore information
they don’t understand, and/or they can handle the information using its self-description. The ultimate
flexibility and future proofing is “programming.” The data in the file comes with its own guardian.
Instead of a program looking into the file to find the data value that it needs, it asks the guardian for the
data value, and the guardian knows where it put it, and the requesting program doesn’t care. That
guardian can be a simple standard guardian that looks into a “standard file” (that’s also in the A4W), or a
special one that looks into a “private file” or a Smart program that knows how to compute the data, or
one that knows some server somewhere on the internet to get the answer from, or any other way of
getting the answer in the future. Almost no one actually looks inside a file -- if they did an individual
would see zeros and ones, because that’s all there is inside a computer. They look at it with a program,
and they see what the program chooses to show as the presentation of the file. A ZIP file is actually
quite a complicated file format, but as far as most people are concerned it is something that is made
(from files and folders) by the “zip” program, that can be made back into files and folders by “unzip,”
and viewed as if it were files and folders by Windows Explorer (for example). An A4W can be made using
“zip,” opened by “unzip,” viewed as files and folders by Windows Explorer, but that’s not the best way
to do it. A4W’s come with programming that knows how to look at what’s inside the A4W and show
people. The program is inside the A4W (at least to the extent that there’s enough to connect to
something else, that you have, or somewhere on the Internet).





[FAQs](FAQs-this subject





1. **How does the A4W compare to the Web?**
Answer:  The WEB came about because of a relatively simple technical innovation, built upon a strong existing
infrastructure. The infrastructure was “the internet” (which existed before “the Web,” and the
innovation was the definition of “how to ask for information” i.e. the HTTP protocol”), and “how to
supply information” (i.e. the HTML file format). These two definitions have had a noticeable effect on
the way humans distribute and obtain information. The A4W wants to do the equivalent, but not
expressly for programs distributing and obtaining product specification information, but also for
providing a programming interface (The Part Interface) that answers “how to ask for product
specification information” and “how to supply it.”





1. **Why is the A4W compensation program changing the world of Software?**
Answer:  Software delivers enormous value. Much of the value created in the last forty years is critically
dependent on smart software to turn dumb machines into enormously useful devices. Software is a
product like no other. It is created by a uniquely powerful intellectual process, but can be copied,
distributed, and used at essentially zero cost. It is the most extreme form a leveraging the human brain
to date. Yet, never in the brief history of software has there been an economic model that rewards the
creators of software in relation to the value delivered. The mechanisms by which the producers of
software get paid are invariably some form of trick. The level of compensation is essentially dependent
on how good the ‘trick’ is. The biggest payoffs come from monopoly rents from the likes of IBM and
then Microsoft, by tying software prices to established monopolies. At best, the appropriation of
payment for the software was at the expense of destroying the unique physical properties of software -
dongles that prevented the copying, distribution and free execution of the software. The internet era
brought those physical properties to the fore, but came up with no better compensation model than
advertising revenue. And then there’s a slew of tricks like services, lock in-subscriptions, trialware, foist
ware, all the way through to paying for software with involuntary disclosure of your confidential
information, and potentially, identity theft. The Open Source Software movement did wonders for
software development and the development of the Internet, but has, in practice, and in spite of the
intentions of the instigators, set the price of software at zero. The A4W compensation does that - to a
reasonable approximation (and only for a software that adds value to the Making of Things) - by tying
the payment for the software to the production of something.





1. **How is the price of a garment manufactured and an A4W determined?**
Answer:  Software (e.g. a retail website) that is offering the garment for sale can query the PAAT Vault for the
cost of a particular item. The retail site submits an A4W and gets back a costed A4W.





1. **What does the vault do to make a costed A4W?**
Answer:  The PAAT Vault determines the cost by examining the A4W that represents the garment to determine
each of the contributors to it, and consults the registration information for each contributor to find the
compensation rules set by that contributor. In a simple case, each compensation is a currency value and
the PAAT vault adds them up to get the “design cost.” More complicated cases require more
computation than just adding, but in principle, it’s the same (and computers are proficient at
computation).





1. **What about manufacturing costs?**
Answer:  PAAT allows registration of manufacturing software and produces a manufacturing quote as output.
That means the Smart Software that runs in the vault takes an A4W as input and produces a
manufacturing quote as an output which it stores in the A4W.





1. **What does a costed A4W contain?**
Answer:  In the simplest case, it is the original A4W and a price. In the general case, the costing may contain
options, such as prices for several manufacturers, possibly with different prices for different delivery
times, or different fabrics, etc. It also includes a breakdown of the costing of the design and
manufacturing costs.





1. **What information beyond the price, such as the breakdown of the costing of the design and manufacturing costs for?**
Answer:  To enable a retail, vendor, merchandizer the ability to offer the purchase choices based on prices.





1. **Must the retail website disclose the breakdown?**
Answer:  No, the website can do anything it chooses, however, the customer doesn’t have to use that
particular website.





1. **What is the Return Policy for a garment manufactured from an A4W?**
Answer:  The Return Policy is part of the T&C’s for the registered software.





[FAQs](FAQs-this subject





1. **Isn’t it quite complicated if different suppliers chose different T&Cs?**
Answer:  It is reasonable for suppliers of certain functions to make different business decisions. For example, a
supplier of software that promises to fit a dress to your avatar, might assume the risk of the
manufacturing cost of the dress if it doesn’t fit because the calculated measurements were wrong,
whereas the dress manufacturer might guarantee that the dress they manufactured measures to the
dimensions that they were given. Additionally, markets self-organize, and will organize around the
simplicity vs. the control that customers want. It is our intention to make a market, not to dictate a
market. For example, a retail website chooses how much they expose and how much they add value by
simplifying this process. For example, Amazon guarantees certain return policies regardless of their
supplier’s policies and/or mandates certain policies from their suppliers.





1. **Are you expecting every manufacturer to become a software company?**
Answer:  No. No more than every account that uses a spreadsheet is “a software company.” Smart software
companies will provide manufacturing costing and bidding software that can be configured to the
parameters of a particular manufacturing unit.





1. **How does the A4W help a low-labor-cost low-tech manufacturer?**
Answer:  At the very least an A4W provides an organized way for a low-tech manufacturer to receive
manufacturing specifications, with no more than a browser. An A4W can be uploaded to some other
providers A4W and it immediately becomes available for viewing. We expect that there will be A4W
storage providers providing value added services catering to these types of manufacturers.





1. **What else is there, I still have questions, can I submit my additional inquiries somewhere?**
Answer:  Yes, please visit us at PAAT to submit additional questions, and feel free to share your thoughts and
ideas while you’re there.






***























## FAQs Big Picture

Apps For Work make it as easy for you to solve your problems on work computers as it is to solve problems on your phone.





1. **What does A4W stand for?**
Answer:  A4W = Apps For Work.

1. **What does STP stand for?**
Answer:  STP = Smart Tech Pack. This is a term we used in the development of this project. We changed it. If that interests you, See why [here](History-of-the-name), but the short answer is that people get "I have an App for that".


1. **What is an A4W?**
Answer:  A4W is a [machine-readable (and machine-processable) file](An-A4W-file) that contains access to all information required for any component of a garment – all the way from design to retail, and is executable on a Web Application Server.





1. **Is the A4W new and revolutionary software?**
Answer:  No, it utilizes the [existing tools of today](Programming-System) and, from the Point-Of-View of the garment industry, is simply an evolution to the existing tech pack. 
It is
straightforward application of well-known, and somewhat commonplace, computer
technology. 
It applies smart software to the manufacturing of products and is creating an open market
for such software.

1. **Is an A4W the same as an App for my phone?**
Answer: It is not identical but it is very very similar to a App for an Android phone, but it runs on a server like the computers you use at work.

1. **Can an A4W run on a phone?**
Answer: yes, but you probably wouldn't want to. More likely you would "see" the A4W as an icon on your phone's browser, while the real meat was running on a server. (or "in the cloud" as we say nowadays, or "on the mainframe" as we said when I was young. Welcome to an industry powered by rebuzzwording.). You may not realize that your phone is  far more powerful than what we called "the mainframe" or it runs substantially the same software as "a server" or "the cloud".



1. **Is the A4W similar to a repository or gateway where someone’s software input can be translated and utilized by another software company’s solution?**
Answer:  An A4W is a repository in that it can hold the information, but it is also a gateway in that it knows how
to retrieve any information it needs. That's why it is executable. Ideally, the data can be utilized, without translation, by another
SW company’s solutions, but if translation is needed, the programming inside the A4W knows where to
find and invoke a translator for such.





1. **What do we have to do to make our SW tools integrate and communicate with the A4W?**
Answer:  This is done utilizing Java programming, the [A4W structure](Chapter-7-Apps-For-Work) and [the Part Interface](Chapter-6-The-Part-Interface), and [A4W Managers](A4W-Managers)





1. **What types of organizations can use, consume and integrate to an A4W?**
Answer:  Organizations that can add value to any part of the ideation, product design, technical development,
manufacturing, marketing and selling of apparel will see a financial benefit. See [Early Adopters](Early-Adopters).





1. **Who would want to join the PAAT Partner Network?**
Answer:  Any company that wants to generate additional revenue. For example, CAD/CAM companies, 3D
virtualization & related content solution providers, fit & scanning technology enterprises, PLM, SCM,
ERP, manufacturing orgs, mills, dye companies, etc. Also, independent technologists & app developers
that can help drive new development and shopping efficiencies in this global market.





1. **Does it cost anything to join PAAT and the A4W community?**
Answer:  No, access is open and free to all who wish and can integrate and contribute to the A4W community.





1. **How does one join PAAT and the A4W community?**
Answer:  An organization or programmer can freely download the project (the interfaces, and support
software) from GitHub, and can contribute to the project on GitHub if they wish, and can use the
interfaces and support software to create A4W compliant “smart software” - without any formality or
cost (one can always find out more at http://www.paatinternational.com.)) Any Smart Software developers
that wish to participate in the PAAT compensation program (i.e. get paid per unit produced) need to
register at http://www.paatinternational.com (free) so that PAAT knows where to allocate the appropriate
funds. A company must also designate their associated price and T&Cs (so that PAAT knows how much
to charge) and the partner must also register each A4W and their associated secret (key) for that
A4W. This way PAAT will know which A4W’s accrue payments for a software/partner provider (so that
PAAT will permit manufacturing only upon payment).






















## FAQs Making Money

1. **How are my company’s solutions monetized with A4Ws?**
Answer:  A4W’s are commercialized once a product is made and each “contributor” to that product is
remunerated.





1. **Who determines how much my company gets paid?**
Answer:  You do. You set the price for your contribution, based on the business value you believe it provides;
however, as in any market, the buyer decides whether to pay the price you ask or forgo the benefits you
provide.





1. **Can people use my software without paying?**
Answer:  Conceivably, however, they can’t make a product that your software helped specify unless they pay.
The A4W framework is for software that adds value to the specification of a product. If a user of your
software doesn’t result in a specification that any one wants to produce, then no payment is made.





1. **Why should I take the risk that my software might be used when I may not get paid?**
Answer:  Why should a user take the risk of using your software when it may not produce anything of value?
The A4W framework takes advantage of the fundamental cost dynamics of software: it costs essentially
nothing to copy, distribute and execute, while creating a no-risk situation for the user, encouraging
users to try your software, guaranteeing for them no cost unless it does something they value.
However, it could add to services revenue if that’s an objective for your organization.





1. **How secure is the A4W (TCP/IP, tokenization, etc.)?**
Answer:  Security is an important topic, and there’s no silver bullet. The A4W is a file, and it contains
programming, using network communications, and it references a secret that relates to making money.
It is therefore a target, in the same way that all files, programming and secrets are a target, and can be
defended against using the same ways. A4W files, and the programming inside, can be “signed” so that
the source can be authenticated (in the same way that device drivers or Smartphone Apps are signed),
and secrets are protected in servers the same way that banks protect bank account information.
Transmissions are protected cryptographically in the same way as using a browser to send money
through your online bank.





1. **How does the A4W work if I want to buy 100,000 garments?**
Answer:  While we expect human nature and technical capabilities will drive us towards bespoke products that
reflect human uniqueness, there will still be long-run manufacturing, and therefore the question is
reasonable. We expect long-run manufacturers to participate in the A4W framework, to bid (using smart
software) on manufacturing for companies that require high volumes, and to provide T&C’s that are
favorable for those volumes.





1. **Is the A4W/PAAT Interface proprietary property (Patented or copyrighted).**
Answer:  No, except that we use copyright to ensure that partners abide by the framework, in the same way
the Open Software software does (copyleft). see [Open Product Licence](Open-Product-Licence)





1. **What are the foundational software languages necessitated to join the PAAT network and
integrate with an A4W?**
Answer:  The [foundational technologies](Programming-System) we use are the Java Virtual Machine (JVM), for which the moist used programming language is Java, and the ability to execute a Java web application in a server (specifically a Web container such as
Tomcat), and the Internet (the connect between computers that invoke from one computer, programs
that run on another). Implementations are likely to use other commonly known web oriented
technologies - such as JavaScript, HTML etc., SQL and so on.
























## FAQs Smart Programming


1. **Is it basic or advanced Java?**
Answer:  To get data into your Java program, or, from your programming into an A4W is fairly basic Java
programming. [What you do with your data is the hard part](Priming-The-Pump), and may well be advanced programming but that entirely depends on how difficult your data is to get at.
We cannot eliminate that difficulty, and you may or may not want to. See [Strategy](Strategy) and [The Incumbent Dilemma](The-Incumbent-Dilemma). 
That's the point of the A4W: to eliminate getting and putting the data as a problem, and let programmers
spend their efforts on the important work - doing smart things with the data.








1. **What does it mean to do ‘smart things’ with data?**
Answer:  Any product starts as an idea. Before that idea can be turned into a product, the idea must be refined
into precise specifications. That means the idea is captured as data, and then that data is added to or
changed. The additions and changes may be directed by professionals applying their expertise, by
designers expressing flair, or by purchasers making choices, through the GUI of a tool. In that case, the
“smart software” is the tool that helps the person perform the specified action(s). In other cases, the
smart software will perform operations without human intervention. For example, it may take and add a
photo realistic rendering of a product, or the instructions for manufacturing the product using a
particular tool, or re-sizing the product to fit a person, or verify that the product conforms to safety
regulations, and so on.





1. **Does the programming have to be Java?**
Answer:  Yes and no. Some of it must be Java as Java is the way into and the way out of the A4W. And the A4W
physically contains some programming (this must be Java as well).





1. **How can I use non-Java languages?**
Answer:  It’s easy, all one must do is use Java's Native Interface (JNI) to connect other languages.





1. **Why Java?**
Answer:  We chose Java because it is the "portable language of the internet" and the A4W is portable. see [Why Java](Why-Java).





1. **What does "portable" mean?**
Answer:  The A4W can be treated as a file - stored, copied, attached to an email, etc. It can be used by the
receiving system if it has some commonly available Java infrastructure. See [A4W-is-a-Portable-Object](A4W-is-a-Portable-Object)

3.6 : What does "used by the receiving system" mean?**
Answer:  This means that the content can be viewed, and possibly edited, by a human, and read by a program.





1. **Can an A4W be used by a machine for reading or editing?**
Answer:  Yes, that's the whole point. As machines and factories become more and more automated this is going to become critically important.
This will be a major factor in increasing accuracy and reducing time to market.





1. **What does my Java programming have to do?**
Answer:  To use data from an A4W your program must open the A4W `A4W.open( uri_of_stp );`, and read the
content by reading the Parts Interface. To make your data available to other A4W users, your program
must `implement co.a4w.api.Part`.





1. **What's that stuff that looks `Like this`**
Answer:  That is the exact Java you must write (plus the typical "housekeeping" Java that any
Java programmer knows).

























## FAQs Technical Questions





1. **What is the Parts Interface?**
Answer:  The Parts Interface is a very generic API for reading an Object structure. It reads a [Name Value Hierarchy](Everything-is-a-NVH) by asking for the value of something by name, or asking the list of names that it can ask about.





1. **What is an Object?**
Answer:  "Objects" are the basic unit of data and programming in most modern programming systems.
Different systems use slightly different terminology, but it all comes down to much the same thing. The
Object structure used by the Parts interface exactly matches the JSON data structure. An object consists
of a set of named properties, and each property has a value, and the value can be a single value or an
array of values, and each value can be a primitive or an Object.





1. **What is a primitive value?**
Answer:  A primitive value is one of a String, Number, Boolean (True/false), or null (has no value).





1. **What is an Object value?**
Answer:  See answer to "What is an object" above; this is a recursive definition, so that objects can contain
objects which contain objects, potentially to infinity, but until every property is a primitive.





1. **What is a Part?**
Answer:  A `Part` is what we call the Objects within the A4W, to distinguish them from Java Objects in general. A
Part is an Object that implements the `Part interface`, and the Part interface defines the specific methods
(subroutine calls or functions) that a program uses to ask a Part about what it contains.





1. **What is the "whole" called that is made up of Parts**
Answer:  This, too, is also called a Part. We do not need an additional word for it because there's nothing
different about a "Part that is a whole" from any other Part. For example, "a Part that is a whole" may
find itself as a Part of a bigger whole. For example, a Part that is a top (whole) and a Part that is a pair of
pants (whole) may become two parts of a Pant-suit Part, a whole. And a Part that's just a Part of a whole
may get broken out and become a whole onto itself.





1. **If the Part Interface data structure matches JSON, why not just use JSON?**
Answer:  This is because JSON isn't programming, it is just data. The goal is to have programs that do smart
operations on data, so software must get the data into a program. If the data where in JSON, every
receiving program must parse JSON into a programming object structure -- which is not a big deal -- and
every sending program would have to create JSON - which is also no big deal -- except that converting to
JSON and converting back from JSON adds up to an unnecessary, and heavyweight detour between two
programs that want and have a simple data value. See [JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)





1. **Do you use JSON at all?**
Answer:  Yes. Any implementation of the Parts Interface can be "serialized" into JSON. That means the current
values of all objects (and objects inside, etc.) are constant values. This is useful for communications (e.g.
between a webserver and a browser), but it loses the benefit of the programming being able to decide
values dynamically.





1. **What does a "Part" really represent?**
Answer:  What a “Part” represents is decided by the programming, and deeper levels of semantic definition.
For example, a Part may represent a garment, and the Parts inside the garment may represent the
pieces that make up the garment.
























## Kirby Questions And Answers


### Your process is automated from order through shipping the completed garment. Tell us about that technology.
[answer](Levels-of-Automation)


  

### On-demand is not really about moving entire production runs out of Asia to the U.S. How should we be thinking about this model?
[answer](On-Demand-is-not-for-Everything)

  
  

### For some people listening, I’m sure they’re thinking producing in the US has to be more expensive and therefore not something they can entertain. Can you tell us what they’re missing with that assumption?
[On-Demand-Manufacturing-Costs-More](On-Demand-Manufacturing-Costs-More)




### You are working with about 50 brands that you create and fulfill e-commerce orders for on-demand. Tell us about your factory setup, capabilities and capacity
[answer](Chapter-5-The-OnPointManufacturing-Factory)

  

### Your business is ideal for online orders and consumers’ demand for instant gratification. Tell us how it works? 

  

### Your process is automated from order through shipping the completed garment. Tell us about that technology.

answer [Levels-of-Automation](Levels-of-Automation)
  

### On-demand is not really about moving entire production runs out of Asia to the U.S. How should we be thinking about this model?
anwer [On-Demand-is-not-for-Everything](On-Demand-is-not-for-Everything)

  
  













































## Webinar Questions

Webinar Questions

1. You are working with 50 brands, tell us about your factory set up capabilities. 
	1. Thanks for including us!
	1. We divide the apparel business into two models:
		1. You are either making inventory to sit on a shelf
		1. Or you are making it on demand for your customer
	1. A lot of talk about micro factory/sample room—This is a serious high-volume business—Not a toy! We currently have 30 million SKU’s (and expect to be at 50 million by the end of the year) and when fully staffed—2 STD 6 Panel Dresses/ a minute! 
	1. The biggest challenge is setting up a product—You have to be very accurate. Gerber 8.5/2 Samples/Order of Operations- Its easy, but it takes time.
	1. Understanding that on demand starts with the designer and must go through to the customer is not just manufacturing—What will make this model even more competitive is when we can optimize from beginning to end. It is not particularly hard or complicated—we just have to think about it differently than we did 100 years ago. We basically compare what we did a zillion years ago—now it is time to rethink it and those that do will win.

2. Your business is ideal for online orders and consumer’s demand for instant gratification?
	1. Our business is ideal for online orders, but we also feel that as retail changes it also works perfectly—We believe the “store of the future” will be much more—you go to a store, pick your style, (feel it, touch it, maybe try on a sample size?), personalize it, order it, and it arrives the next day—exactly how you want it. That’s value that everybody wants. 

3. Your process is automated from order through shipping. Tell us about the technology.
	1. We have a saying, “if we touch it, we have lost money.” Everything has to be automated. So, our system; we developed in house. Here is how it works—
              1. it takes the order online—sends to the cutter—then there are 2 buckets, one with type of cloth and a second with the color of cloth.    
              1. Accumulate orders until ready
              1. i.) Is this in the right place? 
              1. In the morning the cutter 
              1. The Gerber Virtek Laser System shows on the table. Pull out 23 yards 8” of this type of material in this color. 
              1. The Gerber 2500 (robotic arm) cuts all the premeasured pieces. 
              1. The laser system points out each piece (in reverse sewing order)—it is then put in a tote and on the conveyer (RBT) system (which was inspired by the Ford- In Line System). 
              1. In line is the most efficient for a single product but takes weeks to change over. With our conveyer system we can (and do) change over every 1.5 seconds. Type of equipment needed: single needle (15), color of thread (white thread 8), type of operation (i.e. left sleeve, for Taylar Leigh dress)—4 sewers highly qualified sewer or that                                                         
1. Which one will get through the fastest? (i.e. Sally only has 2 totes.)

4. On Demand is not really about moving an entire production run out of Asia. How should we be thinking about it?
	1. Either/and model meaning not one or other
	1. Testing
	1. Fill In 
	1. Spikes in demand- new color

5. For some people thinking “costs” in the US are more expensive. What are they missing with that assumption?	
	1. Two answers: 
		1. I would start by saying value—Focus on the value you can bring your customers by giving them what they want. I believe the industry leaves money on the table—Let them choose what they want, how they want it, in the color they want, etc. etc. 
		1. Yes, costs are super important but it’s not fair to do them in isolation. Cost of manufacturing is just one. Transportation, duties, taxes, cost of $$$, warehouse, multiple handling, returns, mark downs, to say nothing of people’s time, minimum run lengths, and risk management. 














































## How to screw Your Company and Retire

If you an executive in an American company, your self-interest is most likely tied directly or indirectly to the short term profits of your company. It may be your bonus plan, or your share options, or may be in your performance plan ("close 1000 customer issues") - set by your boss who has share options.

If your company is an established incumbent in a market, the way to succeed is to listen to your customers - the ones who are providing the income that pays your salary and leaves the profit the stock market demands.

This works wonderfully well in an unchanging market, but determining your company's future by the present needs of your past customers is the road to extinction when the market makes an abrupt change. The distribution your customers on a scale with bleeding edge/early adopters or one end, and laggards on the other end is a bell curve with most customers in the safe place in the middle of the pack. It will take so much for time for a significant body of your customers adopts the market shift, that your response to it will be too late.

I had a front row seat for this drama.

I tried to persuade the IBM hardware executive that IBM software has to do more than support his hardware. 
I tried to persuade Mainframe executive that mainframes and PC's need to be present a seamless interface to the users.
I tried to persuade the IBM mainframe software executive that mainframes had to become 'servers'.
I tried to persuade the IBM networking executive that the future was "the internet" not IBM's Systems Network Architecture.
I tried to persuade the IBM software executive that the future was Open Systems not IBM proprietary APIs.

In the earlier days I just got creamed. In the later days I got to write IBM's technical strategy, which the executives dutifully paid lip-service to. 

Other IBM employees took a different path: unable to persuade IBM to go big on Services, Ross Perot left IBM, founded EDS and became a billionaire:

>After he left the Navy in 1957, Perot became a salesman for IBM. He quickly became a top employee (one year, he fulfilled his annual sales quota in a mere two weeks)[10] and tried to pitch his ideas to supervisors, who largely ignored him.[perot] He left IBM in 1962 to found Electronic Data Systems (EDS) [source](https://en.wikipedia.org/wiki/Ross_Perot)

[perot]:Landrum, Gene N. (2004). [Entrepreneurial Genius: The Power of Passion](https://books.google.com/books?id=fRdwUrLj2rgC&lpg=PA174&pg=PP1#v=onepage). Naples, FL: Brendan Kelly Publishing Inc. p. 174. ISBN 9781895997231. Retrieved December 27, 2015.

IBM eventually did everything I was trying to get IBM to do. But never whole-heartedly until it was too late. IBM _**always**_ pulled its punches to protect its incumbent position in mainframe hardware.

The executives I was trying to persuade where not stupid or ill-informed. They were grey-haired. They didn't have to look after the long term interests of their company; they maximized the short profits of the company which maximized their personal gain, and then they retired. Their successors could deal with the longer term.

And their successors have paid the price: IBM reported 22 consecutive quarters of declining revenue in an industry that was booming. IBM is now dwarfed by competitors that they used to dwarf. IBM has gone from the number one leader of their industry to an irrelevant has-been. 

That's the penalty for determining your company's future based on the present needs of your past customers.

I now have grey hair, and _**if I were in their position, I'd take the same decision**_. If my boss, his boss, or the shareholders wanted me to look after the future the company, they have to set my performance plan to reflect that objective.

## To On Demand or Not To On demand

That is the question. Whether there is an On-Demand sector in any particular product category is a function the nature of the demand, and how the factors of demand play into costs and value, and how technology can change the costs.

The critical factors of the demand are
1. Variations in the product
2. Predictability
3. Immediacy

Immediacy can be a show-stopper for On-Demand.
The requirement for it is a function of product and the consumer. 
No matter how many variations there are in snake venom antidote, nor how unpredictable the demand, when you need it, you need it _**right now**_.

But for some products "immediacy" is malleable and is changing. On-line commerce has changed "immediacy" from "I can pick up right now in the store" to "immediate" is "overnight", and then, as Amazon competes against Bricks and Mortar, to "same day", and to "two hours". 
For those who find shopping trips a chore to be procrastinated against as long as possible (ie. me) , and live just the right distance from population centers (ie. me), buying from Amazon is usually more immediate that buying from a store.

But I still have a hankering for a hands-on experience of some products prior to  the purchase decision. I want to know if that tool feels as strong in my hand as it look in the on-line picture. For a long time I regarded Borders as a place to sit in comfortable chairs, drinking good coffee, sampling books; better coffee than the library and a wider choice of books than Starbucks. And, while sitting in Border's comfy chair, I might order my chosen book from Amazon Prime to save me carrying it home. I'm not surprised that Borders is no more. 

Bricks and Mortar store are going to have to figure out the value that the customer goes there for - and how to appropriate a share of it. Lowes, Home Depot and Walmart are trying hard to blend the immediacy of the store with the product range of on-line. On-line is not necessarily On-Demand, but it lays the path. 
Once the immediacy requirement is worked around, the issue is only cost of on-the-(distribution center)-shelf vs On-Demand.

And, of course, the immediacy requirement isn't satisfied if what you want is not on the 'shelf'. And I willing to wait 2 hours for Amazon to deliver the right antidote, or overnight for the dress in my size? Do I have a choice?

On-Demand is favored when there are a lot of variations, when demand for any particular choice is unpredictable, provided there is no over-whelming requirement for immediacy.

Long run, "on the shelf", always delivers better immediacy - it always takes longer to manufacture the product and hand it to the customer, than it does to just hand it to the customer. Long run is favored by few variations each with predictable demand. There is always a economy-of-scale cost benefit to long run. Predictable demand reduces the cost of over- or under- stocking. 

As the number of variations increases, the predictability goes down and the economies of scale diminish. The habits of the reading public are sufficiently stable that the year-to-year number of sales of copies of books is relatively predictable, but you can't do a long run of "books". You have to do a long run of a _specific_ book, and forecasting the sales of a specific book is a lot harder. There is no customer value from correctly predicting 90% of the ISBN of the book that the customer. It is either right or wrong. You either have the book she wants, or you don't.

Variation without customer value is a self-inflicted wound. If the customer values the paperback and hardback equally - and will buy whichever is available at the same price - the variation is pointless. But she doesn't. A segment of the market is willing to pay a significant premium for the hardback over the small incremental cost of manufacturing it, and both hardback and paperback have high margins over costs.

The gross margin over costs has a significant impact on the cost of "on-the-shelf" in terms of under or over stocking.
You may have noticed that French bread stores always run out of bread. Bread is a low-margin product; the cost of discarding a single loaf of overstock wipes out the profit on a lot of loaves that were sold.
French bread, in particular, because the French regard bread that's two hours old to be stale. 
US Supermarkets don't sell out of Wonderbread because a large segment of US consumers don't appreciate real bread, but supermarkets do sell out of 'fresh baked bread'.
 
Garment stores overstock because of the _high_ margin over costs. Publishers are willing to take 50% returns for the same reason.

So, for example, Starbucks has ready-made ("long run", "on-the-shelf") coffee-of-the-day. It takes the barista less time to brew  a pot of coffee and serve one cup at a time than to make each cup to order. It's reasonably predictable that they will sell coffee-of-the-day and it sells at a high margin over cost so throwing away some isn't that big a deal. Whether or not the customer values the extra immediacy is debatable, as is whether they will tolerate the occasional extra wait for the coffee pot to brew. But the huge variations of coffee and other beverages available - that are not just coffee-of-the-day - and all made-to-order because their predictability is close to zero.

The housing market shows a similar stratification. Starter homes are typically built on spec ("on the shelf") in developments of very similar, if, no longer identical, houses ("long run") using specialised crews gaining economies of scale in crew-overhead time. 

The starter home market is under price pressure - lower margins. Developers give in only slightly to customer pressure for uniqueness (or at least absence of obvious 'sameness') with slight variations on a theme in the products. A paint-color or a finish there, or a choice of one of three floor plans. 

Trophy houses are ultra-customized and always never built "on spec". And between the extremes, developers vie for the most profitable combination of long-run/on-the-shelf - economies of scale, immediacy - against customizing and uniqueness. 
The Trade-offs vary with the state of the housing market because of perceived variations in predictability.

## On-Demand Manufacturing
On-Demand is a technology driven opportunity. The technology is the control over the **manufacturing** process by **computers**, which enables the process to produce individual unique products for about the same unit cost as it can make a Long Run of identical products, although typically that's a higher unit cost than equipment that manufacturers only identical products. 

The Trophy House market and Saville Row Tailoring are on-demand opportunities that do not have computer control over the manufacturing process. Computer control flattens the cost curve for variations and uniqueness, which allows unique products to be sold at lower prices, but, necessarily, only where the uniques is valued by the customer sufficiently to cover the extra costs.

"On-demand Manufacturing" is the technical requirement for an On-Demand business.  If you can't manufacture it from a "Digital Product" specification, you can't do any of the clever stuff of customization etc. - you can't do "an on-demand business"

So for us to do an On-demand business for a product category, it has to be possible, or at least plausible at this stage, that we can do "on demand manufacturing" of it.

Manufacturing is "assembly". where some parts get "manufactured" from raw material and others part are just manufactured by someone else, and all these parts are assembled into the final product.
for example, Garment Manufacturing is "assembly". cloth parts get "manufactured" by cutting rolls of fabric, other parts (like buttons, thread, closures) just get bought, and we assemble all the parts (sewing them together) , into a product.

It would be dumb for me to claim that I know what  "parts" we can make from raw materials, or we can "assemble". But that's what constrains the answer to the question, and it defines it more than the "product category".

So if we can manufacture plastic parts, and assemble plastic parts, we can go into an On Demand Business on "anything that's made from plastic" . We'd a 20x20 and it would be "certain kinds of plastic parts" and "certain ways of assembling plastic parts".

And as long as the digital product impies actions that are in that 20x20 we can do it with any product category -- hair combs and kids toys and spectacle cases. etc.  

or If we can manufacture leather parts (ie cut leather) and assemble leather (ie sew leather) we can do anything made of leather. Handbags and gloves and luggage and and horse tack. [ all subject to its 20x20 ]

or if we can manufacture metal parts (cut metal) and assemble metal (weld), we can make product made of metal.

or PCBs and electronics components

and so on.

(and if we can do several of these we can make several of th product categories - things made out of cloth and leather and metal and electronic parts).





#  Syntax Error

>sidebar
This is a possible introduction for the 'why' programmers should adopt the A4W/Part Interface, independent of the garment industry or making money with algorithms. It is a purely technical justification.


The Original Sin of Programmers

## Syntax Error!
Every programmer has encountered the error message "Syntax Error".
It is frustrating. There's a strong temptation to swear at the source of the error message; at the compiler, interpreter or other program that issues the message, or the programmer of that interpreter who couldn't be bothered to generate a more useful message.

But if he did, it is likely to be along the lines of "syntax error: missing semicolon near [code fragment]", (which generates the thought that if the interpreter knows there is a missing semi-colon, why does it need the semi-colon?
The programmers that try really hard can end up issuing a series of syntax error messages: 
1. missing semi-colon. Semi-colon added
2. unexpected semi-colon. Semi-colon ignored.

where the second semi-colon was the one that was added.

Or perhaps it was worse than that. You wrote something that includes a syntax error but it was not diagnosed. Instead the interpreter happily interpreted it as something else, and merrily did what you didn't want. 
The meaning of the program was changed because you left out a semi-colon, or added an extra quote, or a period, or a backslash, and so on.

This is also known as "a bug".

We programmers have to deal with complex relationship among data and methods and so on, that is hard to keep straight and often causes weird and complex bugs. If you find - eventually - that your program is failing because you left out a comma, it is a really annoying waste of time.

Language developers try to make it easier for us by defining more restrictive syntaxes - making it harder to make a mistake that goes undiagnosed. i.e. making it easier to get the dreaded "syntax error".

Or by defining less restrictive syntaxes - no matter what you type it has meaning. i.e. making it more likely to do what you didn't mean (but what you said).

Or by defining syntaxes with more "special" characters; Characters with special unique meaning that can't be confused with other meanings - until they are. Use "}" instead of "fi" for the end of an "if" statement.

>sidenote 
The king of special characters is a language called APL which has so many special characters, including all the greek alphabet and so many made up symbols that it could only be programmed using a special keyboard and a special monitor capable of inputting and displaying those characters. Not a problem if you are IBM and you make your own keyboards and displays. The modern equivalent is linux shells like bash, and the epitome out of that stable RegEx. Not having a special keyboard they make a long list of "normal" characters into special characters, giving endless 'fun' debugging weird behavior when a character turns out to have a special meaning you didn't know about.

Or by defining systaxes with less "special" characters. Heh, Let's use indentation to show the end of an "if" statement.

Or by defining syntaxes that are more intuitive - perhaps "english language" like syntaxes, thereby introducing the arbitrary and capricious weirdness of a language that has evolved, unguided, over thousands of years, into a language that needs to be precise and convenient for an entirely different purpose.

>sidebar
I happened to work with IBMers that had recently been involved in the development of the COBOL language, that split into groups that went on to develop SQL and PL/1, respectively. 
The SQL group carried forward COBOL's english-like verbosity, restrictive syntax and less special characters, while the PL/1 group rejected english-like verbosity (apart from the guy that insisted that `CASE` is not a verb, and that the verb should be `SWITCH`). PL/1 also adopted that principle that 'anything you say will be taken as what you', and while adopting some special characters (like `}` instead of COBOL's `END PARAGRAPH`, they generally reserved words.
So, example, this is valid PL/1 `if (if=then) { then=else;}  else {else=if;}`  (except for the odd syntax error - it as been awhile since I wrote in PL/1).

The conclusion that you should reach when you see "fixing problems" by going in diametrically opposite directions, is that there is something wrong with the solution that you can't fix.

## Syntax Directed Editors
This is where we really went wrong.


We solved that problem with 'Syntax Error' by using a editor that (sort of) understands the syntax.

fixme - pictures


>if color is the right way to represent structure, why do we need syntax?

>why do we need syntax at all?

The Syntax Directed Editor is a better way to do what we were doing before, but what we need is to step back and ask what we are trying to do.

What we are trying to do _with an editor_ is to construct a string of characters to pass to a compiler or interpreter or some other program that consumes a string of characters.

But what we are _trying to do_ is construct a program; a program is a complex, structured, object.
It is a complex, structured, object that can be represented as a string of characters as long as there are some rules that use some characters or combinations of characters to convey the structure. Those rules make up the syntax.

We have syntax because programs that consume the complex, structured, object that is a program requires that that object be serialized as a string.

That's OK. That's a fact of life. But why is it my job, as a programmer, to do the serialization?

Why do I have a program - Syntax Directed Editor - that _sometimes helps and sometimes gets in the way_ of the job of constructing the serialized object? Why is it my job at all? Why don't I have a program that just **does it**, completely and accurately every time?

## The Evolutionary Dead End
I once wrote a program in Octal. That's Hex, back in the days when we couldn't afford whole bytes. That's basically writing the one's and zero's that operates computer hardware. 
I am not quite old enough to remember setting one's and zero's with physical switches on the front of the computer, but that's where 'programming' started.

But we stopped doing that. We invented Symbolic Assemblers. That mean we could type (actually a punch card machine) the letters "AR TOTAL,NEXT" and that Assembler would replace the AR with the machine code (say '7F', now that we can afford whole bytes) for the instruction that added two registers and replace the symbols TOTAL and NEXT with the register numbers we had assigned to those symbols (say E and 5 ), to generate the machine instruction 7FE5.

We did not type '7FE5' and have the Syntax Directed Editor **guess** that we mean 'Add Register' and then **guess** that we would use registers TOTAL and NEXT.

But that's what we do with Syntax Directed Editors. We type that which the consuming programming requires and the Editor guesses the structure that we intend.

Note that structure comes first. No programmer types an "i" and then wonders (perhaps prompted by the Editor) whether he should use the "i" as the first letter of "if" or "import" or "int". 
He decided he needed an "if statement" and then typed the "i", and then the editor tried to guess the structure that the programmer intended.

Why does the programmer not just 'say' that he wants an 'if' statement (not the string, but the logical construct that is an if statement).

### Not just programs and programmers
We don't expect normal people to construct a complex structured object by editing its serialized string form.

If someone is designing an airplane, do they use Notepad to edit the SVG file?
If someone is constructing a drawing, do they use Notepad to edit a DXF file?

Do we give them a Syntax Directed Editor that understands the syntaxes, and will help a dress pattern designer know that an X coordinate should be preceded by the numeric code '70' and followed by a '80' and then the Y coordinate?

No, we provide them a Graphic User Interface that represents the semantic constructs that the normal person deals with, and the program is responsible for serialization in a string format complying with the rules of its syntax.

## Graphic User Interface Slaves
In constructing this book, my editor, Ashley, complained that I had not used the right kind of quotes. 
Her solution - her job, as she saw it, - was to use MS Word to go through the entire manuscript, laboriously correcting each erroneous quote.

My solution, because I am a programmer, was to modify the program that constructed the book to apply a new rule that produced the correct kind of quote. 

Ashley is a slave to a GUI. Her GUI is MS Word. She is a master user of MS Word. If something needs to done to a document, she knows how to make MS Word do it. 

If MS Word has a great way to do, then she has a great way to do it. Using MS Word's global replacement function, Ashley can change every occurrence, in the entire document, in the blink of an eye, of the word "he" into "she" (thus curing my sexism). MS Word is very clever; it does not change "the" into "tshe" because it has a `whole words only` option.

However MS Word does not have function to globally change the kind of quote I used into the kind of quote that it should be, because the correct quote depends on context that MS Word does not understand. MS Word no option that conveys that specific context.

But that does not defeat Ashley. She can change every quote in the entire document, _one at a time_.

This is not confined to GUIs for normal people. For example, the GitHub GUI.
I needed to move fractionally away from a policy of allowing every programmer in my company to have unlimited rights to every repo. I needed to restrict access to one repo. I do this, using the GitHub GUI, all I had to do was to explicitly give every programmer unlimited access rights to every repo, except for the special one. With 50 programmers and 50 repos "all I needed to do" was 2500 GUI operations each requiring just 3 interactions. 7500 interactions that might have taken 1 second each. So I get to spend 2 hours being a keyboard monkey; without making a mistake. A slave to a GUI.

I prefer to write a program to do it, because programs can be made to get it right. And if it doesn't get it right the first time, it can be fixed and run again, until it gets it right. 
And having got it, it will continue to get it right thereafter forever.

Ashley's solution did not fix all the quotes. It did not fix the erroneous quotes in chapters I hadn't written at the time (such as this one). It did not fix the quotes in the web version of the book, because it does not use MS Word format.
The GitHub solution did not fix the problem for programmers who hadn't joined or repos that had not been created. 

We'd both have to go back and do it again, continuing our GUI slavery.

## Nerds and GUI
We nerds depise GUIs. We like command line interfaces.
We like keyboard shortcuts and clever automatic expansions that bash gives us.

A CLI for github might have said
`github-grant user * rights * repo *`
and the job would be don by that one command.

And I might have put that command in my login profile or a crontab, so that it dealt with new users and repos.

Or I might have had to compose a script file to deal with the exception
```
for user in users 
   for right in rights
      for repo in repos
          if repo!='special' then
             github-grant user $user rights $right repo $repo
```
and put that in a crontab.

This is the power of command lines and why nerds despise GUIs.
A power command line user can do in seconds what a GUI user takes hours to do.

It also shows the weakness. `github-grant user * rights * repo *` as a bash command would not actual do what it appears to do. The `*` would be replaced by the names of files in my current directory, not users or rights or repo names, and the command would likely need more syntax to differentiate keywords from data words. It would likely have to be `github-grant --user '*' --rights '*' --repo '*'`

And the script, above, is not valid bash. It requires that addition of a whole bunch of baroque syntax to make it work.

## Everyone uses a GUI
Sorry, Nerds, but you use a GUI just like everyone else.

Unless you keep your One's and Zero's on paper tape or punched cards it is not possible to directly observe data in a computer. The closest you can get would be using a Oscilloscope or a Scanning Electron Microscope. The one's and zeros in a computer are accessible only to programs. 

Whatever program you use - whether it is `cat`,`notepad`, `vi`, or a fancy GUI - the program is translating the ones and zeros into a graphical form (even if it's only the glyphs of a font), based on convention or the assumption of a convention about how the data is structured (even if it only that the bits are grouped into eights or the groups of eight represent a certain glyph, or a special meaning such as 'end of line').

We have convinced ourselves that there is such a thing as 'human readable data'. There is not. There is only program readable data. This so-called "human readable format" is "text" - which is just a convention for a rather simple data structure.
We have lots of programs that can accept data that is this "text" format, which makes us think that itis a special format.

But then we need carry more structural information, so we invent "syntax": those special characters that encode the structure, and, of course, escapes characters to show when the special characters don't have their special meaning, and an escape for the escape to show that it isn't an escape.

But once we have done all that the text is no longer "human readable" or we define baroque syntax that purports to be human readable will creating different problems.

The source of this document - the one you are reading - is written in "markdown": A syntax that is designed to be human readable while being translatable into HTML (which is deemed not to be human readable). For example,instead of typing HTML with angle brackets and slashes, in order to get a heading, I can type the words of the heading and then type a line of equals signs (so that it looks like a heading) and the MarkDown interpreter will spot that and change it into an HTML heading.

I'd like to show you some of the human readable Markdown source, and compare it to the HTML that I'd have to type if I didn't use, but I have a problem:
* if I type some "markdown" syntax the interpreter that translates into the form you are reading is going to translate it into the presentation form that markdown defines, not the syntax that I write. So I have to figure out how to confuse the markdown interpreter so that it wont spot what looks like markdown syntax as being markdown syntax.
* because what humans do is kind of loosey-goosey the MarkDown syntax is kind of loosey-goosey, and different markdown interpreters recognize slight different "human readable" forms as Markdown, so that trivial differences can change the result significantly. i.e. undiagnosed 'syntax errors'. I can use this 'feature' to trick one Markdown editor in to ingorig something that looks like Markdown, but that wont work for another interpreter. I have Markdown interpreters that create HTML, MS Word (docx), and PDF output. Not only do they output the text with different appearances, they also interpret (or ignore) slightly different things as MarkDown syntax.

This false idea of 'human readable' is getting in the way of doing things efficiently and accurately.


## Standard Data File Format Prison
In a DXF file, you can describe a polygon, but you can't say that it is a sleeve.
In a JSON file, you can say the value of 'x' is a number and that the value of 'Y' is a number, but you can't say that the number is coordinate, or that many of them make up a line, or that many of those make up a polygon, or that that represents a sleeve.

Standard Data File formats are intended to facilitate the communication of complex structured objects between two programs.
In practise they are prison cells which strictly limit the semantic information that can be communicated between the programs.
Their success at doing what they do, is done at the expense of not doing what they are needed to do.

And they are serialized string forms of the complex structured object and therefore requiring a syntax.

Standard Data File Formats are the wrong solution. And they are the wrong solution to the wrong problem.

The problem is transferring complex structured objects between programs.

## Pipes

## macro processing - Quote Hell

## macro processing - Quote Hell


# f stuff that is likely not going to be in the book

> fixme

























## Ashleys Page

This is just for ashley to play wih

# headers like this

_this _is *bold*




## implementation notes

## Implementation Notes
#### [Technical details for A4W registration](Technical-details-for-A4W-registration)
#### [VDY-3D-file-parsing](VDY-3D-file-parsing)
#### [Part Diff](Part-Diff)





















































































## Part Diff

PartDiff.java contains code to determine the differences between two parts. It has an equals method to compare leaf nodes of two part hierarchies. The code is incomplete in the sense that when left of one part is compared with leaf nodes of other part, it cannot move to the next leaf. That is it couldn't traverse two part hierarchies simultaneously. 



















































































## Use Cases

## Use Cases
We want the STP to be used by other programmers. Therefore it should be simple to use, at least for simple tasks.
Nobody can foresee all possible use cases, so additions are welcome. Each use case should get a page of its own.

### Simple Use Cases
This chapter defines basically simple tasks which should be simple (or at least straight-forward) to implement.

For adding new use cases there is [a template in the repository](https://github.com/coldlogicllc/Smart-Tech-Pack/blob/master/com.smarttechpack/documentation/simple-use-case-template.md) (use the **Raw** button in the upper right to get access to the raw markdown code).

 1. [Converting Measurements](Converting-Measurements)
 2. [Changing Style Size](Changing-Style-Size)




















































































## Changing Style Size

# Simple Use Case: Changing Style Size

## What We Have
We have a style of size L. 
We have the background to do conversion of sizes, i.e. we know that how to transform cut lines, sew lines and so on.

## What We Want
We want to convert that into size XXL.

## Questions and Answers
### How do we identify the basic items of interest?
The basic items are cut lines, sew lines *and so on* (which may depend on the STPs creator or wrappers).  
#### Answer
The answer to this class of question is going to be the
1. Schemas
2. ValueTypes
3. Because I just know
4. Because something outside told me.

Obviously we want it to be 1 & 2 - but if it's 3 or 4 that may be how some programmer feeds his family, at least until some other programmer figures out 1 and/or 2.


### How do we know how to transform them?
Even if we know the format transformation is not always simple. And we might not know it at all.
#### Answer
Established expert opinion in the industry is that such a transform is _impossible_ - it can only be done by a human. Therefore I assume that it is *hard*, but not impossible, and that it is a high-value operation (because it displaces expensive professional skills), and we should not expect to deal with _how_ to do it herein, but only deal with making sure that that the mechanism is available for that clever/valuable code to work.

### How do we identify depending items?
Depending items are eg thread lengths, areas, bounding boxes, i.e. items which depend on the shape of the style parts. They often may have been introduced by a former wrapper, but our wrapper would need to convert them too, otherwise the STP would be inconsistent.
#### Answer
Schemas, ValueTypes

### How do we recalculate depending items?
They may possibly have been introduced by a former wrapper, but as we are wrapping again this former wrapper will not know of the size change. So we have to recalculate them somehow.
#### Ideas
* If we had a way to know what wrappers are important here we could rewrap our enlarged STP again with the same wrapper. But that introduces another questions: How do we identify the wrappers of importance? And what happens if we no longer have access to former wrappers because this access so far is optional.
* If we had depending wrappers which don't cache a value but always recalculate it we could mark them as *bubble-up**, which means that they would always stay top-most *somehow*, so any new wrappers would be wrapped by them, too. But that creates a whole bunch of other problems.
#### Answer
Wrappers should, in general, if not always, be lazy.

A wrapper that converts physical lengths should, in effect intervened in the "value()" call from its client and multiply the result it gets from the wrapped part.
```
   value(name) {
      if(name means a physical length in millimeters) 
           return (1./25.4) * wrapped_part.value(name)
      else
           return  wrapped_part.value(name)
   }
```
It should not, for example, cache the value of `wrapped_part.value("width")` in its constructor,  and then return `(1./25.4) * cached_value` on the value() call.

We have issues when many values can be returned each of which requires the same (expensive) operation. Currently the Box Wrapper that is asked for the x, y, width, /height of its wrapped_part's box, it computes the box 4 times. The  obvious solution is to cache the box, and to invalidate the cache on any "write" operation that passes through it to the wrapped part. This only works for "inactive" wrapped parts. If we allow "active" parts, all caching has to be prevented, or we "embrace change" (so the wrappers gets a callback when the Part changes so that it can invalidate its cache).

>They may possibly have been introduced by a former wrapper, but as we are wrapping again this former wrapper will not know of the size change. So we have to recalculate them somehow.

> If we had a way to know what wrappers are important here we could rewrap our enlarged STP again with the same wrapper.

That's not how I see Wrappers working. A Wrapper does not (usually) change a part; it only changes the answer that is returned to its client. A client/wrapper that expects lengths in inches from a Part does not know or care whether it is getting inches from a part that is written in inches, or from a part written in millis that is wrapped in the millis_to_inches wrapper.  A client that receives a "large" sized part does not know that it is a wrapper is making it large out of a medium sized part.  If the medium-sized part is in inches but it is actually a millis-to-inches wrapper wrapping a medium-sized-millis part, then it doesn't know or care. The millis-to-inches wrapping isn't operation performed on the wrapped part, it is a 'live' operation that is performed whenever a physical length property part is accessed. It does not need to "rewrapped". Ignoring performance (and therefore ignoring caching) the same is true of medium-to_large wrapping.

That does not prevent the existence of wrappers that actually change the wrapped part. A wrapper might actually "Set" the geometry of the wrapped (medium-sized) it into a Large sized Part. The "set" API exists, therefore it could be used. The part could also refuse to allow itself to be changed and throw an ImmutablePartException instead.

The difference between "changing the part" and "making it appear like you have changed the part" is a subtle difference - which gets important if you share parts. It is similar to an Editor changing a document - is it changing the document you opened, or is it changing a memory copy of the document you opened. It depends what editor you are using.

So my picture of a wrapper is of a permanent addition to the part.
```
 Part B = new Somewrapper(part A);
```
makes B a permanently existing part, that is different from part A (by whatever it is that somewrapper makes different).

Subtle issues are what happens if A is mutable and someone changes part A, but not through the captured interface that B has. It starts to cry out for a listener interface for B to know when A changes.
 



















































































## VDY 3D file parsing

Commits made in **mohit-xml-vdy** branch contain the following files:

### `com.smarttechpack.io.PartFromXml.java`

* Can create a `Part` object by calling constructor with the path of a XML file (and optionally a name) as parameters.
* Builds Part object by traversing XML node recursively
* For each Node, a `SimpleObjectPart` is created. All attributes are appended to it as an appropriate `ValuePart` (int, double or String). For each of its child nodes, if node represents just a single value, then it is appended as a `ValuePart` otherwise, a recursive call is made to create a new `Part` and added.

***

### `com.smarttechpack.io.PartFromVdy.java`

* Can create a `Part` object by calling constructor with the path of a VDY/3D file (and optionally a name) as parameters.
* Builds a `Part` object by traversing directory structure recursively
* all files/folders are extracted into a new folder, iteratively all these files/folders are parsed to create `Part` and then deleted.
* if directory then a recursive call to create Part for all its children otherwise `PartFactory.from()` is called to get an appropriate Part for the file. If Part cannot be created then its appended as a `StringValuePart` holding the filename.

***

### `com.smarttechpack.wrappers.TransparentWrapper.java`

* simply pass all method calls to instance variable of type `Part`
* can be used for other fixes as well.

### `com.smarttechpack.wrappers.Point2DFixer.java`

* recognizes any anomalous parts named _"point2d"_ and of type `StringValuePart` within its `Part` instance variable and represents as a corresponding `Position2DPart`.
* `recognizeAnomaly()` returns true if current value is anomalous and `point2DPart()` returns the corresponding `Position2DPart`
* `asIterable()` wraps each subpart individually before returning.

***




















































































## Converting Measurements

# Simple Use Case: Converting Measurements

## What We Have
We have an STP which uses inches as unit of measurements.

## What We Want
We want to use millimeters as unit of measurement by wrapping the original STP.

## Questions and Answers
### How do we know that the original STP uses inches?
We should know because we don't want to wrap the same STP twice accidentally.
#### Answer
Requires any of
1. A PartSchema that can be read and says what units the subject Part is in
2. A 'units' property with defined possibilities (which is what the current wrapper looks for)
3. PHYSICAL_LENGTH represented as a smart-primitive with well-defined units (which is what the ValueTypes.PHYSICAL_LENGTH is)
4. A convention that if a part doesn't say the units then it is in X.
5. Outside knowledge - the actor choosing to wrap the part does so because it knows what the units are.

Similarly the result needs to be exposed in those same ways, so a client (including a re-wrapping by the same wrapper) knows what the 'output' units are.

### How do we identify the relevant items which need wrapping?
The relevant items is all geometrical data, i.e. points, shapes, texts including their position, and **possibly more**. The latter may be easily identifiable as values, but this is currently not enforced. The creator of the STP or of a wrapper in between may even have decided that `Position3D` is a good place to store a color. Transforming this would change the color, and even might create an invalid one.

But there is also other data like lengths (eg length of thread, but possibly stored as just a `double`), areas and bounding boxes, which would need special conversion.

#### Answer
1. Schema
2. ValveType (currently "isGeometry()")
3. ValueTypes.PHYSICAL_LENGTH


### How do we do the wrapping?
For most items it's simple multiplying with a factor or doing a scale transform, but for user classes (an example currently used is `DXFText`) the transformation is not obvious. There even may be values of classes unknown to us at implementation time.

#### Answer 
1. User classes are "smart-primitives" with a ValueType Object that knows about the valueType and how to do certain things.
2. We should not expect to do that which is intrinsically impossible: Either the valueType knows how to do it to the value, or the Wrapper knows how to do it, possibly by depending on what valueTypesdoes know. (like isGeometry() or get parts() [and return parts as PHYSICAL_LENGTH?].

If neither party knows, it can't be done, and the question becomes can we detect failure and if we can what do we do about failure (failure silently, throw an exception, ...)



















































































#  To Do List

To make it abundantly clear, we are asking you to do something.


## If you have garment product data 
(e.g. you are a brand or pattern company or design school)

1. Ask your tool provider to provide software that will take "a product" from it's proprietary store and render it as an NVH.
    1. The ideal NVH is as a PartFromXXX() object
    1. The easiest NVH is probably JSON, or XML
    
1. Provide us a library of non-commercially sensitive instances of your Products in either the JSON, or XML or PartFromXXX form.

## If you are a 2D tool provider (e.g. 2D design tools).
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Develop software that will take "a product" from your proprietary store and render it as an NVH.
    1. The ideal NVH is as a PartFromYourStore() object
    1. The easiest NVH is probably JSON, or XML
   
1. If possible, provide the schema describing the NVH that your software produces.
    1. Ideally as a Part that implements PartSchema
    1. As JSON conforming to the the JSON Schema Schema
    1. Any computer readable form you have it
    1. Any form you have it

1. If your tool uses 2D patterns (e.g. design, nester), develop software that will accept patterns from Parts
    1. Ideally as a PartToXXX(part) with a specified Schema.
    1. As JSON or XML, with a specified Schema.

1. Recruit one of your good customers (brands) who can be persuaded to provide us a library of non-commercially sensitive instances of your Products in either the JSON, or XML or PartFromYourStore form

## If you are a 3D tool provider
1. Develop software that will accept a Part containing 2D patterns, an avatar, and construction information, for 3D presentation
2. Develop software that will produce from your proprietary store a Part with construction information gathered by your GUI.
1. Collaborate with Algorithm Writers on PartSchema for
     1. Avatars
     2. Construction information
     3. 2D patterns
  

## If you make Open Source Software
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Develop a PartFunction that analyzes a library of Parts with the same schema and deduces a proposed Schema, in PartSchema form, and a GUI that conveniently allows a human to correct it.

1. Develop a PartFunction that accepts two Schemas, in PartSchema form, and deduces a transform (as a Part) and a GUI that conveniently allows a human to correct it.

1. Develop a PartFunction that accepts a Part and a SchemaTransform, and returns the Part transformed into the target Schema.

## If you are an Algorithm writer
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Collaborate with Tool Providers on PartSchema for
     1. Avatars
     2. Construction information
     3. 2D patterns

1. Develop, as PartFunctions, algorithms to add value to Parts
     1. The Billion Dollar App (adjusts patterns to fit Avatar)
     1. Propose Construction Information from 2D patterns
     1. Supply Avatar as Part
     1. Size Engine
 
## How It Comes Together: The Construction Information Project
![images/3D-and-construction-info.png](images/3D-and-construction-info.png)    
