## The Problem
We receive data that describes the panels of a garment. The outline of the panel is that actual cloth that goes on the body; it does not include the extra bits of cloth that a sewer needs to attach the panels togther: the seam allowance.

Clever algorithm writers (or, in this case, I) have written the algorithm that takes a java.awt.geom.Path2D (an instance of java object that defines the outline of a shape, and creates a new Path2D that describes the shape with seam allowances added. 
```
Shape shape_with_seamallowance = new SeamAllowance().addSeamAllowance(shape_without_seam_allowance, seamallowance_width);     
```
Note that this algorithm has nothing to do with Parts, and that it is the algorithm that is the valuable bit of work that programmers ought to be sending their time on. The algorithm can be used just like it is, by any competent Java programmer.

But to make that algorithm more valuable, we want  to wire it up to suppliers of data, and to consumers of the answers.

###A Part Wrapper

The Part Wrapper enables the algorithm to be invoked in the Part process. For this, we have made some decisions about what within in the incoming Part we will interpret as being input to the algorithm.  Obviously your algorithm is more useful, the more general the input it will accept, although you should not be so open minded that your brain falls out. (There are Part functions that transformer schemas, and you might rely on the execution of those to "prepare" the incoming part into a part that needs your assumptions.

In this case, I have decied that any and all Path2D in the input Path in to used as input into my algoritmm.

You also make decisions about how the output of the algoritm will be presented in the output part. Again, you might choose to rely on Part transforms to make it suitable for more consumers.

In this case I decided that the output will be a property of the input Part that is called 'boundary' and contains list of Shapes, one per input Path2D, but with the seam allowance added.

So the implementation of the Part Wrapper is this:
```
public class CutlineWrapper extends PartWrapper {
    public static final long serialVersionUID = 1L;

    public CutlineWrapper(@NotNull Part part) {
        super(part);

        super.setOverride(new LazyPart("boundary", Types.PARTLIST,
                 () -> {
                    Apart boundary = new Apart("boundary");
                    makeForApart(part, boundary);
                    return boundary;
                }));

    }

    private void makeForApart(Part part, Apart boundary) {
        if (GeometryTypes.PATH2D.isAssignableFrom(part.valueType())) {
            Path2D path2D = part.value(GeometryTypes.PATH2D);
            boundary.append(new ValuePart<>("boundary", GeometryTypes.PATH2D, SeamAllowance.cutlines(path2D, 0.5d)));
        } else {
            for (Part p : part.parts()) {
                makeForApart(p, boundary);
            }
        }
    }

    @Override
    public String toString() {
        return "Cutline: " + super.toString();
    }
}
```

