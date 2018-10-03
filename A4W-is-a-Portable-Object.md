# An Application For Work (A4W, [formerly The STP](History-of-the-name) is a "Portable Object".

## It is an "Object" in the Computer Science meaning of the word.
Computers only deal with 1's and 0's, but Computer Scientists combine 1's and 0's to represent conceptually more complicated things, such as a number than can be bigger than 1, or a negative number, a rectangle, or the state of the universe.  Computer Scientists believe that anything can be described in a computer in 1's and 0's, as what they call "an object".  Anything that exists, or anything that could exist, an abstract anything, or anything that can be conceived of that could not exist. Computer Scientists cannot conceive of anything that cannot be described, in a computer, as "an object".

Computer Scientists represents objects, as 1's and 0's,  in various different ways, but they all convey essentially the same kind of information. One commonly used way is JSON; another is XML. These are "static" objects. That means that if you discovered from one of them the value of the answer to some question has being "42", the answer will always and forever be "42".

Object Oriented Computer Programming systems represent objects as a program. That means that if you discovered from one of them the value of the answer to some question has being "42", the answer is necessarily true only when you asked it. Whether asking the same question again will get the same answer depends on the program. Whether it makes sense for the answer to change depends on the "Object" that the program represents. You cannot represent the real object "Clock" as a JSON, because the answer to "what time is it?" is permitted to, required to, and expected to change when ask the question same again. A Clock is an "active" object. It ticks; it changes on its own.

An object presented by a program can potentially be changed.  A JSON or an XML object is just a string of 1's and 0's, so it can be changed into a different string of 1's and 0's, but that's not changing the concept object, that's creating a new conceptual object.  A Clock object, representing a real world clock on the wall, may allow the time to be set, just like the clock on the wall my allow you to set the hands. A Object representing a Rectangle may let you set the "height", say to 6, and "Width" , say to 7,  which means that if you ask it for it's Area, the answer is going to be 42, but wont be the same is after you set the height or width to something else. Such an object is "mutable" - it can be changed.  There is a way to ask the object to change, but the object is permitted to refuse to change. If there is nothing about an object that the object will permit to be changed, the object is said to be "immutable".

The A4W is an Object that is by design, an active mutable object, and therefore must be represented by a program. Note that does not mean than any particular A4W must be active and/or mutable. Just because the design enables it change on own, does not mean that any specific A4W does change on its own. And any particular A4W can choose to be "immutable".


The A4W is "Portable" in the sense that a file it portable. [explanations elsewhere: tl;dr: you can move, copy, delete, attach to an email, name, rename, download it].

Note that you can use  (as opposed to just move, copy, delete, email) a file as the thing that is represents (as opposed to just 1's and 0's)  if and only if you have have a program that understands how the thing the file represents is encoded in 1's and 0's.  If the thing that the file represents is a  program, then you must  have a program that treats a file as a program, and specifically one that treats that file as the kind of program that it is.  

* MS Windows is a program that treats files with names typically ending in ".exe", as bytes that can be copied into memory and given control to, so it will run the computer for a while.    

* A web browser is a program that treats files with names typically ending in ".js" (although it has better ways of identifying appropriate files), as a program written in JavaScript. The browser interprets the content of the file as instructions that it should obey. 
    
* A Java Virtual Machine ("JVM") is a program that treats files with names typically ending in ".class" or ".jar" as a file containing "byte codes" which are interpreted as instructions that it should obey.
    
* A Web Application Server is a program that treats files with names typically ending in ".war" as a program, with other data, that runs in a server, including programs that containing "byte codes" which are to be interpreted as instructions for a JVM,  so the Web Application Server will start a JVM and give it control and have it obey the "byte codes".

An A4W design choice that we have taken is that the program that is represents the object that the A4W represents be a file that is understandable by a JVM. The core reason for this decision is that JVM implementations exist for every interesting computer system, already exist on most computers, and can easily be downloaded and instantiated on all interesting computer systems.

This is similar to  a design decision that The program must be written in Java, but it is not quite the same. Although I guess 99%+ of the work done in  JVMs is from byte codes compiled from Java, there are other languages that have compilers that compile to the byte codes of a JVM.  https://en.wikipedia.org/wiki/List_of_JVM_languages lists 48 program languages (20* "existing" and 28 "new" languages) that compile to bytes codes for a JVM. As long as these produce valid .class and .jar files, they are just as good for the A4W as .class and .jar files produced by compiling Java.

***

(*)
Ada , Arden Syntax , COBOL , CFML, Railo, Lucee, Open BlueDragon, Common Lisp , CLforJava, Cypher , JavaScript , Nashorn, Mercury , Oberon , Pascal , MIDletPascal, Oxygene, Perl 6 , PHP , Prolog , TuProlog, Python , R , Rexx , Ruby , Mirah, Scheme , Kawa, SISC, JScheme, Tcl , Visual Basic


















































































***
[Prev: Data-vs-Function](Data-vs-Function) \| A4W-is-a-Portable-Object \| [Next: A4W-Technical-Structure](A4W-Technical-Structure)  
Referenced by  [Breaking-the-Chain](Breaking-the-Chain) | [Contents](Contents) | [Data-vs-Function](Data-vs-Function) | [FAQs-Smart-Programming](FAQs-Smart-Programming) | [index](index) | [Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work) | [Why-Java](Why-Java) | [Why-we-Might-Succeed](Why-we-Might-Succeed)  

