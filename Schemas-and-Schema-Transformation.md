
The purpose of a Part is to abstract the access to data - the value and its type. There are myriad of ways and places that data can be found, kept and, updated. That's the job of the Part to do, and to hide it from the consumer of the data.

The Part does nothing about the semantics of the data other than providing the vehicle - Type - from which an intelligent recipient can determine semantics, and, for known case, an object ValueType that can handle known semantics, and a dumb recipient can be protected from some errors.

In general a Part recipient will require the data provided across the Part interface to conform to some Schema. The idea that Schemas will exist, uniquely and universally accepted, for data is utopian. Reality will always be that Schemas sometime exist, sometimes are defined, and might only rarely  be unique.

Therefore our approach is to acknowledge the reality that data will be in a variety of schema even when it conveys the same semantics. To quote a reviewer "Surely we can all agree on the schema for a point" (a pair of coordinates). Well surely we can all agree on which side of the road to drive on? Surely we can all agree on the units of length? (Let's all use what Americans call "standard units" (inches), or may be what the rest of the world calls Standard Units (SI) (meters), or the British compromise for cloth (meters for the width and yards for the length). The reality is for good reasons, sometimes, and historic reasons, almost always, we don't have a single schema for anything.

For humans, such complexity is a mess, which typically turns into "political" disagreement. Typically everyone agrees that there should only be one, as long as it is their one. In software, it is a mess, but we can organize and it ceases to be a problem. 
When was the last time that you, as normal user of a computer, noticed that we nerds have never agreed on the right order for bytes within a number. When was the last time your bank debited you a $100000 instead of $1 because the PC on which you scheduled the transaction keeps its bytes in a different order from the big computer that executed the transaction. It does not happen. The nerds organized the software to care take of the problem, so it isn't a problem.

Schema Transform is the organization of the mess of different schemas to make it not be a problem.

In general 
```
           if(TypeFromSchema(myschema).isAssignableFrom(part.type()) {
                 // handle it my way
                 MyObject o = part.value(TypeFromSchema(myschema))
           } else {
               // cant deal with it semantically
           }

           Type myType = TypeFromObject(MyObject.class)
           if(myType.isAssignableFrom(part.type()) {
                 // handle it my way
                 MyObject o = part.value(myType)
           } else {
               // cant deal with it semantically
           }
```

`TypeFromSchema(myschema).isAssignableFrom(part.type()` and `myType.isAssignableFrom(part.type()` ask if the data value can be made in the schema or object that I'd like it, and, if so, `MyObject o = part.value(TypeFromSchema(myschema))` and `MyObject o = part.value(myType)` gets it that way.

This is not magic, or pie in the sky. It implies background work to do the transformation, which means someone where has written the program to do the transformation, which also requires that the data is semantically consistent so that the transformation is logically possible.  But the consuming program does not need to care. And the organization of schemas, and sub-schemas, and transformations of sub-schemas, reduces that effort to do the programming because great deal of what otherwise would be replicated work can be factored out.
