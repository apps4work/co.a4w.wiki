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

There is a well defined way of dealing with all the content of a part. see [Tranversing a Part](Tranversing-a-Part)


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










***
[Prev: The-Part-Interface---Overview](The-Part-Interface---Overview) ************** The-Part-Interface---Principles ************** [Next: The-Production-Process-diagram](The-Production-Process-diagram)  
Referenced by [An-A4W-file](An-A4W-file)|[Autototes](Autototes)|[The-Part-Interface---Details](The-Part-Interface---Details)|[The-Part-Interface](The-Part-Interface)|[The-Part-Interface---Overview](The-Part-Interface---Overview) 

