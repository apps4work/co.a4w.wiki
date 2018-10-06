To make it abundantly clear, we are asking you to do something.


## If you have garment product data 
(e.g. you are a brand or pattern company or design school)

1. Ask your tool provider to provide software that will take "a product" from it's proprietary store and render it as an NVH.
    1. The ideal NVH is as a PartFromXXX() object
    1. The easiest NVH is probably JSON, or XML
    
1. Provide us a library of non-commercially sensitive instances of your Products in either the JSON, or XML or PartFromXXX form.

## If you are a 2D tool provider (e.g. 2D design tools).
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Develop software that will take "a product" from your proprietary store and render it as an NVH.
    1. The ideal NVH is as a PartFromYourStore() object
    1. The easiest NVH is probably JSON, or XML
   
1. If possible, provide the schema describing the NVH that your software produces.
    1. Ideally as a Part that implements PartSchema
    1. As JSON conforming to the the JSON Schema Schema
    1. Any computer readable form you have it
    1. Any form you have it

1. If your tool uses 2D patterns (e.g. design, nester), develop software that will accept patterns from Parts
    1. Ideally as a PartToXXX(part) with a specified Schema.
    1. As JSON or XML, with a specified Schema.

1. Recruit one of your good customers (brands) who can be persuaded to provide us a library of non-commercially sensitive instances of your Products in either the JSON, or XML or PartFromYourStore form

## If you are a 3D tool provider
1. Develop software that will accept a Part containing 2D patterns, an avatar, and construction information, for 3D presentation
2. Develop software that will produce from your proprietary store a Part with construction information gathered by your GUI.
1. Collaborate with Algorithm Writers on PartSchema for
     1. Avatars
     2. Construction information
     3. 2D patterns
  

## If you make Open Source Software
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Develop a PartFunction that analyzes a library of Parts with the same schema and deduces a proposed Schema, in PartSchema form, and a GUI that conveniently allows a human to correct it.

1. Develop a PartFunction that accepts two Schemas, in PartSchema form, and deduces a transform (as a Part) and a GUI that conveniently allows a human to correct it.

1. Develop a PartFunction that accepts a Part and a SchemaTransform, and returns the Part transformed into the target Schema.

## If you are an Algorithm writer
1. Review the technical documentation on The Part Interface and Apps For Work. Provide us with feedback and suggested changes to the content or presentation.

1. Collaborate with Tool Providers on PartSchema for
     1. Avatars
     2. Construction information
     3. 2D patterns

1. Develop, as PartFunctions, algorithms to add value to Parts
     1. The Billion Dollar App (adjusts patterns to fit Avatar)
     1. Propose Construction Information from 2D patterns
     1. Supply Avatar as Part
     1. Size Engine
 
## How It Comes Together: The Construction Information Project
![images/3D-and-construction-info.png](images/3D-and-construction-info.png)    
