This is the necessary and sufficient interface to make an Object be a
Part.You should not write dependencies on any Part supporting any interface
except this interface.

Following this rule enables you to accept any Part.

If you want to access Parts using a different API (eg, a checked API) use a
PartAccessor from com.smarttechpack.accessors or write your own. For example
{code new com.smarttechpack.accessor.PartArrayAccessor(anyPart) } to provide
a java.util.List interface to any part.

If you want to construct a Part, and you want it made easier for you
particular needs, use a PartKit from com.smarttechpack.kit or write your own.


For example {code extends com.smarttechpack.kit.Upart } (a "universal part") as
"everything you need" to store your data as a part.

Use the Part interface directly for needs not satisfied by these helpers.

***********************************************************************

A Part is fundamentally a connection between a name and a typed value.

in pseudo BNF (because this isn't a syntax)
```
part := name valueType value

value := primitive | smartPrimitive | part | array | map

array := value ...

map := part ...
```
The 'valueType' is an Object that tells the client about the value and to
which many operations on the value can be delegated.
```
'primitive' := String | Number | boolean | null (The JSON primitives)
```
A Number can be represented as more specific Java primitives. (Integer Double
...)

'smartPrimitive' is any Object that someone has provided a valueType
implementation to support. The enables a complex object to be treated as the
java Object -- without decomposing into name/value pairs -- when the client
and the part recognize the same valueType. But also for it to be decomposed
into name/value pairs, without loss of information, when circumstances
require it, and possibly be re-instantiated as the smartPrimitive java object
later.

'part' as a value, makes the 'part' a potentially infinite hierarchy.

array permits multiple values for the same name (An array with 0 and 1 value
are also permitted)



















































































***
[Prev: Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface) \| The-Part-Interface---Overview \| [Next: The-Part-Interface---Principles](The-Part-Interface---Principles)  
Referenced by  [_book](_book) | [Chapter-x-The-Part-Interface](Chapter-x-The-Part-Interface) | [Contents](Contents) | [index](index) | [The-Part-Interface](The-Part-Interface)  

