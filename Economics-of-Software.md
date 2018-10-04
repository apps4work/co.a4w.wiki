
It has been said that the business of Amazon is "scale", and has been pretty successful at doing that.
For the sake of argument let's assume that that statement is correct.

The entity that has the best scaling parameters of anything in existence is software. The cost of running a program once and the cost of running it n times is the same. It has zero incremental cost. Even for , perhaps especially for, very large n.

Ironically programming is the exact opposite. the cost of writing a program compared to the cost of writing a program that is n times more complicated is vastly more than n times.

The act of programming exhibits fierce diseconomies of scale. Diseconomies come from communications. A program that can be written by one person requires him to talk to nobody. 
 Add a second person and now they must spend some time communicating what each other is doing to the other one. Even if the communication was always perfect it takes time. In practice it's far from perfect and there's many communication errors. Add a third person and it gets exponentially worse. And a sufficient number of people and the project takes longer not shorter. Even with two people you're lucky if the programing task doesn't take twice as long.

Software designers solve that problem either deliberately or accidentally by making a lot of small programs instead of one large program. The Accidental part comes from evolution. Those who tackle really large programming problems are still doing it. Those who tackle relatively small programs eventually get to the end. And then they evolve their Small Program into larger program. It is a truism of computer science that a complex program that works evolved from a simple program that works. Complex programs that are written from scratch don't work.
 

This is the stove pipe problem because the small program written by A eventually gets to evolve into a big program. B's small program also gets to evolve into a big program but A's program and B's program bear little resemblance to each other and don't talk to each other, as a fairly direct consequence of A & B not talking to each other.

But person A's program and person B's program can work together when A and B have some givens that they take for granted. Nowadays if  a program consumes or produces a text value that text value would be recognizable by essentially any other program that consumes or produces a text value. It will most most likely be a utf-8 string and no program will confuse an a with a different character or even an e acute with a different funny French character.

The [`Part interface`](The-Part-Interface) is a 
[higher level form of data](Canonicalization-of-Data#everything-is-an-nvh) that programmers will take as a given. It is essentially taking the JSON data format which is pretty much a given and putting it into an API. It is taking a [programming environment](Programming-System) that is pretty much a given ... the jvm ... and uses it as the common place where programs talk to each other. It is using the web application server structure for programs that aren't just programs but have their own collection of data in things approximating to files.

Unfortunately the environment lacks actual data particularly when it comes to product specifications data. One could argue that product specification data is too commercially sensitive to be made available. In the same way that one can argue that personal information is too private to make available on the internet which is why Facebook never took off.

The interesting thing about programs is that they don't care what the data it is as long as it data they can understand.

Facebook programs can draw interesting conclusions from private and personal data that is anonymized. It only gets dangerous when it's connected to people.

Programs that work on data that was commercially useful 10 years ago may produce answers  that would have been useful  9 years ago, that are of no use now. The same programs will work on current data and produce answers that are current. The value comes jointly from having the program and having the data.

Just because programs know data does not mean that everyone that knows the data. People have put commercially sensitive numbers in spreadsheets and written secrets in Word documents using spreadsheet programs and word processing programs that are publicly available without the necessary implication that they are commercially sensitive numbers or Secrets become public. 

A program that ran on the Amazon website to help an Amazon retail customer reconfigure some parameters of a commercially sensitive product design does not mean that the authors of the program or indeed anybody else or even the retail customer have access to the commercially sensitive product design.

The bringing together of a lot of programs to do clever things to make products that are more valuable combined with the ability to make such products On Demand has to be the ultimate form all product value scaling.



















































































***
[Prev: Getting-Paid-for-Software](Getting-Paid-for-Software) \| Economics-of-Software \| [Next: Economics-of-Robots](Economics-of-Robots)  
Referenced by  [Apps-For-Work](Apps-For-Work) | [_book](_book) | [Chapter-1-The-Problem](Chapter-1-The-Problem) | [Contents](Contents) | [Getting-Paid-for-Software](Getting-Paid-for-Software) | [index](index) | [The-Part-Interface](The-Part-Interface)  

