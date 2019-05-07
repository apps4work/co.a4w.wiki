It is our intention that Parts can be created from an unlimited set of sources, and the ValueTypes be an unlimited set. It just requires someone to write the code!

Your code can create Parts however you want - they are just java objects. 

Typically you create a part from some external source called Something by writing a class `PartFromSomething implements Part` with one or more constructors `PartFromSomething(parameters defining the particular something)`.

A common source of 'something' are inputstreams so a common signature is that supported for a DXF file inputstream.
```
PartFromDxf(@NotNull String name, @NotNull InputStream is, @Nullable String type)
```

But how do you instantiate someone else's Part, knowing as little as possible about the Part and it's data source.

`MasterPartFactory` will create a Part for you, 

## PartFactory - Creating a Part from a source 
To enable the appropriate Part to be instantiated in an open system, parts be referred to by a character string name analogous to a URL.  

FIXME what's the right order to explain - ....

## TypeFactory - Creating a Type 