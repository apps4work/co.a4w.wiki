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


















































































***
[Prev: Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch) \| Writing-a-Part \| [Next: Writing-a-Part-Wrapper](Writing-a-Part-Wrapper)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [Traversing-a-Part](Traversing-a-Part) | [Writing-a-Mutable-Part](Writing-a-Mutable-Part) | [Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch)  

