
The programming language is an "implementation decision"? No!

Well, technically yes, because there are many languages that complied to JVM bytecodes, and our requirement is that programs run on the JVM.
So there is an implementation decision to choice among those languages, but the practical reality is that Java is the chosen language for Apps For Work, and it is not an implementation decision.

The reason for this is that the problem is to get programs to talk to programs, because it is programs that produce data, it is programs consume data, and it  is programs that add-value to data. 

The value that program adds might be coming of out of the head of human, but it is a program that stores that value into data.

The consumer of the data might be a human looking at a visual representation of what the data means, but it is a program that deciphers the data into a that visual representation.

Humans do not look at, write, or change 1s and 0s. Programs do.

It is not a datafile, available for a program to parse into data that it can work with, because that creates two problems and solves none. Making it "available" and "parsing". Making it available introduces humans to the process. I don't want to have to "make available" the data to a program. It's the program's job to get it. And if a program has chosen to serialize the data, and, in doing so, imposes on another program the need to deserialize it (parse it), I - as the human using this system - don't care. That's the programs' job.

So Java is the language for Apps For Work and the Part Interface is how the language is used communicate the data, and Schemas are how programs understand the data to the extent that their understanding isn't hardwired.

Java is the best choice because

1. It's [portable](A4W-is-a-Portable-Object). Billions of systems can run the JVM. Any that does not can be made to do so easily, or if not they need to be euthanized.

2. It's a powerful "traffic cop", meaning that it connects to anything. It communicates natively over TCP/IP, and through the JNI to other programming environments. (See, for example, the OPM Software Structure](OPM-Software-Structure), 
































***
[Prev: Priming-The-Pump](Priming-The-Pump) \| Why-Java \| [Next: Why-we-Might-Succeed](Why-we-Might-Succeed)  
Referenced by  [Contents](Contents) | [FAQs-Smart-Programming](FAQs-Smart-Programming) | [index](index) | [Priming-The-Pump](Priming-The-Pump) | [The-Part-Interface](The-Part-Interface)  

