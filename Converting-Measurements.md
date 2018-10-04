# Simple Use Case: Converting Measurements

## What We Have
We have an STP which uses inches as unit of measurements.

## What We Want
We want to use millimeters as unit of measurement by wrapping the original STP.

## Questions and Answers
### How do we know that the original STP uses inches?
We should know because we don't want to wrap the same STP twice accidentally.
#### Answer
Requires any of
1. A PartSchema that can be read and says what units the subject Part is in
2. A 'units' property with defined possibilities (which is what the current wrapper looks for)
3. PHYSICAL_LENGTH represented as a smart-primitive with well-defined units (which is what the ValueTypes.PHYSICAL_LENGTH is)
4. A convention that if a part doesn't say the units then it is in X.
5. Outside knowledge - the actor choosing to wrap the part does so because it knows what the units are.

Similarly the result needs to be exposed in those same ways, so a client (including a re-wrapping by the same wrapper) knows what the 'output' units are.

### How do we identify the relevant items which need wrapping?
The relevant items is all geometrical data, i.e. points, shapes, texts including their position, and **possibly more**. The latter may be easily identifiable as values, but this is currently not enforced. The creator of the STP or of a wrapper in between may even have decided that `Position3D` is a good place to store a color. Transforming this would change the color, and even might create an invalid one.

But there is also other data like lengths (eg length of thread, but possibly stored as just a `double`), areas and bounding boxes, which would need special conversion.

#### Answer
1. Schema
2. ValveType (currently "isGeometry()")
3. ValueTypes.PHYSICAL_LENGTH


### How do we do the wrapping?
For most items it's simple multiplying with a factor or doing a scale transform, but for user classes (an example currently used is `DXFText`) the transformation is not obvious. There even may be values of classes unknown to us at implementation time.

#### Answer 
1. User classes are "smart-primitives" with a ValueType Object that knows about the valueType and how to do certain things.
2. We should not expect to do that which is intrinsically impossible: Either the valueType knows how to do it to the value, or the Wrapper knows how to do it, possibly by depending on what valueTypesdoes know. (like isGeometry() or get parts() [and return parts as PHYSICAL_LENGTH?].

If neither party knows, it can't be done, and the question becomes can we detect failure and if we can what do we do about failure (failure silently, throw an exception, ...)


















































































***
[Prev: VDY-3D-file-parsing](VDY-3D-file-parsing) \| Converting-Measurements \| [Next: none]  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [Use-Cases](Use-Cases) | [VDY-3D-file-parsing](VDY-3D-file-parsing)  

