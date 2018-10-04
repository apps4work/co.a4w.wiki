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








































***
[Prev: Priming-The-Pump](Priming-The-Pump) \| Breaking-the-Chain \| [Next: Why-we-Might-Succeed](Why-we-Might-Succeed)  
Referenced by  [Apps-For-Work](Apps-For-Work) | [_book](_book) | [Construction-Information](Construction-Information) | [Contents](Contents) | [Early-Adopters](Early-Adopters) | [index](index) | [Priming-The-Pump](Priming-The-Pump) | [The-Part-Interface](The-Part-Interface)  

