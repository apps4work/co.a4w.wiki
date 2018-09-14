

A `Part` is an `Object` (in the programming sense) that is normally known about by programmers and manipulated by programs. The `Part interface` is how programs deal with theat `Part` Object content that's in an A4W. Programs do not deal with an A4W directly, other than being the object of `SaveAsA4W` and `OpenA4W`.

If you are a provider of data then your job is to present data at the `Part Interface`. If you are a consumer of data then your job is to read the data from the `Part Interface` (of a `Part` that you will be given as a parameter).

If you are a provider of data _that can be changed_ then you should support the `MutablePart interface` (fixme, it is not a separate interface, should it be?), see [The Part Interface - changing a Part](The-Part-Interface---Changing-a-Part). If you are a function that changes a Part then you should use the `MutablePart interface`.


* see [ValueTypes](ValueTypes)

![Part Interface](images/PartInterface.png)








































































***
[Prev: The-Part-Interface---Changing-a-Part](The-Part-Interface---Changing-a-Part) \| The-Part-Interface---Details \| [Next: Writing-a-Mutable-Part](Writing-a-Mutable-Part)  
Referenced by  [Contents](Contents) | [index](index) | [The-Part-Interface---Changing-a-Part](The-Part-Interface---Changing-a-Part) | [The-Part-Interface](The-Part-Interface) | [The-Part-Interface---Principles](The-Part-Interface---Principles)  

