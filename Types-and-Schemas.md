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


















































































***
[Prev: Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions) \| Types-and-Schemas \| [Next: ValueTypes](ValueTypes)  
Referenced by  [Apps-For-Work](Apps-For-Work) | [_book](_book) | [Canonicalization-of-Data](Canonicalization-of-Data) | [Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface) | [Contents](Contents) | [Data-vs-Function](Data-vs-Function) | [index](index) | [Priming-The-Pump](Priming-The-Pump) | [Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions) | [The-Digital-Product](The-Digital-Product) | [ValueTypes](ValueTypes)  

