# Simple Use Case: Changing Style Size

## What We Have
We have a style of size L. 
We have the background to do conversion of sizes, i.e. we know that how to transform cut lines, sew lines and so on.

## What We Want
We want to convert that into size XXL.

## Questions and Answers
### How do we identify the basic items of interest?
The basic items are cut lines, sew lines *and so on* (which may depend on the STPs creator or wrappers).  
#### Answer
The answer to this class of question is going to be the
1. Schemas
2. ValueTypes
3. Because I just know
4. Because something outside told me.

Obviously we want it to be 1 & 2 - but if it's 3 or 4 that may be how some programmer feeds his family, at least until some other programmer figures out 1 and/or 2.


### How do we know how to transform them?
Even if we know the format transformation is not always simple. And we might not know it at all.
#### Answer
Established expert opinion in the industry is that such a transform is _impossible_ - it can only be done by a human. Therefore I assume that it is *hard*, but not impossible, and that it is a high-value operation (because it displaces expensive professional skills), and we should not expect to deal with _how_ to do it herein, but only deal with making sure that that the mechanism is available for that clever/valuable code to work.

### How do we identify depending items?
Depending items are eg thread lengths, areas, bounding boxes, i.e. items which depend on the shape of the style parts. They often may have been introduced by a former wrapper, but our wrapper would need to convert them too, otherwise the STP would be inconsistent.
#### Answer
Schemas, ValueTypes

### How do we recalculate depending items?
They may possibly have been introduced by a former wrapper, but as we are wrapping again this former wrapper will not know of the size change. So we have to recalculate them somehow.
#### Ideas
* If we had a way to know what wrappers are important here we could rewrap our enlarged STP again with the same wrapper. But that introduces another questions: How do we identify the wrappers of importance? And what happens if we no longer have access to former wrappers because this access so far is optional.
* If we had depending wrappers which don't cache a value but always recalculate it we could mark them as *bubble-up**, which means that they would always stay top-most *somehow*, so any new wrappers would be wrapped by them, too. But that creates a whole bunch of other problems.
#### Answer
Wrappers should, in general, if not always, be lazy.

A wrapper that converts physical lengths should, in effect intervened in the "value()" call from its client and multiply the result it gets from the wrapped part.
```
   value(name) {
      if(name means a physical length in millimeters) 
           return (1./25.4) * wrapped_part.value(name)
      else
           return  wrapped_part.value(name)
   }
```
It should not, for example, cache the value of `wrapped_part.value("width")` in its constructor,  and then return `(1./25.4) * cached_value` on the value() call.

We have issues when many values can be returned each of which requires the same (expensive) operation. Currently the Box Wrapper that is asked for the x, y, width, /height of its wrapped_part's box, it computes the box 4 times. The  obvious solution is to cache the box, and to invalidate the cache on any "write" operation that passes through it to the wrapped part. This only works for "inactive" wrapped parts. If we allow "active" parts, all caching has to be prevented, or we "embrace change" (so the wrappers gets a callback when the Part changes so that it can invalidate its cache).

>They may possibly have been introduced by a former wrapper, but as we are wrapping again this former wrapper will not know of the size change. So we have to recalculate them somehow.

> If we had a way to know what wrappers are important here we could rewrap our enlarged STP again with the same wrapper.

That's not how I see Wrappers working. A Wrapper does not (usually) change a part; it only changes the answer that is returned to its client. A client/wrapper that expects lengths in inches from a Part does not know or care whether it is getting inches from a part that is written in inches, or from a part written in millis that is wrapped in the millis_to_inches wrapper.  A client that receives a "large" sized part does not know that it is a wrapper is making it large out of a medium sized part.  If the medium-sized part is in inches but it is actually a millis-to-inches wrapper wrapping a medium-sized-millis part, then it doesn't know or care. The millis-to-inches wrapping isn't operation performed on the wrapped part, it is a 'live' operation that is performed whenever a physical length property part is accessed. It does not need to "rewrapped". Ignoring performance (and therefore ignoring caching) the same is true of medium-to_large wrapping.

That does not prevent the existence of wrappers that actually change the wrapped part. A wrapper might actually "Set" the geometry of the wrapped (medium-sized) it into a Large sized Part. The "set" API exists, therefore it could be used. The part could also refuse to allow itself to be changed and throw an ImmutablePartException instead.

The difference between "changing the part" and "making it appear like you have changed the part" is a subtle difference - which gets important if you share parts. It is similar to an Editor changing a document - is it changing the document you opened, or is it changing a memory copy of the document you opened. It depends what editor you are using.

So my picture of a wrapper is of a permanent addition to the part.
```
 Part B = new Somewrapper(part A);
```
makes B a permanently existing part, that is different from part A (by whatever it is that somewrapper makes different).

Subtle issues are what happens if A is mutable and someone changes part A, but not through the captured interface that B has. It starts to cry out for a listener interface for B to know when A changes.
 





***
[Prev: Canonicalization-of-Data](Canonicalization-of-Data) ************** Changing-Style-Size ************** [Next: co-a4w-create-A4wCreator](co-a4w-create-A4wCreator)  
Referenced by [An-A4W-file](An-A4W-file)|[Autototes](Autototes)|[Canonicalization-of-Data](Canonicalization-of-Data)|[Use-Cases](Use-Cases) 

