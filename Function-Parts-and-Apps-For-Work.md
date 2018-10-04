
### The paradigm for operating on Parts is
```
 // add or change zero or more 'parts' to return 
 // a part according what 'AFunctionPart' does
 Part newPart = AFunctionPart().apply(parts);
```


`AFunctionPart` is Factory class that returns an object that `implements PartFunction`, which is an interface requiring that the class has the method 
```
abstract public Part apply(Part... parts);
```
#### for example
```
    Part nestedPart = PartNestingFunction().apply(partToBeNested);
```

### Apps For Work
An App For Work is a specialized WAR containing a PartFunction as it's mainpart, so that the PartFunction can be handled by a human and "applied" macroscropically. [An A4W manager](A4W-Managers) permits human interaction that determines the PartFunction `fp` to be executed and the parameters part(s) `Part[] parts`, and invokes the apply method of `fp` with parameters `parts`. A PartFunction does not need to be aware that it  has been wrapped up in an A4W and applied by and A4W manager. 

The function would work equally well if its invocation is directly programmed, ` fp.apply(parts) ` by some other program, which would normally be the case when programming, rather than human request, is determining the execution flow. (Of course, that's what an A4W manager actually does.)

PartFunctions can be applied successively. eg. fp2.apply(fp1.apply(parts)) which is the typical programming paradigm for intra-program programming. This is called [Function Part Piping](Function-Part-Piping).



















































































***
[Prev: Function-Part-Piping](Function-Part-Piping) \| Function-Parts-and-Apps-For-Work \| [Next: Instantiating-a-Part-Using-the-Part-Factory](Instantiating-a-Part-Using-the-Part-Factory)  
Referenced by  [_book](_book) | [Chapter-x-Apps-For-Work](Chapter-x-Apps-For-Work) | [Contents](Contents) | [Function-Part-Piping](Function-Part-Piping) | [index](index) | [Remote-Parts-and-Remote-Functions](Remote-Parts-and-Remote-Functions) | [The-Production-Process-diagram](The-Production-Process-diagram)  

