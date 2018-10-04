
1. **Is it basic or advanced Java?**
Answer:  To get data into your Java program, or, from your programming into an A4W is fairly basic Java
programming. [What you do with your data is the hard part](Priming-The-Pump), and may well be advanced programming but that entirely depends on how difficult your data is to get at.
We cannot eliminate that difficulty, and you may or may not want to. See [Strategy](Strategy) and [The Incumbent Dilemma](The-Incumbent-Dilemma). 
That's the point of the A4W: to eliminate getting and putting the data as a problem, and let programmers
spend their efforts on the important work - doing smart things with the data.








1. **What does it mean to do ‘smart things’ with data?**
Answer:  Any product starts as an idea. Before that idea can be turned into a product, the idea must be refined
into precise specifications. That means the idea is captured as data, and then that data is added to or
changed. The additions and changes may be directed by professionals applying their expertise, by
designers expressing flair, or by purchasers making choices, through the GUI of a tool. In that case, the
“smart software” is the tool that helps the person perform the specified action(s). In other cases, the
smart software will perform operations without human intervention. For example, it may take and add a
photo realistic rendering of a product, or the instructions for manufacturing the product using a
particular tool, or re-sizing the product to fit a person, or verify that the product conforms to safety
regulations, and so on.





1. **Does the programming have to be Java?**
Answer:  Yes and no. Some of it must be Java as Java is the way into and the way out of the A4W. And the A4W
physically contains some programming (this must be Java as well).





1. **How can I use non-Java languages?**
Answer:  It’s easy, all one must do is use Java's Native Interface (JNI) to connect other languages.





1. **Why Java?**
Answer:  We chose Java because it is the "portable language of the internet" and the A4W is portable. see [Why Java](Why-Java).





1. **What does "portable" mean?**
Answer:  The A4W can be treated as a file - stored, copied, attached to an email, etc. It can be used by the
receiving system if it has some commonly available Java infrastructure. See [A4W-is-a-Portable-Object](A4W-is-a-Portable-Object)

3.6 : What does "used by the receiving system" mean?**
Answer:  This means that the content can be viewed, and possibly edited, by a human, and read by a program.





1. **Can an A4W be used by a machine for reading or editing?**
Answer:  Yes, that's the whole point. As machines and factories become more and more automated this is going to become critically important.
This will be a major factor in increasing accuracy and reducing time to market.





1. **What does my Java programming have to do?**
Answer:  To use data from an A4W your program must open the A4W `A4W.open( uri_of_stp );`, and read the
content by reading the Parts Interface. To make your data available to other A4W users, your program
must `implement co.a4w.api.Part`.





1. **What's that stuff that looks `Like this`**
Answer:  That is the exact Java you must write (plus the typical "housekeeping" Java that any
Java programmer knows).
























***
[Prev: FAQs-Making-Money](FAQs-Making-Money) \| FAQs-Smart-Programming \| [Next: FAQs-Technical-Questions](FAQs-Technical-Questions)  
Referenced by  [A4W-is-a-Portable-Object](A4W-is-a-Portable-Object) | [_book](_book) | [Contents](Contents) | [FAQs-Making-Money](FAQs-Making-Money) | [Frequently-Asked-Questions](Frequently-Asked-Questions) | [index](index) | [Priming-The-Pump](Priming-The-Pump) | [Strategy](Strategy) | [The-Incumbent-Dilemma](The-Incumbent-Dilemma) | [Why-Java](Why-Java)  

