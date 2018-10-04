
Consider these two numbers, stored in a computer, (let's pretend computers use decimal; and, techies, tolerate my slight simplification):
```
  1000000
  0000001
```

Which one represents a million, and which one represents 1?

The answer is "it depends". It depends on the computer you are using. 
Banks typically use computers for the first number is a Million.
PCs and phones use computers for which first number is 1 and the second is a one Million.

THis is why when you use your phone to transfer $1, your bank's computer often confuses the request and transfers a $1,000,000 instead.

**No it doesn't!**

***
There are so called "little Endian" computers and "Big Endian" computers.
Back in the day this was a big problem (ironically, in the transfer of data from IBM PCs to IBM Mainframes). 

It is no longer a problem. Not because either "little Endian" computers or "Big Endian" computers have been abolished.

Instead when a number is transferred between computers the numbers are, in effect, labelled "little Endian" or "Big Endian" and some tiny little program will swop the order of the bytes so the recipient program does not get confused.

That little program is an "algorithm" - a very simple algorithm, but a very important one. You will notice that it is a useless algorithm unless it is provided with input: the number, it's endianness label, and the endianness of the recipient; and it's output must be used by the recipient, instead of the original number; and to do anything at all it must get control. (Execute!).

Imagine you had to do that manually. Not the swapping of the bytes, but telling a computer that the output file you retrieved from the LIttle Endian computer, needs to be operated on by the byte-swap-algorithm get it ready for the Big Endian computer. There was a day, you would have had to do that. But you don't want to be involved. You want the whole thing taken care of by programs talking to programs. Then, and only then, is the problem no longer a problem.

***

FaceBook, Cambridge Analytica, and the Russians, have Machine Learning algorithms. These are more complicated algorithms. They also require input (stolen personal information); they produce output (placing and content of provocative ads) that must be used; and we have to be stupid enough to give them control.

***
An algorithm might be as simple as swapping the Human Solutions representation of a pattern piece [which represents the Cut lines as polygon a certain distance (seam-allowance) outside of the piece to a Gerber representation of the piece [which represents the seams as a polygon a certain distance (seam-allowance) inside of the cut lines.
Of course we could just agree that one or the other is right, but that isn't going to happen, at least not for every possible set of alternatives, or we could just fix it with an algorithm.

As long as we have a system that allows that (even that rather simple) algorithm to get its input, the piece polygon  and the label (HS or Gerber) and what the recipient expects; that causes the recipient to use the output; and it gets control in the work flow, it is far more practical to solve the problem with a program, that to reach a universal agreement of a single form of everything.

***
A Machine Learning Algorithm might be applied to discovering better products. 
Target is renowned for it's "Big Data" ability, to shake out nuggets from it's sales and demographic data, to "target" customers with surgical precision. It is slightly less well known that they are a major apparel design and manufacturing operation. 
Given canonicalised product specification, such as all the dresses designed, manufactured and sold by Target, and the corresponding sales and demographic data, Machine Learning Algorithms should come up with predictions on dress designs that would be prefered by the customers and therefore sell better.

> if the idea that an algorithm can design dresses seems impossible to you, remember that it's just a bunch of numbers. As long it is semantically sensible numbers (not just a bunch of 1s and 0s), discovering correlations between the numbers that present dress and the number that represent sales is no different from using numbers to influence elections.

***

Automation is all about Algorithms. Simple or complex algorithms. It is about using software to replace tedious human actions, or actions that require the processing of too much data, too fast, and too much precision for a human to handle.

Creating an automated system is about connecting algorithms together. Programs talking to Programs. Whether the algorithms are fixing historical accidents (like endians and Seam allowance), or future accidents (Version 2 of something), or enabling a granularity of control - as needed by On Demand Manufacturing - or producing product designs and specifications that can be customized to customer requirements with surgical precision, to create higher value products, it is all about algorithms and our ability to efficiently and effective deploy them, and the ability of algorithm creators to appropriate their share of the value created.





***
[Prev: eco-systems](eco-systems) \| Algorithms \| [Next: Tech-Packs,-STPs-and-Apps-For-Work](Tech-Packs,-STPs-and-Apps-For-Work)  
Referenced by  [_book](_book) | [Chapter-2-The-Solution](Chapter-2-The-Solution) | [Contents](Contents) | [eco-systems](eco-systems) | [index](index)  

