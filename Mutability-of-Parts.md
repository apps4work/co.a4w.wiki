## Can a Part be changed?

The `Part interface` includes methods that change the information stored in a Part.

If you use a standard implementation of a Part then it typically starts empty and you fill it up with information, so, obviously you need `public` methods to fill a Part up.

If you write your own implementation of a Part, where and how it gets it's information from is entirely up to you.

When you have filled up a part with information, you may choose whether a client program is allowed to change the content of the Part. If you permit changes, you return `true` to `isMutable`. If you do not permit changes, you throw `ImmutablePartException` if and when the client program issues a call that would require changes to the `Part`.

### Immutable `Part` vs Immutable `value`
A `Part` is connection between a `name` and a `value` (of a particular `valueType`). Primitive valueTypes are intrinsically immutable. Consider parts "first_name->(String)Dave" and "weight->(Number)200". The String "Dave" and the number "200" are intrinsically immutable. You cannot change "Dave" into "John" or 200 into 100.  HOwever you may be able to point the name "first_name" to a different String and/or the name "weight" to a different number. **A `Part` is mutable if it allows you to point its name to a different value.**

A `value` may also be mutable. (non-smart)-Primitives are not. Smart-primitives, Arrays, and Objects are composed of primitives, and therefore are technically mutable, and choose to expose their mutability if they want to. Exposing mutable `values` and/or sharing mutable `values` has benefits, but also dangers.

The immutability of a `value` can be determined by asking the valueType(). `part.valueType().isMutable()` is *not* the same as `part.isMutable()`.





***
[Prev: Making-Web-Application-Server-STP-Aware](Making-Web-Application-Server-STP-Aware) ************** Mutability-of-Parts ************** [Next: On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory)  
Referenced by [An-A4W-file](An-A4W-file)|[Autototes](Autototes)|[Contents](Contents)|[Making-Web-Application-Server-STP-Aware](Making-Web-Application-Server-STP-Aware) 

