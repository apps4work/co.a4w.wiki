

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







































































***
[Prev: Why-we-Might-Succeed](Why-we-Might-Succeed) \| Chapter-x-The-Part-Interface \| [Next: The-Part-Interface---Overview](The-Part-Interface---Overview)  
Referenced by  [_book](_book) | [Canonicalization-of-Data](Canonicalization-of-Data) | [Contents](Contents) | [index](index) | [Misunderstanding-Book-Returns](Misunderstanding-Book-Returns) | [OPM-Software-Structure](OPM-Software-Structure) | [The-Part-Interface](The-Part-Interface) | [The-Story-in-One-Page](The-Story-in-One-Page) | [Why-Java](Why-Java) | [Why-we-Might-Succeed](Why-we-Might-Succeed)  

