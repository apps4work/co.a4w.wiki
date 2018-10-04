For normal people the Computer Science concept of an `Object` is hard to conceptualize, and throws up questions like "Why is called a Object? Can't you be more specific?", and is it "Data" (like a "Shirt") or a Program (like "CutWorks").

The value of the term Object and the technology manifest Objects that it is *not* more specific. It means "anything". It is not just a "shirt", but one of them could be "Shirt", not any "shirt" but a specific Shirt - say Joe's shirt. 
Another  Object could be a program "CutWorks". The object that is "CutWorks" is not the Object that is a Shirt. And the Object that is Joe's Shirt. 
And the Object that is Joe's Shirt is a different object that is Bill's shirt, even if Joe and Bill Shirts wear what you would call the same Shirt. It is only one Object, One Shirt, if Bill and Joe are sharing the same shirt.

In A4W we do use a more specific term than Object. We use the term `Part`, which specifically and precisely means a Java object that `implements co.a4w.api.Part` - the `Part Interface`. This the very general interface that enables one `Part` to find out about another `Part`.  The English word "Part" may or not be a good choice, but we have call it something. It's definition is not the name, or a dictionary definition of the name, an English interpretation of the name, is a specifically and only that it `implements co.a4w.api.Part` - the `Part Interface`. 

An A4w Part for a "Shirt" implements the Part interface.
CutWorks does not. It is not a Part. One could write programming around "CutWorks" that would implement the `Part Interface`, which makes it a Part.

Implementing the `Part Interface` is the signal that the program is willing to play ball with other programs that implement the Part interface, to give or receive data. The data they can give is essentially unlimited but whether not the receiving programs understands the semantics of the data that the sending program understood, is about a deeper level of semantic definition, and is addressed [here](Types-and-Schemas).


Think of Google Drive or Waze. 
* Are these Apps? yes. They are Apps on your phone.
* Or are they a collection of Maps? Yes. 
* Are they the directions from your Office the to Airport? Yes. 
* Do they "contain" the directions from your office to the the airport? Well, sort of. They work it out from the maps they have; or may the get it from a server; or get more maps from the server; or they get help from a GPS satellite which they found from data they got from a server, which they found by asking another server. 

The important point is that _**you don't care**_. You ask it for directions; it gives you the answer. It's the app's problem to figure out the answer. The Shirt App for Work knows about a Shirt in the same way that Waze knows the directions from your office to the Airport. It invented it out of things that it was told and that it knows and things that it found out, with whatever help from whatever server that it needed. At this point, _**you don't care**_.





















***
[Prev: Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work) \| Data-vs-Function \| [Next: A4W-is-a-Portable-Object](A4W-is-a-Portable-Object)  
Referenced by  [_book](_book) | [Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work) | [Contents](Contents) | [index](index) | [The-Production-Process-diagram](The-Production-Process-diagram) | [Types-and-Schemas](Types-and-Schemas)  

