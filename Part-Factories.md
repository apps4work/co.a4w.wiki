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
