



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























***
[Prev: FAQs-Smart-Programming](FAQs-Smart-Programming) \| FAQs-Technical-Questions \| [Next: Kirby-Questions-And-Answers](Kirby-Questions-And-Answers)  
Referenced by  [Contents](Contents) | [Everything-is-a-NVH](Everything-is-a-NVH) | [FAQs-Smart-Programming](FAQs-Smart-Programming) | [Frequently-Asked-Questions](Frequently-Asked-Questions) | [index](index) | [JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)  

