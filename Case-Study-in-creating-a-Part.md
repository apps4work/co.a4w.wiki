## The Problem
We receive data that describes the panels of a garment. The outline of the panel is that actual cloth that goes on the body; it does not include the extra bits of cloth that a sewer needs to attach the panels togther: the seam allowance.

Clever algorithm writers (or, in this case, I) have written the algorithm that takes a java.awt.geom.Path2D (an instance of java object that defines the outline of a shape, and creates a new Path2D that describes the shape with seam allowances added. 
```
Shape shape_with_seam_allowance = 
         new SeamAllowance().addSeamAllowance(shape_without_seam_allowance, seam_allowance_width);     
```
Note that this algorithm has nothing to do with Parts, and that it is the algorithm that is the valuable work that programmers ought to be spending their time on. The algorithm can be used just as it is, by any competent Java programmer.

But to make that algorithm more valuable, we want  to wire it up to suppliers of data, and to consumers of the answers - especially ones who would like to get value from the algorithm without expending programmer resources.

###A Part Wrapper

The Part Wrapper enables the algorithm to be invoked in the Part process. For this, we have made some decisions about what within in the incoming Part we will interpret as being input to the algorithm.  Obviously your algorithm is more useful, the more general the input it will accept, although you should not be so open minded that your brain falls out. (There are Part functions that transformer schemas, and you might rely on the execution of those to "prepare" the incoming part into a part that needs your assumptions.

In this case, I have decied that any and all Path2D in the input Path in to used as input into my algoritmm.

You also make decisions about how the output of the algoritm will be presented in the output part. Again, you might choose to rely on Part transforms to make it suitable for more consumers.

In this case I decided that the output will be a property of the input Part that is called 'boundary' and contains list of Shapes, one per input Path2D, but with the seam allowance added.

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
                // Because of LazyPart this lambda called only when the consumer of the part we re creaing asks for the value() of part("boundary")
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
            // go down the heirarchy to see what else we can find to work on.
            for (Part p : part.parts()) {
                makeForApart(p, boundary);
            }
        }
    }
}

```
Ideally all Part Properties that implied computation should be Lazy, so that the answer received from your algorithm is the answer based on the state of the Part at the time the question is asked, not the state of teh Part at the time the Wrapper is constructed.

We could be a bit cleverer by using a LazyPartList. In the case implemented above all of the cutlines for all the Path2D's will be computed when the client asks for the 'boundary' PartList. A LazyPartList will not compute the cutlines for any Path2D until the request for that element of the List is made. NOte that LazyPartList would not know how many Path2D's there are, until it gets to the end of the list.

The Part Wrapper allows programmers dealing with Parts to construct usage of the algorithm with less knowledge of what the algorithm does, literally by using the wrapper Constructor.

##Part Function
A Part Function wraps up the construction of the Part Wrapper so that your algorithm can be used as a function:

```
p' = f(p);
```
in particular by composition tools that provide a high level interface (perhaps a GUI) to the composition of Part functions, with no knowledge of the functionality other than it supports that signature.

To make the algorithm in to a Part Function requires this:
```
package us.a4w.partfactory.cutline;

import co.a4w.api.Part;
import co.a4w.api.PartFunction;
import co.a4w.parts.Fpart;

/**
 * Subclass Fpart because it does most of the work to be a PartFunction
 * @author root
 */
public class CutlineFunction extends Fpart {

    private static final long serialVersionUID = 1L;

    @Override
    public Part apply(Part... parts) {
        // We only support a single Part as input
        Part part = PartFunction.onlyOnePart(parts);
        // return the result as a Wrapper
        return new CutlineWrapper(part);
    }
    
}
```
### part


