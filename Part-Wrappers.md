### Part Wrapper

The Part Wrapper enables the algorithm to be invoked in the Part process. 
The Part Wrapper allows programmers dealing with Parts to construct usage of the algorithm with less knowledge of what the algorithm does, literally by using the wrapper's Constructor. But this still in the realm of programming.

For this, we have made some decisions about what within the incoming Part we will interpret as being input to the algorithm.  Obviously your algorithm is more useful, the more general the input it will accept, although you should not be so open minded that your brain falls out. There are Part functions that transformer schemas, and you might rely on the execution of those to "prepare" the incoming part into a part that needs your assumptions.

In this case, I have decided that any and all Path2D in the input Part are to be used as input into my algorithm.

You also make decisions about how the output of the algorithm will be presented in the output part. Again, you might choose to rely on Part transforms to make it suitable for more consumers, but you have to define a rule so they know where they are starting. 

In this case I decided that the output will be a property of the input Part that is called 'boundary' and contains list of Shapes, one per input Path2D, but with the seam allowance added.

You could, of course, wrap your algorithm up in a number of different ways with different assumptions about where, in the incoming part, to find the input, and where, in the outgoing Part, to put the answer(s).

So the implementation of the Part Wrapper is this:
```
package us.a4w.partfactory.cutline;

import co.a4w.annotations.NotNull;
import co.a4w.api.Part;
import co.a4w.geom.types.GeometryTypes;
import co.a4w.parts.Apart;
import co.a4w.parts.LazyPart;
import co.a4w.parts.ValuePart;
import co.a4w.types.Types;
import co.a4w.wrappers.PartWrapper;
import java.awt.geom.Path2D;

/**
 *
 * Subclass PartWrapper because it does almost all the work of being a
 * PartWrapper
 */
public class CutlineWrapper extends PartWrapper {

    /**
     * provide an explicit serialVersionUID, because default serialVersionUID
     * causes issues on deserialization of parts.
     */
    public static final long serialVersionUID = 1L;

    /**
     *
     * The required constructor ...
     */
    public CutlineWrapper(@NotNull Part part) {
        super(part);
// add a Lazy part to the output part (the wrapper) 
        super.setOverride(new LazyPart("boundary", Types.PARTLIST,
                // Because of LazyPart, this lambda called only when the consumer of
                // the part we are creating asks for the value() of part("boundary")
                () -> {
                    Apart boundary = new Apart("boundary");
                    makeForApart(part, boundary);
                    return boundary;
                }));

    }
/**
 * 
 * Recursively transverse the Part looking for Parts with valueType() we have chosen to operate on.
 * and accumulating the output in 'boundary'
 * 
 * @param part
 * @param boundary 
 */
    private void makeForApart(Part part, Apart boundary) {
        if (GeometryTypes.PATH2D.isAssignableFrom(part.valueType())) {
            // this is input we want to deal with, so get it.
            Path2D path2D = part.value(GeometryTypes.PATH2D);
            // run our algorithm (we're simplifying here by assuming a fixed seam allowance width)
            Path2D cutlines = SeamAllowance.cutlines(path2D, 0.5d);
            // put the result in a Part
            ValuePart<Object> valuePart = new ValuePart<>("boundary", GeometryTypes.PATH2D, cutlines);
            // store the result in the boundary list.
            boundary.append(valuePart);
        } else {
            // go down the hierarchy to see what else we can find to work on.
            for (Part p : part.parts()) {
                makeForApart(p, boundary);
            }
        }
    }
}

```
For those who prefer terse code, we provide a function-based shortcut for Part traversal, which makes the entire wiring code be
```
package us.a4w.partfactory.cutline;

import co.a4w.annotations.NotNull;
import co.a4w.api.Part;
import co.a4w.geom.types.GeometryTypes;
import co.a4w.parts.Apart;
import co.a4w.parts.LazyPart;
import co.a4w.parts.ValuePart;
import co.a4w.types.Types;
import co.a4w.util.Parts;
import co.a4w.wrappers.PartWrapper;

public class CutlineWrapper extends PartWrapper {
    public static final long serialVersionUID = 1L;
    public CutlineWrapper(@NotNull Part part) {
        super(part);
        super.setOverride(new LazyPart("boundary", Types.PARTLIST,
                () -> {
                    Apart boundary = new Apart("boundary");
                    Parts.traverse(part,
                            (Part p) -> GeometryTypes.PATH2D.isAssignableFrom(p.valueType()),
                            (Part p) -> {
                                boundary.append(new ValuePart<>("boundary"
                                        , GeometryTypes.PATH2D
                                        , SeamAllowance.cutlines(p.value(GeometryTypes.PATH2D)
                                                , 0.5d)));
                            });
                    return boundary;
                }));

    }
```
Ideally all Part Properties that imply computation should be [Lazy](Lazy Parts), so that the answer received from your algorithm is the answer based on the state of the Part at the time the question is asked, not the state of the Part at the time the Wrapper is constructed.
