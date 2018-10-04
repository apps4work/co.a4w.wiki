
A `Part Wrapper` adds value to (ie. changes!) an existing `Part` and  presents the result as a `Part`. It does not actually change the Part - it just makes it appear to have changed. See [Changing a Part](The-Part-Interface---Changing-a-Part) to actually change a Part (if the Part permits it). Wrapping a Part is possible whether or not the Part permits change.

Part Wrappers have constructors like
```
Part MtPartWrapper implements Part {
    public MyPartWrapper(PartMap existing-part){ ... }
}
```
The essence of a Part Wrapper is that when its client takes an action at the warpper's Part interface, the wrapper takes related actions at the wrapped-part's part interface.

A degenerate case is where every action at the Wrappers part interface is mapped to the same action at the wrapped Parts interface. This is the "Transparent Wrapper". It has no effect.

The wrapper can add additional values. For example A wrapper might add "Area" to a Part that has "width" and "height". In this case, when asked for "Area" the wrapper asks the wrapped part for its' "width" and its height and multiples them together to return the "Area".

### Lazy Wrappers
PartWrappers SHOULD use a lazy approach, meaning they that do not force the underlying part to perform actions that may never be required, and they do not perform actions using values from the underlying that may have changed by the time the value is used. 

For purpose of the example suppose that computing the "Height" is an expensive operation. If the Area Warper's constructor asked the wrapped Part it's "Height" and "Width" during the execution of the constructor, and stores the result, or it computes Area and stores the answer, then it breaks both of the SHOULD be lazy rules:
1. It forces the wrapped Part to compute the height, even though it will only be needed if and when the Wrapper is asked for "Area".
2. The answer returned for Area will be wrong if the Wrapped part's Height or Width

Instead, the Wrapper should implement Area as a Lazy Part, which fetches the Height and Width, and computes the result only when it is actually called to provide the "Area".

```
[pseudo code, by why does it need to be much more complicated than this? ]

Part AreaWrapper() {
  Part get(String name) {
      if(name.equalsIgnoreCase("area")) 
          return new Part("area",wrapped_part.getAsDouble("height")*wrapped_part.get<Double>("width"));
      else
          return wrapped_part.get(name);
  }
  Iterable<Part> asIterable() {
       return Parts.wrappingIterable(wrapped_part, Part p -> new AreaWrapper(p));
 }
}
```
> I am supposing Parts.wrappingIterable(Part p,Function f) returns a iterable<Part> that wraps the part P and and subclasses hasNext() to return f(hasNext())

### Deep Wrappers
Wrappers often need to change Part's that are deeper than the direct descendants of the Part that it is wrapping.

For example, suppose the function of the Area wrapper it to add the Area value to any Part of a Part that has Height and Width properties.
> May be that's what `Parts.wrappingIterable(wrapped_part, Part p -> new AreaWrapper(p));` does anyway?




















































































***
[Prev: Writing-a-Part](Writing-a-Part) \| Writing-a-Part-Wrapper \| [Next: JSON-and-the-Parts-Interface](JSON-and-the-Parts-Interface)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [The-Part-Interface---Changing-a-Part](The-Part-Interface---Changing-a-Part) | [Writing-a-Part](Writing-a-Part)  

