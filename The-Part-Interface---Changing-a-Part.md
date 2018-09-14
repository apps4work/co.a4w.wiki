The `MutablePart interface` should be supported by a Part creator if he wishes to allow a general purpose program to change the content of the Part. The `MutablePart interface` should be used by a general purpose program to change a Part. Such a program should be prepared to handle ImmutablePartException in case it is dealing with a Part that is not mutable, or not completely mutable. 

Changing a Part is different from deriving a Part form an existing Part. The former actually changes teh Part; the latter makes it appear like a changed part. See [Writing a Part Wrapper](Writing-a-Part-Wrapper).

Recall that a Part is a connection from a name to a ValueType and Value, and it is the Part's job to know where to get the value from. A Part is mutable if it allows the ValueType and Value to be set to a different ValueType and Value. This means that the new value is propagated back to the place where the value is kept.

Where a Part's value is a collection of zero or more Parts as in the case of a PartObject or PartList, a Mutable Part may permit Parts to be added or removed from that collection.

Our default implementations of PartObject and PartList permits a Part to be built using the MutablePart interface.











































































***
[Prev: Mutability-of-Parts](Mutability-of-Parts) \| The-Part-Interface---Changing-a-Part \| [Next: The-Part-Interface---Details](The-Part-Interface---Details)  
Referenced by  [Contents](Contents) | [index](index) | [Mutability-of-Parts](Mutability-of-Parts) | [The-Part-Interface---Details](The-Part-Interface---Details) | [Writing-a-Part-Wrapper](Writing-a-Part-Wrapper)  

