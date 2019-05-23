### All in one go
For those who like to get to the answer in one go, the following code does everything needed to make your algorithm into a Part function and a Part protocol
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