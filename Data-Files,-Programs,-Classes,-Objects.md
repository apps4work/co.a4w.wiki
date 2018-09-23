# Data Files, Programs, Classes, Objects 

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



















































































***
[Prev: Why-we-Might-Succeed](Why-we-Might-Succeed) \| Data-Files,-Programs,-Classes,-Objects \| [Next: Canonicalization-of-Data](Canonicalization-of-Data)  
Referenced by  [Contents](Contents) | [index](index) | [Why-we-Might-Succeed](Why-we-Might-Succeed)  

