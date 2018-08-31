The Parts Interface is intended to have a close relationship to [JSON](http://www.json.org/).

1. JSON is a character syntax for expressing a data structure as a string, that uses special characters to separate the entities, to imply typing of the entities, and to convey the nested structure, and, necessarily, to escape the 'String end' character when not meaning a 'String end'. The Part's interface is a programming interface that has no data syntax; no reserved characters; explicit typing, and explicit nested structure, and no escaping in data characters.

1. The non-iterable primitives in the Part interface are the same as exist in JSON: String, Number, boolean, and null

2. The forms of iteration are the same as in JSON - a sequence of name/value pairs (aka "Object"), and an ordered sequence of values (aka "Array")

3. Unlike JSON all Parts are Typed, and can be typed more explicitly than JSON types. 

3. Unlike JSON, the top of the Part hierarchy is required to be an Object (not a primitive or an Array) and that it is created with a name.
* That has the consequence that a value that is an Array in an object has a name. (The "outer name") And we deem that name to be "inherited" by the elements of the array, including an element in an Array that is an Array. Therefore all Parts have names.

## Implementation Support
1. We provide a Part constructor that will take a JSON string (as a String, or from a File) and present it at the Parts Interface, with essentially a one-to-one relationship between the names and values in the JSON and those at the Parts interface.

2. We provide a utility that will create the JSON equivalent of a Part. Again with essentially a one-to-one relationship between the names and values in the JSON and those at the Parts interface.
* We also provide utility that will fully JSONize the Part Object structure. This is mainly for documenting, understanding and debugging the Part implementation structure and should not be confused with creating JSON equivalent of a Part. 
* In creating the JSON equivalent of a Part, we intend that no "overhead" be inserted in the JSON. That means that creating the JSON from a Part, that was constructed from JSON, should yield essentially the same JSON that it started with.
* But in the general case of creating the JSON equivalent of a Part, there can be information in the Part that describes that data that is present, that is not inherent or expressable in the JSON syntax. Most particularly the valueType. The JSON syntax identifies Objects, Arrays, String, numbers, booleans and null. It cannot identify an object as representing a point or a line or any "special primitive". It is possible that a schema-recognizer (a de-JSONizer?) will recognize an object with an X and a Y value as a "point", or an array of points as a "line" but that a conclusion drawn by the recognizer; it is not an absolute rule. In the case of such a recognition having been made, we want to preserve the recognition in the generated JSON.
* We do this by adding named values, with specific "special" names, and defined semantics for their value.

### Escaped names
The names we insert are intended not to conflict with names used by the Part. Special names start with one or more underscores. (eg _valueType or ___valueType). The number of underscores has no meaning except to distinguish special names from names used by the Part. The name with the most underscores is special and all others belong to the Part. For example we use ___valueType (3 underscores) if the Part uses __valueType (2 underscores).

Note that the uses of such names preserves the JSON as being valid. Syntactic changes to convey the special information would make non-confirming JSON and be counter-productive.

"_name": the name of outer part, as distinct from from the inner part. For example
```
            shirt{
               collar:{"_name":"collar","name":"button-down collar"}
                 }
```
However, in creating the JSON equivalent of a Part, `"_name":"collar",` **is not** generated, because it is redundant, because the inner name and the outer name are the same. The PartFromJson will recreate the inner name equal to the outer name, in the absence of of a "_name" inside the object.

"_valueType": information, such as a class name, that enables the object to be reconstructed.
```
            sleeve{
               points:[{"_valueType":"java.geom.Point2D","x":1234,"y":5678 }, ...]
                 }
```
In the example above, the Part leaves sufficient information for the point to be reconstructed as a Point2D, but also the x/y value pairs so it could be processed as a natural(raw?ordinary?) Part. This implies the Point2DPart constructor uses the x,y values.

In the following case a more complex object is leaving information that will pass thru JSON/deJSON but can only be intelligently dealt with if the com.clever_collars.Collar `class` is available.
```
            shirt{
               collar:{"_valueType":"com.clever_collars.Collar","_value":{_some object_} }
                 }
```
The following example _could_ be generated, but isn't because the information is conveyed by JSON's syntax. The condensed version is generated instead.
```
            shirt{
               display_name:{"_valueType":"java.lang.String","_value":"A button down shirt" } /* not necessary*/
                 }
```
```
            shirt{
               display_name:{"A button down shirt" } /* "condensed" */
                 }
```
Another example
```
            shirt{
               icon:{"_valueType":"java.awt.Img"
                     ,"width":400
                     ,"height":600
                     ,"units":"px"
                     ,"type":"png"
                     ,binary:"123bcef23bdg4..."
                   } 
              }
                  
```

































































***
[Prev: Writing-a-Part-Wrapper](Writing-a-Part-Wrapper) \| JSON-and-the-Parts-Interface \| [Next: Exception-Handling](Exception-Handling)  
Referenced by  [Contents](Contents) | [Everything-is-a-NVH](Everything-is-a-NVH) | [FAQs-Technical-Questions](FAQs-Technical-Questions) | [index](index) | [Writing-a-Part-Wrapper](Writing-a-Part-Wrapper)  

