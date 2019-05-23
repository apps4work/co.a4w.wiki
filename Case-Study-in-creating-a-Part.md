## The Use Case
We receive data that describes the panels of a garment. The outline of the panel is that actual cloth that goes on the body; it does not include the extra bits of cloth that a sewer needs to attach the panels togther: the seam allowance.

Clever algorithm writers (or, in this case, I) have written the algorithm that takes a java.awt.geom.Path2D (an instance of java object that defines the outline of a shape, and creates a new Path2D that describes the shape with seam allowances added. 
```
Shape shape_with_seam_allowance = 
         new SeamAllowance().addSeamAllowance(shape_without_seam_allowance, seam_allowance_width);     
```
Note that this algorithm has nothing to do with Parts, and that it is the algorithm that is the valuable work that programmers ought to be spending their time on. The algorithm can be used just as it is, by any competent Java programmer.

But to make that algorithm more valuable, we want  to wire it up to suppliers of data, and to consumers of the answers - especially ones who would like to get value from the algorithm without expending programmer resources.

This can be done by wrapping the algorithm in a `PartWrapper` - which is a 'Part` that combines and input part (the wrapped `Part`) with the result of applying your algorithm to that wrapped part.

Actually, in the ideal case, you would use a [`LazyPart`](Lazy Parts) so that the PartWrapper has the result of the application of your algorithm as computed at the time when it use, rather than at the time when the PartWrapper is constructed.

## Wiring the Algorithm with Parts
### Part Wrapper

The Part Wrapper enables the algorithm to be invoked in the Part process. For this, we have made some decisions about what within the incoming Part we will interpret as being input to the algorithm.  Obviously your algorithm is more useful, the more general the input it will accept, although you should not be so open minded that your brain falls out. There are Part functions that transformer schemas, and you might rely on the execution of those to "prepare" the incoming part into a part that needs your assumptions.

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
Ideally all Part Properties that imply computation should be Lazy, so that the answer received from your algorithm is the answer based on the state of the Part at the time the question is asked, not the state of the Part at the time the Wrapper is constructed.

We could be a bit more clever by using a LazyPartList. In the case implemented above all of the cutlines for all the Path2D's will be computed when the client asks for the 'boundary' PartList. A LazyPartList will not compute the cutlines for any Path2D until the request for that element of the List is made. Note that LazyPartList would not know how many output Path2D's there are until it gets to the end of the input Path2D list.

The Part Wrapper allows programmers dealing with Parts to construct usage of the algorithm with less knowledge of what the algorithm does, literally by using the wrapper's Constructor. But this still in the realm of programming.

## Part Function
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
### Part Factory Protocol
The Part Factory system enables algorithms to be implied by a character string reference to a the Part. Typically this is used to help MasterPartFactory() determine the appropriate program for interpreting a Stream source (such as a file content or a JSON string) into a Part, but it can also be used to change a Part into a different Part. For example
```
xml:file://my/file
```
instructs MasterPartFactory to read the file and interpret it as XML to create a Part. 
But this:
```
cutlines:xml:file://my/file
```
instructs MasterPartFactory to apply the 'cutlines' algorithm to the Part it obtains from `xml:file://my/file`.

But that requires that MasterPartFactory knows how to resolve the character string 'cutlines' to the appropriate algorithm. 
These character strings between the colons are called 'protocols'. You make your algorithm, that you have made a PartFunction, be a protocol by naming your PartFunction class `us.a4w.partFactory.PROTOCOL.PartFactory` substituting `PROTOCOL` with the protocol name you choose. e.g. `us.a4w.partFactory.xml.PartFactory` is you chose the protocol name 'xml'.

Obviously you risk name clashes by using a short name.
If the protocol name contains one or more periods then the entire protocol name is assumed to be the package of your `PartFactory` class, so you can like avoid name conflicts by using a domain name that you control, in the normal convention of java package names.
For example if you create a PartFunction class call com.mydomain.myprotocol.PartFactory then a user can invoke your algorithm by referring to a Part as
`com.mydomain.myprotocol:xml:file:///my/folder/file`
or `com.mydomain.myprotocol:http://his.domain.com/hisfolder/file.xml`

### All in one go
For those who like to get to the answer in one go, the following code does everythig needed to make your algorithm into a Part function and a Part protocol
```
package us.a4w.partfactory.cutline;

import co.a4w.api.Part;
import co.a4w.api.PartFunction;
import co.a4w.geom.types.GeometryTypes;
import co.a4w.parts.Apart;
import co.a4w.parts.Fpart;
import co.a4w.parts.LazyPart;
import co.a4w.parts.ValuePart;
import co.a4w.types.Types;
import co.a4w.util.Parts;
import co.a4w.wrappers.PartWrapper;

public class PartFactory extends Fpart {

    private static final long serialVersionUID = 1L;
    static final String PROPERTY_NAME = "boundary";

    @Override
    public Part apply(Part... parts) {
        final Part part = PartFunction.onlyOnePart(parts);
        return new PartWrapper(part,
                new LazyPart(PROPERTY_NAME, Types.PARTLIST,
                        () -> {
                            Apart boundary = new Apart(PROPERTY_NAME);
                            Parts.traverse(part,
                                    (p) -> GeometryTypes.PATH2D.isAssignableFrom(p.valueType()),
                                    (p) -> {
                                        boundary.append(
                                                new ValuePart<>(PROPERTY_NAME,
                                                        GeometryTypes.PATH2D,
                                                        SeamAllowance.cutlines(
                                                                p.value(GeometryTypes.PATH2D),
                                                                 0.5d)
                                                )
                                        );
                                    });
                            return boundary;
                        }));

    }
    
}
```

### Making your algorithm remote

Making your algorithm execute in your server on behalf of a Part client running in some other computer, you need 
1. a decision on the name of the function as a remote function
2. a port for the function to be served on
2. a Server, with code below:
4. And your must start the server, eg as in the main() method.

```
public static class Server extends RemoteFunctionServer {

        static int port = 0;
        static String name_of_function = ApplyMirroring.class.getCanonicalName(); //anything that's agreed between client and server
         public Server() {
            super(name_of_function, port, ApplyMirroring.class);
        }

        /**
         *
         * @param args
         */
        public static void main(String[] args) {
            new Server().start();
        }

    }
```
To access the server the client needs a stub, which encodes the name and port, and the URL of the host that you are running the function on. This stub is used as the Part Function, instead of the one we created above.
(Fixme: make the remote example use the same cutlines algorithm)
```
public static class Remote extends RemoteFunction {

        static String host = null; // server where function is located
        static int port = 0;
        static String name_of_function = ApplyMirroring.class.getCanonicalName(); //anything thats agreed between client and server

        /**
         *
         */
        public Remote() {
            super(host, port, name_of_function);
        }

        public static Part wrap(Part part) {
            return new Remote().apply(part);
        }
    }
```

