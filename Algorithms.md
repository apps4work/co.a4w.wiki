
Consider these two numbers, stored in a computer, (let's pretend computers use decimal):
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

Instead when a number is transferred the numbers, in effect, labelled "little Endian" or "Big Endian" and some tiny little program will swop the order of the bytes so the recipient program does not get confused.

That little program is an "algorithm" - a very simple algorithm, but a very important one. YOu notice that it is a useless algorithm unless is provided with input: the number, it's endianness label, and the endianness of the recipient; and it's output must be used (by the recipient), instead of the original number; and to do anything at all it must get control. (Execute!).

***

FaceBook, Cambridge Analytica, and the Russians, have Machine Learning algorithms. These are more complicated algorithms. They also input (stolen personal information); they produce output (placing and content of provocative ads); and we have to be stupid enough to give them control.


