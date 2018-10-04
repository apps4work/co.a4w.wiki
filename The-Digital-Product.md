## The Digital Product - Stranger than Fact.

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


















































































***
[Prev: Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work) \| The-Digital-Product \| [Next: Apps-For-Work](Apps-For-Work)  
Referenced by  [Apps-For-Work](Apps-For-Work) | [_book](_book) | [Chapter-1-The-Problem](Chapter-1-The-Problem) | [Chapter-2-The-Solution](Chapter-2-The-Solution) | [Contents](Contents) | [index](index) | [On-Demand-is-not-for-Everything](On-Demand-is-not-for-Everything) | [OPM-Ingestion-Process](OPM-Ingestion-Process) | [Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work) | [The-Feedback-Loop](The-Feedback-Loop)  

