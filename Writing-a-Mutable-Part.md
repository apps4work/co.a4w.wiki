### Optional Data changing Methods
A `Part` can chose whether to allow clients of the `Part1 interface` to change the `Part`. If it does, then it should override the informational method `.isMutablePart()` to return `true`; and must override one or more of these methods to accept changes:

1. `.set(valueType,value)` change the value type and value that `Part` represents. 

The remainder of the method apply only if the `Part` permits subordinate parts, ie a PartObject and PartArray or a SmartPart. [fixme: would appendProperty(part), setProperty(part), etc be better naming?]

2. `.append(part)`  adds the argument part as a subordinate property of the `Part`.

2. `.set(part)`  replaces any existing property with the arguments parts name with the argument part as a subordinate property of the `Part`.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(partname)`  remove any existing property with the argument partname.

2. `.remove(part)` removes any existing property with the argument that `equals(part)`.


















































































***
[Prev: The-Part-Interface---Details](The-Part-Interface---Details) \| Writing-a-Mutable-Part \| [Next: Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [The-Part-Interface---Details](The-Part-Interface---Details) | [Writing-a-Part-From-Scratch](Writing-a-Part-From-Scratch) | [Writing-a-Part](Writing-a-Part)  

