### Part Factory Protocol
The Part Factory system enables algorithms to be implied by a character string reference to a the Part. Typically this is used to help MasterPartFactory() determine the appropriate program for interpreting a Stream source (such as a file content or a JSON string) into a Part, but it can also be used to change a Part into a different Part. For example
```
xml:file://my/file
```
instructs MasterPartFactory to read the file and interpret it as XML to create a Part. 
But this:
```
cutlines:xml:file://my/file
```
instructs MasterPartFactory to apply the 'cutlines' algorithm to the Part it obtains from `xml:file://my/file`.

But that requires that MasterPartFactory knows how to resolve the character string 'cutlines' to the appropriate algorithm. 
These character strings between the colons are called 'protocols'. You make your algorithm, that you have made a PartFunction, be a protocol by naming your PartFunction class `us.a4w.partFactory.PROTOCOL.PartFactory` substituting `PROTOCOL` with the protocol name you choose. e.g. `us.a4w.partFactory.xml.PartFactory` is you chose the protocol name 'xml'.

Obviously you risk name clashes by using a short name.
If the protocol name contains one or more periods then the entire protocol name is assumed to be the package of your `PartFactory` class, so you can like avoid name conflicts by using a domain name that you control, in the normal convention of java package names.
For example if you create a PartFunction class call com.mydomain.myprotocol.PartFactory then a user can invoke your algorithm by referring to a Part as
`com.mydomain.myprotocol:xml:file:///my/folder/file`
or `com.mydomain.myprotocol:http://his.domain.com/hisfolder/file.xml`

### Programming Tip
The Part Protocol system requires that you have many classes, in different packages, all called PartFactory. 
Having more than one Class with the same simple name is often a pain in the neck. 

We recommend that your PartFactory class be a simple indirection to your Class with a more descriptive name.
For example, these three lines are sufficient for `MasterPartFactory` to locate your class to process the 'cutline' protocol. 
```
package us.a4w.partfactory.cutline;
public class PartFactory extends com.mycompany.AddCutLines {
    private static final long serialVersionUID = 1L; 
}
```
## Under The Covers
The Part Protocol resolution definition and mechanism is analogous to the URL definition and mechanism. In Java, for URLs there is a class `URL` that holds the URL data: the URL string. In Parts, the analogous class is `PartURL`

1. The PartURL/URL String is a series of names processed from left to right.
2. The processing of each name is done by code that is selected according to resolution of the prior names.
3. That code associates meaning to subsequent names, typically starting with the first one, by applying its resolution mechanism to that name.

"Execution" of the result happens right to left. 
This is a nested function execution of the form `F(G(H(x)))`.
First the function H is executed on the operand x, and then the function G is executed on the operand that is the result of executing H(x), and so on.
The functions F, G and H have been chosen by the protocol resolution process.

The result of the execution of each step of the resolution is an inputstream, or, for Parts only, a `Part`. 
If the protocol function code expects a `Part` but the URL to its right resolves to an inputstream, then (by the default methods) the inputstream is interpreted into a `Part` by `MasterPartFactory` possibly using heuristics to determine how the inputstream should be interpreted.

Examples: 
1. the PartURL `file:///my/file.xml`. "file" is a stream protocol. MasterPartFactory will determine that the stream should be interpreted has xml because of the file extension ".xml".

2. `http:///my/file` is a stream protocol, but may provide a mimetype, that MasterPartFactory may recognise and use to determine how to interpret the stream.

3. `xml:file:///my/file`. "xml" is a Part protocol that expects a stream, and forces the interpretation as XML.

1. `file:///my/file.dxf`. "file" is a stream protocol. MasterPartFactory will determine that the stream should be interpreted has DXF because of the file extension ".dxf".

4. `dxf:file:///my/file`. "dxf" is a Part protocol that expects a stream, and forces the interpretation as a DXF file. 

4. `dxf:raw:file:///my/file`. "dxf" is a Part protocol that interprets the next protocol to control the interpretation of the dxf file. It expects a stream, and forces the interpretation as a DXF file, but the subprotocol "raw" tells it not to interpret the detailed semantics of the dxf, but to create a `Part` that shows the raw entity hierarchy within the DXF file.

4. `property:sewlines:file:///my/file.dxf` "property" is a Part protocol that filters the expected part for properties named by the subprotocol. This URL is protocol causes MasterPartFactory to 
create a Part by interpreting //my/file as a dxf file, and the the 'property' protocol wraps that Part with a PartFilter to shows through only the sewlines.

4. `cutline:property:sewlines:dxf:blocks:file:///my/file.dxf`. The sewlines showing in the previous example would be used by the 'cutline' function (which creates cut lines by adding a seam allowance on the outside of the sewing lines) producing a `Part` which has both sewlines and cut lines.

### The Result of Part Protocols
This gives a fairly powerful way for a human to reference a `Part` implying some transformations and additions or selections. More likely it would be used to provide a character string, e.g. for a link in email, to reference that selected or modified `Part`. For example `property:april:http://my.server/year_of_garments.part` used to specifically point to the 'april' garment within the collection. 

Part protocols run out of steam for multi-Part operations and more complex operations with more options, and for users not inclined to type character strings and more used to GUIs. A [GUI composer](Seeing-Parts) uses the same underlying Part functions to construct operations and derived Parts. 