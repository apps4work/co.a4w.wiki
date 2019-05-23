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

The [Part Factory](Part-Factories) system enables algorithms to be implied by a character string reference to a the `Part`. For example a user might refer to "cutlines:xml:file://my/file" when she wants her file /my/file interpreted as XML, parsed into a `Part`, and the function `cutlines` to be applied to that `Part`.

For those who like functional programming and terse code, we provide utilites so that you can do all the wrapping in very few lines of java - to get to [the answer in one go](All-in-one-go).

If your algorithm is your secret sauce, or if is not pure Java, or requires resources not likely to be available to the client system, you will want your algorithm to run remotely from the client in your own server. [To make your algorithm remote](Making-your-algorithm-remote) requires a few more decisions, and a few lines of programming encode to those decisions.



