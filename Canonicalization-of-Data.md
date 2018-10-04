#### tl;dr
Any 'thing' can be represented in JSON. Add 'Types' so programs can understand what the 'thing' is. And we don't need syntax.
***

[Canonicalization](https://en.wikipedia.org/wiki/Canonicalization) is key to the development of Information Systems because it enables a program to work on more data, which raises the value of the program, which increases the likelihood that any given program will be written, which increases the value of presenting data in a canonical form.

The earliest computers stored 0's and 1's in forms that were entirely specific to a particular computer and program. A program (which would be entirely specific to that computer) would "know" that 0's and 1's at an entirely specific hardware physical location had significance "known" only to that program.

### 'Files' canonicalized collections of bits
The invention of "files" - named collections of bits - 0's and 1's - that separated the program from the knowledge of the physical location enabled programs to be written that manipulated the "files" in a general purpose way - for example to "move" or "copy" a file, or de-fragmenting disk space. Such programs are a core part of the "Operating System". This is canonicalization of 0's and 1's at a very primitive level. Important concepts are "opacity" and "description".
The content of the files is opaque to the operating system; it associates no meaning to the bits. But it can do the jobs of copying and moving and defragmentation because it has a description of the bits external to the bits themselves; specifically it knows the length - the number of bits that make up the file. On the other hand, the physical location of the bits is opaque to the program using the file. This implied a Programming Interface (API) so that program can read and write bits, without knowing where they are stored, and the program and operating system can maintain a common knoweldge of how may bits make up the file.

### 'Characters'
A convention that bits could be interpreted in groups of 6 (later 8, now up to 32) bits and deemed as representing characters such as "A" or "é" or "側" enabled programs to be written that maintained consistency between, for example, keyboard input, word manipulation, and printing. Unfortunately the conventions evolved erratically leading to confusion - perhaps between "é" and "側" - which is no longer a problem, having been resolved by description (the identification of a code page), and canonicalization (let's all use 'utf8'). Note that description and canonicalization work hand-in-hand. If data that described as "Ascii" needs to be passed to a program that requires 'utf8', a program can translate Ascii code points to the corresponding utf8 code points. This is not always perfect because the reverse case - a program expecting Ascii but reciveing utf8 can only be done if the utf8 charcaters contains only characters that are representable in Ascii. "A" yes,  "側" no, or "é" may be.

### 'Tables'
The success of [SQL](https://en.wikipedia.org/wiki/SQL) depended on the canonicalization of both the representation of data and the representation of a program.  The former being the idea that (all?) data could be represented as "tables" - set of columns and many rows. The latter being a specific language to express operation on such data. This enabled many programs to be written that did useful things with the data, so as to vastly improve the productivity of programmers for getting value out of data. A programmer can write SQL that says `SELECT sum(balance) from ACCOUNTS where customer_number=12345` without caring about how the data is stored, or how the relevant data is found. Another programmer can write indexing algorithms without caring what data it might index, and another can write access path optimization. None of them care about where the data files are kept by the hardware, or how an "A" is represented as bits. The programmers one line of SQL invokes use of thousands of lines of programs, and those same programs can get used by thousands of instances of one-of-of-SQL.

In spite of the intense desire of SQL fans, not all data fits comfortably in tables, and they have been forced to admit the existence of "unstructured" data. While this can mean a `Blob` of 0's and 1's that SQL does not understand, it has come to mean data that is structured, not in tables, but what programmers more generally call an `Object`.

### 'Objects'
The term `Object` is intentionally vague. It's merit is that it can represent "anything"[^Everything]. It's the Computer Science solution to the problem that programmers must represent "anything" that exists in 
the [real world](Canonicalization-of-Data#everything-is-an-nvh), or even an imaginary world. 
If someone can conceive of "it", some programmer must represent "it" on 0's and 1's if she is to do programming on "it".

>sidebar[^Everything]:
>## Everything is an NVH
>    A Name Value Hierarchy is how everyone - programmers and normal people - describe everything. It is the semantic content of [JSON](JSON-and-the-Parts-Interface) and XML and programming Objects.
>    ```
>    The Multiverse
>      /Our_universe
>        /The_milky_way   **Type="Galaxy"**
>           /our_sun
>             /earth
>               /usa
>                  /com
>                     /mydomain
>                        /myserver
>                          /myapplication  **Type="web application"**
>                            /my_garment_collection
>                              /my_shirt   **Type="sewn Product"**
>                                /left_sleeve
>                                   /patterns
>                                      /polygon
>                                          /line
>                                             /point
>                                                /x   **Type="coordinate"**
>                                                   /digits **Type="number"**
>                                                      /3
>                                                         /1 **Type="bit"**
>    ```
>    Unfortunately we make life gratuitously hard for ourselves when we make arbitrary distinctions in the hierarchy
>    ```
>    The Multiverse
>      /Our_universe
>        /The_milky_way   **Type="Galaxy"**
>           /our_sun
>             /earth
>               /usa
>                  /com
>                     /mydomain
>    ```
>    ```                 
>                        /myFILEserver **Type="file server"**
>                          /myapplication  **Type="file folder"**
>                            /my_garment_collection **="zip file"**
>                              /my_shirt   **Type="folder in zip file"**
>                                /left_sleeve  **Type="folder in zip file"**
>                                   /patterns    **Type="dxf file in zip file"**
>                                      /polygon    **Type="AutoCAD format Section"**
>    ```
>    ```
>                                          /line
>                                             /point
>                                                /x   **Type="coordinate"**
>                                                   /digits **Type="number"**
>                                                      /3
>                                                         /1 **Type="bit"**
>    ```
>    None of those distinctions in the middle section actually help anybody. The distinctions relate to physical manifestations of the hierarchy that should not concern functional programs, and waste programming and make people have to do things they shouldn't need to do. The approach for the `Part interface` is to canonicalize the entire hierarchy from end-to-end,so that everything is just a named thing inside of a named thing, and where the "types" that the program(mer) needs to consider are semantic "types", not physical manifestations. So that , actually, [everything is an NVTH](Types-and-Schemas).


Programming systems have many different realizations of `Object`, but many (most? all?) can be canonicalized as a Name/Value Hierarchy. That is to say an Object consists of a series of Named Values, where some of the Values are themselves Objects.

[JSON](https://www.json.org/) is a widely used syntax for expressing a Name/Value Hierarchy as a string of characters. JSON's evolution is a "modern day standard" story. It was created by one person, [Douglas Crockford](https://en.wikipedia.org/wiki/Douglas_Crockford), not a committee; it was adopted because of its usefulness not by edict. It became a standard by Douglas Crockford's declaration and a Standard by adoption as is by a Standards Body.

### Syntax
JOSN's wide adoption can reasonably be interpreted as an accepted form of canonicalization of Name/Value Hierarchies, _as a character string syntax_, and by implication Name/Value Hierarchies abstract of syntax. Most programs and programmers don't deal with syntax (except when swearing at compilers for "syntax error"). For example in javascript the typical involvement with JSON-as-a-string is
```
   var o = JSON.parse(json_as_a_string);
   ...// all interesting work is performed on javascript objects
   var json_as_a_string = JSON.stringify(o);
```
that is to say all the interesting work is done operating on the NVH in the form of a native (javascript) object. The manifestation as a string is only necessary when force to communicate _as a string_, which is introduces all the complexities of syntax necessary to to create a linear string out of a complex structure. The syntax describes the structure in ways that are unnecessary in the NVH's native object representation:
* [ represents beginning of the string representation of an array
* { represents beginning of the string representation of an object
* " represents beginning of the string representation of an string
* " represents end of the string representation of an string, unless it is preceded by \ in which case it doesn't end the string.
* etc.

In any decent programming system the length of a String is a known fact that is not determined looking for a " that is not preceded by a \\. Inserting a " in the middle of a string does not confuse the programming system into thinking the string stops at the ", nor change the meaning of what is "after" the string. These are problems caused by reducing the NVH to a string. There are non-decent programming languages, specifically C and C++, which have _exactly_ that problem but using the character whose byte value is zero, rather the quote character as the terminator, on the grounds that users can't type the character whose byte value is zero. However malicious programs can, so the result of the that idiotic programming idiom was "buffer overruns" and the birth of the multi-billion dollar disaster - the malware industry. The representation of complex structures as flat strings is an accident waiting to happen.

### Name/Value Hierarchy
Therefore the true ("should be") canonicalized form of data exchange between two programs is the NVH, *abstract of any syntax*. Representation as a String in JSON format should be no problem, when it is necessary, but should not be a necessary part of communication between the programs.

[The Part Interface](Chapter-x-The-Part-Interface) is defined with intention of being a convenient, uniform, and adequately powerful programming interface across which two programs can communicate an NVH.

### Types
NVH's on their own aren't enough to modularize the semantics of the data. We need [Types and Schemas](Types-and-Schemas).

























































































***
[Prev: The-Production-Process-diagram](The-Production-Process-diagram) \| Canonicalization-of-Data \| [Next: How-To-Get-Paid](How-To-Get-Paid)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [The-Feedback-Loop](The-Feedback-Loop) | [The-Production-Process-diagram](The-Production-Process-diagram)  

