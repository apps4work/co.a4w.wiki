
A Part can be created from an existing data source. How that is done is the business of whoever owns or knows about the data source, and may be done any way he wants. By convention he creates a Class PartFromSomething with a constructor 
```
PartFromSomething(String name, InputStream is, String type)
```
where `name` is a hint for the name of the desired Part, `is` is the inputStream source of the content of the Part, and `type` is a hint about the content (which might be necessary if `PartFromSomething` has multiple ways of interpreting `is`.)

Accepting an inputstream as the source of the information about the Part is restrictive. In the general case the parameters required to construct the Part are unlimited, and the constructor for PartFromSomething are correspondingly unlimited. For example `PartFromYourDatabaseTable()` might require the information necessary to connect the database and where within the database to locate the information.

As that person, if you want third parties to be able to create a Part from an instance of that data-source you can use a protocol scheme similar to that used for a URL.

A third party can create the part using:
1. `Part part = (Part)new URL(arg).getContent();` provided that
*  "arg" starts with "part:"
* the A4W protocol handler declared to the JVM with the option "-Djava.protocol.handler.pkgs='co.a4w.protocolhandlers'
* the Part constructor participates in PartFactory structured described below.

2. 
```
            try (InputStream is = new URL(arg).openStream()) {
                Part part  = (Part) new ObjectInputStream(is).readObject();
            }
```
which is not only a more long-winded but also causes an unproductive serialization and de-serialization. It has no redeeming features and should be avoided.

2.  `MasterPartFactory.getPart(urlstring)`. 
This obviates the need for the urlstring to start with "part:" (it is assumed) and the need to register the A4W protocol handler with the JVM. The Part constructor's participation in PartFactory structured described below is still required.

The urlstring consists of a protocol name terminated by a colon. For example "x:somethingelse" The interpretation of the content of the string after the colon is up to the handler for the named protocol. The handler for protocol `x` must be a class  `us.a4w.partfactory.x.PartFactory implements co.a4w.api.PartFactory` with a zero argument constructor.

`us.a4w.partfactory.PartFactory` is an implementation of `Part getPart(PartURL url);` that strips of the first schema from the url(say "y" from "y:somethingelse")  and looks for a PartFactory in it's subordinate package. (ie. `us.a4w.partfactory.y.PartFactory` )

Therefore you make you PartFactory available as a part scheme "Y" by creating `us.a4w.partfactory.y.PartFactory`.

If you have subordinate part schemes (say "y:y1" and "y:y2"), you create PartFactory's in the subordinate packages `us.a4w.partfactory.y.y1.PartFactory`and `us.a4w.partfactory.y.y2.PartFactory`.

In this case the implementation of `us.a4w.partfactory.y.PartFactory` can be:
```
package us.a4w.partfactory.y;
public class PartFactory extends us.a4w.partfactory.PartFactory {}
```
(The superclass takes care of delegating  the subordinate schemes to the corresponding packages.)

The leaf PartFactory (the one that actually creates the Part) can be implemented as
```
package us.a4w.partfactory.y.y1.cut;
public class PartFactory extends us.a4w.partfactory.PartFactory {
    @Override
    public co.a4w.api.Part getPart(co.a4w.parts.PartURL partUrl) {
        return new PartFromY1(partUrl.getName(), partUrl.getInputStream(), partUrl.getType());
    }
}
```
This presumes that PartFromY1 has the 'typical' constructor and that the name, inputstream, and type is interpreted and discovered from the PartUrl in the typical way - which is `new java.net.URL(finalpart).openStream();`

If it does not - for example the final represents a database connection (eg "mysql:jdbc://domain.com/database") - then the PartFactory must interpret it itself, and provide the corresping parameters to its part Constructor. Fr example
```
package us.a4w.partfactory.mydb;
public class PartFactory extends us.a4w.partfactory.PartFactory {

    @Override
    public co.a4w.api.Part getPart(co.a4w.parts.PartURL partUrl) {
        // interpret data from partUrl
        Database db = ...
        String table = ...
        String rowkey = ....
        return new PartFromMyDb(db,table,row);
    }
}
```
## Non String defined construction parameters
The protocol scheme requires that the source of the Part be describable as a String. There are use cases where this is 
not true. For example PartFromZip reads and inputStream to locate, within the inputstream, zipped files, that it wishes to create as corresponding parts.It cannot describe the sub-inputstream that contains the file as a URL string yet it wishes to create the Part using whatever Part constructor for the content of the file. Ignoring for the moment the [unsolved] problem of way it figures out what the file type is, it needs to use the scheme protocol structure to construct to the appropriate parts. It does this by subclassing PartURL, overriding getInputStream() to return the sub-inputStream from the source zip file. It initiates the scheme resolution process by `MasterPartFactory.getPart(new PartUrlSubclass(...))`. 


















































































***
[Prev: Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) \| Instantiating-a-Part-Using-the-Part-Factory \| [Next: Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions)  
Referenced by  [_book](_book) | [Contents](Contents) | [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) | [index](index)  

