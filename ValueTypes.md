A `Part` is an object that connects a `name` to a typed `value`. *`ValueType`* describes that type of the value.

In the Part Interface, the 'type' isn't identified by just a name such as "number" or "string". It is identified by an object that `implements ValueType`.  A `ValueType` is a java `Object` that knows how to deal with a particular type of value. Typically a `Part` object delegates most of the work on a `value` to the `ValueType`.

A `valueType` is a concrete implementation in Java aligned to the concept of a [Type or Schema](Types-and-Schemas).
A `valuetype` object is typically more complicated than a `Part` object.

We supply all the normal `ValueType`s that you expect.
There is a `valueType` for each of the `JSON` primitives: null, boolean, number, String.
And for the equivalent of JSON Object (ValueTypes.PARTOBJECT) and Array (ValueTypes.PARTLIST)
and, of course, `ValueTypes.PART`.

There is also `ValueType`s for the Java Primitives. (int, short, long, etc.)

If you are using or constructing a `Part` as a JSON analog that's all you need (and you may not even care about the distinctions that Java makes about `numbers` - short,long,double, etc. are just JSON numbers.)

`Part` objects and `ValueType` objects have distinction roles. The `Part` connects a 'name' (the 'name' of the `Part`) to a value and a type. The Part's job is to know where the value is kept, to get it when it's needed and to put it back (if it is changed).  The `ValueType` object's job is to deal with the value once the Part has got it. The typcial implementation of a `Part` delegates all or most of the `Part` methods to the `ValueType` of the part. The exceptions that cannot be delegated are '.valueType()' (ie. what is the valueType object to which everything should be delegated), '.value()' (ie what is the value the `valueType` object should work with, a method that is typically only called by the `ValueType` object, 'set(valuetype,value)' (ie. the instruction, typically only used by the Valuetype, to change the value or valuetype referenced by the `Part`.), and, of course ".name()" which is only know by the `Part`.

However you can also "annotate" your Part by defining your own `valueType`s. For example, you may have a PartObject that represents a color, that consists of two Parts, a RBG value (a `Part` with name "rgb", valueType STRING, and value like "#24FF3A",  and a descriptive name (a `Part` with name "display_name", valueType STRING, and value like "dark pink"). Your Part, that consists of these two Parts, might give itself the `ValueType COLOR`.

You can create your ValueType COLOR by .... "FIXME".  [ vt = new PartObjectType(...)? ]

You may also wish to make your Part available to client programs as a java Object such as java.awt.Color. You do this , by making your Value a "smart primitive" by returning `true` to part.isPrimitive() and returning an object of type java.awt.Color to part.value() and to part.value(ValueTypes.COLOR). And your ValueType Object assumes the responsibility of maintaining consistency between the 'Object' and the subparts of your Color Part.

You can create your ValueType COLOR by .... "FIXME".  [ vt = new PropertyType(...java.awt.Color.class ...)? ]

You can also create ValueTypes that represent Collections of a ValueType by
``` 
ValueType<Collection<Color>> vt = ValueType.collection(ValueType.Color);
```

You can add your own `ValueType`s and you can get them from other people
ValueTypes can be added by you or can be added by third parties without limitation, except that it must `implements ValueType`.


To rehearse:

* Part should exist in trillions and are conceptually simple: they associate a name with a valueType and value.
The only job of a part is to maintain that association, which includes remembering where it keeps the value. (for example: as simple value, as an object, in a database, over the wire, under the stairs, whatever).

* ValueTypes should exist in thousands.  null, boolean, number, string, list, map get us started, but point, line, polyline, ...,  garment, machine, helicopter, ...


###Geometry related `ValueType`s

Valuetypes.


### See [Technical Characteristics of `ValueType` objects](Technical-Characteristics-of-ValueType-objects)






***
[Prev: Utilization-of-Programming-Talent](Utilization-of-Programming-Talent) ************** ValueTypes ************** [Next: VDY-3D-file-parsing](VDY-3D-file-parsing)  
Referenced by [An-A4W-file](An-A4W-file)|[Autototes](Autototes)|[Technical-Characteristics-of-ValueType-objects](Technical-Characteristics-of-ValueType-objects)|[The-Part-Interface---Details](The-Part-Interface---Details)|[Types-and-Schemas](Types-and-Schemas)|[Utilization-of-Programming-Talent](Utilization-of-Programming-Talent) 

