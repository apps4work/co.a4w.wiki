> FIXME should be a sidebar

A Name Value Hierarchy is how everyone - programmers and normal people - describe everything. It is the semantic content of [JSON](JSON-and-the-Parts-Interface) and XML and programming Objects.
```
The Multiverse
  /Our_universe
    /The_milky_way   **Type="Galaxy"**
       /our_sun
         /earth
           /usa
              /com
                 /mydomain
                    /myserver
                      /myapplication  **Type="web application"**
                        /my_garment_collection
                          /my_shirt   **Type="sewn Product"**
                            /left_sleeve
                               /patterns
                                  /polygon
                                      /line
                                         /point
                                            /x   **Type="coordinate"**
                                               /digits **Type="number"**
                                                  /3
                                                     /1 **Type="bit"**
```
Unfortunately we make life gratuitously hard for ourselves when we make arbitrary distinctions in the hierarchy
```
The Multiverse
  /Our_universe
    /The_milky_way   **Type="Galaxy"**
       /our_sun
         /earth
           /usa
              /com
                 /mydomain
```
```                 
                    /myFILEserver **Type="file server"**
                      /myapplication  **Type="file folder"**
                        /my_garment_collection **="zip file"**
                          /my_shirt   **Type="folder in zip file"**
                            /left_sleeve  **Type="folder in zip file"**
                               /patterns    **Type="dxf file in zip file"**
                                  /polygon    **Type="AutoCAD format Section"**
```
```
                                      /line
                                         /point
                                            /x   **Type="coordinate"**
                                               /digits **Type="number"**
                                                  /3
                                                     /1 **Type="bit"**
```
None of those distinctions in the middle section actually help anybody. The distinctions relate to physical manifestations of the hierarchy that should not concern functional programs, and waste programming and make people have to do things they shouldn't need to do. The approach for the `Part interface` is to canonicalize the entire hierarchy from end-to-end,so that everything is just a named thing inside of a named thing, and where the "types" that the program(mer) needs to consider are semantic "types", not physical manifestations. So that , actually, [everything is an NVTH](Types-and-Schemas).


















































































***
[Prev: Canonicalization-of-Data](Canonicalization-of-Data) \| Everything-is-a-NVH \| [Next: Chapter-4-Apps-For-Work-in-the-Garment-Industry](Chapter-4-Apps-For-Work-in-the-Garment-Industry)  
Referenced by  [Breaking-the-Chain](Breaking-the-Chain) | [Canonicalization-of-Data](Canonicalization-of-Data) | [Contents](Contents) | [Economics-of-Software](Economics-of-Software) | [FAQs-Technical-Questions](FAQs-Technical-Questions) | [index](index) | [Priming-The-Pump](Priming-The-Pump)  

