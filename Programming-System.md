![Big Picture Schematic](images/big_picture_schematic.jpg)

1. Product data exists in all sorts of files such as DXF, OBJ, JPG. The normal way to send a bunch of files is to collect them into a ZIP file.

2. A program that tries to understand the semantics of those files, needs help to know what's what, for example a directory. But instead of a directory we have a Program P included in the ZIP that knows what's-what. That program makes the content of the zip part available to other programs using a standard interface, the `Part interface`. 

3. "What's What" is two questions. "what is the 'final_product' picture?" means which file is it (answer "/images/p12543_final.jpg") and "What kind of thing is it?" (answer a "jpeg picture"). The `Part Interface` exposes the "what kind of things is it?" by streching the notion is Schema, or Types. Everying is "Typed".

3. There's a standard format for a ZIP file that's and arbitrary collection of files, plus some well defined files including a Program. The format is a WAR (Web ARchive). 

3. A WAR file is a file so you can do things with it that you can do with files, like copy, and delete, or attach it to an email, or download or upload to a webpage (ie a server). It is our "interchange file".

4. There's a particular, very common, type of server, a Web Application Server (WAS), to which you can upload a WAR. When you upload and delpoy the WAR, the WAS runs it's programs in a Java Virtual Machine (JVM).

5. We have defined a simple, built-in way, of a program that is a `Part` to register it's existence within a WAS (if the owner of the WAS permits it, which means the owner made the WAS "Part Aware". Once one Part has found another Part they can talk to each other (ie one Part can find out what data the other Part has) using the `Part Interface`.

6. One of the requirements some Parts have is to talk to humans. Humans use browsers. Parts in WARs running is WAS can be asked to show itself in HTML, or, more generally, as JSON. This means it sends it's data hierarchy (NVH) to he browser and some javascript programming interacts with the user to show and, possibly, change the JSON.

7. We provide default mechanisms for handling the JSON. We add "schema/type" (T) to the JSON, and our default javascript (TBroker.js) divides up the Type-JSON according to the Type and passes it to Type-specific handlers (Thandlers) written in javascript, default versions of which we provide, but also we provide a plug-in mechanisms so that existing useful Javascript libraries can be used to handle Types.


















































































***
[Prev: Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects) \| Programming-System \| [Next: Why-Java](Why-Java)  
Referenced by  [_book](_book) | [Chapter-2-The-Solution](Chapter-2-The-Solution) | [Contents](Contents) | [Data-Files,-Programs,-Classes,-Objects](Data-Files,-Programs,-Classes,-Objects) | [Economics-of-Software](Economics-of-Software) | [FAQs-Big-Picture](FAQs-Big-Picture) | [FAQs-Making-Money](FAQs-Making-Money) | [index](index) | [Network-Effect](Network-Effect) | [The-Feedback-Loop](The-Feedback-Loop) | [Why-we-Might-Succeed](Why-we-Might-Succeed)  

