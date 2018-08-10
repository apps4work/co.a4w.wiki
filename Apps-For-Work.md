You might need to read [The Digital Product - Stranger than Fact](The-Digital-Product) first, or perhaps [The Big Picture](The-Production-Process-diagram).

Our technical objective is for third-party programming (which means any programmer) to be able to fill "gaps" (which means perform any part of the process) in the product design and manufacturing process, in a way that allows programming function to be "dropped into " a system as easily as adding a App to a phone. "Apps for Work" to get work done just like Apps for phones get play done.

A technical approach is first to get "data" in to "programming space". This means that a programmer can spend his efforts on doing something useful with the data, and not on locating/accessing/acquiring the data. It means that the [ROI](Economics-of-Software) on that effort can be very much greater because the data available to work on is much greater. It means that "third party programming" could be widely available in a market, rather than necessarily custom provided for a narrow circumstance; it could mean custom programming for a narrow circumstance without cost of education or programming for details of the data used. "Third Party" does not necessarily mean "another company"; it could mean "another dept" or "someone who doesn't have a decade of learning a legacy or specialized data system".

_get "data" in to "programming space"_ means getting "data" to be available a single API, which means a single program execution environment, for which we choose the JVM, because "run anywhere". That limits the programming language to languages compilable to JVM byte code, of which Java is the principle language, but there are dozens of others.

We call this API the _**[Part Interface](The-Part-Interface),**_ and it means the technically precise thing called a "`Java interface`". A program that uses the Part Interface is the functional part of a App For Work. 
[An A4W file](An-A4W-file) is a file containing such a program.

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


***
[previous page](name)=======================Page N [sequence x](sequence_x)=======================[Next Page](name)***
[Next: Autototes](Autototes) Apps-For-Work [Prev: An-A4W-file](An-A4W-file)  
Referenced by [Home](Home) [The-Billion-Dollar-App](The-Billion-Dollar-App) [The-Production-Process-diagram](The-Production-Process-diagram) 


***
[Next: Autototes](Autototes) Apps-For-Work [Prev: An-A4W-file](An-A4W-file)  
Referenced by [Home](Home) [The-Billion-Dollar-App](The-Billion-Dollar-App) [The-Production-Process-diagram](The-Production-Process-diagram) 


***
[Next: Autototes](Autototes) Apps-For-Work [Prev: An-A4W-file](An-A4W-file)  
Referenced by [Home](Home)|[The-Billion-Dollar-App](The-Billion-Dollar-App)|[The-Production-Process-diagram](The-Production-Process-diagram) 


***
[Next: Autototes](Autototes) ************** Apps-For-Work ************** [Prev: An-A4W-file](An-A4W-file)  
Referenced by [Home](Home)|[The-Billion-Dollar-App](The-Billion-Dollar-App)|[The-Production-Process-diagram](The-Production-Process-diagram) 

