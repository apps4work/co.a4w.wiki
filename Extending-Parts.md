The objectives of the design of Part interface are, *in priority order*
1. to allow future extension of the *information* without limitation. ie. there should be no object that cannot represented at the Part interface.
2. to prevent parts or part clients being created that will be broken by new Parts or part clients.
3. to make Parts and Part clients easy to program

A `Part` is constructed out of triplets consisting of 
1. name
2. a `valueType`
3. a value
> [Why do we need 3 - not 4? an index?]

* The "value" is the payload
* The `Part` is the adminstrator/supervisor/chaperone of the payload. The `Part` carries information about the `value` and allows a part client to ask about the value. For example the Part knows the value's name and it's data type.
* The `valueType` is the data type of the payload.
> [should valueType just be a (String) name? such as "java.lang.Double" or an object java.lang.Double.class or an object that implements our own interface, or just conveyed by the T in Part<T> ]
The `valueType` is an Object that factors out the common properties and behaviour of many Part instances. For example, the `valueType` object that says the value is a String, is common to all `Part` objects whose value is a String. The `valueType` object that says the value is a "line representable as a java.geom.Path2D" is common to all such Parts. The `valueType` that that says the value is "a sleeve" can be common to lots of Parts that represent a sleeve. More likely a `valueType` will represent a _particular type_ of Sleeve and is common to all `Part` objects of that particular type of sleeve.

The `valueType` object is analogous to a class Object. `ValueType` is to `Part` as `class `is to `Object` instance.

ValueType holds methods that
1. Instantiate the Part from a name/value pair list
2. Serializes the Part into a name/value pair list
3. copies the Part.
4. Describe the part's schema. 



Therefore those three object/interfaces are potential subjects for extensions:
1. The `Part` object/interface - subclassing or extending the interface - to support additional Part functionality
2. The `ValueType` object/interface - subclassing or extending the interface - to support additional data types or support data types differently.
3. The value - extending the set of primitives, or supporting additional 'smart' primitives.

## Extensions by "us"
Future versions of our interfaces (The `Part` interface and the `ValueType` interface) MUST NOT add methods UNLESS they have appropriate defaults. "Appropriate" means that future Part client can rely on the default for old Parts.

## Extensions by `Part` implementors
Part implementers  (obviously!) MUST implement the abstract methods of the `Part` interface and MAY override the default methods, and MAY subclass `Part` classes.

Part Implementers SHOULD NOT (MUST NOT?) add `public` methods to their implementations or subclassses of the `Part` interface.
Part Implementers MUST NOT add non-transient properties in their implementations or subclasses.
(because added methods are lost by wrapping and added properties not observable aafter wrapping and are are lost by serialization/de-serialization).

That is to say extension to the Part interface/implementations is not the appropriate vehicle to add support for richer Part Information.

Extensions to the `Part` is SHOULD (MUST?) be for the purpose of ways of finding and changing the Part Information. The `Part` object is *not* the information, it is the chaperone (concierge?) for the information. Simple implementations put information in the HashMaps. Simple "PartFromXXXfile" constructors read files to source their data. Complex implementations might read databases, or RESTful interfaces, might cache values locally, etc..
The Part is responsible for knowing where information comes from and goes to, and when it is fetched and updated, and what kind of data the information is, in the abstract sense that the information is publisized at THe Part interface, and the kind of data in the concrete private way it keeps it.

Part implementers MAY add new "smart primitive" Value objects, together with the appropriate `valueType` object
> Why is the function added to the valueType and not the Part? (because factoring)
> Can a Part use a ValueType to factor access/fetching/updating logic? If so it blurs the roles of Part and valueType and so do they need to be distinct??

New "smart primitive" Value objects serve the purpose of supporting complex information objects more efficiently than name/value pairs. The efficiencies may be execution efficiency (eg. the information is stored more compactly than `HashMap<String,Object>`) or they may be coding efficiencies: the Object already knows how to perform some useful function, but does not perform them if the object is serialized to name/value pairs.  Supporting such objects is a trade-off. The efficiency benefits will be lost when part client does not recognize the smart primitive. And the Part implementer MUST provide the name/value pair "serialization" and "de-serialization". This means that the efficiencies may be lost, but the information is not lost.





























































































***
[Prev: Exception-Handling](Exception-Handling) \| Extending-Parts \| [Next: Function-Part-Piping](Function-Part-Piping)  
Referenced by  [_book](_book) | [Contents](Contents) | [Exception-Handling](Exception-Handling) | [index](index)  

