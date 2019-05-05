It is essential to the purpose of the `Part` interface that there is a well defined, singular, way for a program to process all of the content of as `Part` without any necessary dependence on knowledge of what the `Part` might contain.

#### Dealing with All the content of a Part
Here is code to "deal with" any and all Parts.

```
void dealWith(Part part) {
if(part.isIterable()) {
    if(part.isPrimitive() && is_smart_primitive_I_recognize(part.valueType()))
        dealWithSmartPrimitiveMyWay(part.valueType(),part.getValue());
    else
        for(Part p:part.parts()) {
            dealWith(p);  // recurse 
        }
} else
    dealWithPrimitive(part.valueType(), part.getValue());
}
```
where `is_smart_primitive_I_recognize(part.valueType())` is *your* method to decide if you want to handle a Part in its native form, and ` dealWithSmartPrimitiveMyWay(part.valueType(),part.getValue());` is *your* method to handle it. 

`dealWithPrimitive(part.valueType(), part.getValue());` is *your* method for handling primitives, and is the only method you *must* provide. If you do not wish to handle any _Smart_ primitives, the code can be:
```
    void dealWith(Part part) {
        if(part.isIterable()) {           
            for(Part p:part.parts()) {
                    dealWith(p); // recurse 
            }
        } else
            dealWithPrimitive(part.valueType(), part.getValue());
    }
```

[The signatures for your methods are your choices. These suggested arguments are the ones you most like need to pay attention to.]

### Using Functional Programming
co.a44.util.Parts provides methods that you can use to traverse a Part hierarchy in a single statement using function programming. THis applies your method handleit (or your in line code), to every part in the hierarchy that your method isWhatIwantToHandle returns true.

```
            Parts.traverse(part,
                             (Part p) -> {
                                return isWhatIwantToHandle(p);
                            },
                             (Part p) -> {
                                handleit(p));
                            }
                    );
```

















































































