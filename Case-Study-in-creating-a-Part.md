## The Use Case
We receive data that describes the panels of a garment. The outline of the panel is that actual cloth that goes on the body; it does not include the extra bits of cloth that a sewer needs to attach the panels togther: the seam allowance.

Clever algorithm writers (or, in this case, I) have written the algorithm that takes a java.awt.geom.Path2D (an instance of java object that defines the outline of a shape, and creates a new Path2D that describes the shape with seam allowances added. 
```
Shape shape_with_seam_allowance = 
         new SeamAllowance().addSeamAllowance(shape_without_seam_allowance, seam_allowance_width);     
```
Note that this algorithm has nothing to do with Parts, and that it is the algorithm that is the valuable work that programmers ought to be spending their time on. The algorithm can be used just as it is, by any competent Java programmer.

But to make that algorithm more valuable, we want  to wire it up to suppliers of data, and to consumers of the answers - especially ones who would like to get value from the algorithm without expending programmer resources.

## Wiring the Algorithm with Parts

This can be done by wrapping the algorithm in a [PartWrapper](Part-Wrappers) - which is a `Part` that combines and input part (the wrapped `Part`) with the result of applying your algorithm to that wrapped part.

Actually, in the ideal case, you would use a [LazyPart](Lazy-Parts) so that the PartWrapper has the result of the application of your algorithm as computed at the time when it used, rather than at the time when the PartWrapper is constructed.

A [Part Function](Part-Functions) wraps up the construction of the Part Wrapper so that your algorithm can be used as a function

The [Part Factory](Part-Factories] system enables algorithms to be implied by a character string reference to a the Part. For example a user might refer to "cutlines:xml:file://my/file" when she wants her file /my/file interpreted as XML, parsed into a Part, and the function'cutlines' to be applied to it.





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

