## A `ValueType` Object ...

1. It knows how to do things to the value on behalf of the Part.

2. It knows how to express the value as a n/vt/v/hierarchy (ie a "simple part hierarchy" ultimately to only real primitives)

3. It knows how to recognize a n/vt/v/hierarchy as being of the type it handles, and if it is, to turn the n/vt/v/hierarchy into an object of the type it handles (ie newInstance() ) (so it knows the Constructor(s) of teh object), if that's what it wants to do.
 4.It may know 0 or more other valueTypes that it can turn its value into, and how to. (probably because ValueTypes exist in a compatibility hierarchy or network)


1. It is a Part. It can be treated as a Part (with `ValueType`=`ValueTypeType` [in the same way that a Java `Class` is an `Object` whose Class is the Class `Class`])

8. In particular valueType.part("schema") yields parts that constitute a *schema definition* that is conformable with a 
[JSON Schema](http://json-schema.org/). JSON.stringify(valueType.part("schema")) yields a valid Json Schema for the Part that the ValueType handles, FIXME `makeValueType(JSON.parse(json_schema))` creates a `valueType` that deals with a `Part` described by the string `json-schema`.  A schema is the meta-data for a `Part`. It describes what the content could be or must be. For example, the Part may have a subpart named 'gender' whose value is 'male' (a String). The schema might say that the subpart must exist (or may be optional) and must have either the value 'male' or 'female' (as opposed to any other String value).  Or it might say that it must have a subpart named 'gender' and that its type must be ValueType.GENDER, an the ValueType.GENDER's schema may say that the value must be 'male' or 'female'.


6. Parts are serializable, to JSON and to Object Stream and to other syntaxes (eg XML is trivial), and de-serialized. (FIXME: at the moment I am doing JSON serializing by letting the valueType produce /n/vt/values and doing the JSON in the utility. May be we should allow a ValueType to serialize in different ways? Could I have a JSON that included a value that was Object-serialized?)

7. Therefore a valueType is serializable (that's one reason why it is a Part).  However "the system" (Or the ValueTypeType which is analogous to the Class.class) knows the constructor for a ValueType, therefore a ValueType might be instantiated with class.forname().


9. ValueTypes can participate in "Type recognition". That is that a n/vt/v/hierarchy (ie a Part) can be determined to be a particular ValueType, based on matching either it content or its schema.

10. ValueTypes can adopt a n/vt/v/hierarchy (ie a Part). ie. a Part that is recognizes to be of its type can be made its type, which might include instantiating the Java Object if the valueType can be a Smart-Primitive. For ValeeTypes adopt parts in the process of ingesting untyped JSON. The JSON is converted into an untyped Part hierarchy and then parts of it (literally `Part`s of it) recognized by ValueTypes and adopted.


FIXME:
 (Which implies that a "receiving system" for a Part(STP) should have a ValueType class available (in its classpath) for each valueType that it needs to deserialize [if not  you are stuck with the /n/v/pair/hierachy of the values of that valueType] [unless you object-serialized the valueType object from the source system, which might also object-serialise the value].








***
[Prev: Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions) ************** Technical-Characteristics-of-ValueType-objects ************** [Next: Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)  
Referenced by [An-A4W-file](An-A4W-file)|[Autototes](Autototes)|[Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions)|[ValueTypes](ValueTypes) 

