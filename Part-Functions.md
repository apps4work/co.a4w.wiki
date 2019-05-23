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