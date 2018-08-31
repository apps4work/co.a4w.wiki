> fixme

I am going to solve this problem in the way that mathematicians solve problems:

> Assume the problem is solved

For programmers, this is actually how you write recursive solutions to problems.
> fixme me side bar

Trivial example. How to write a function F(n) to calculate N factorial.
1. _Assume that I have function F(n) to calculate N factorial_.
2. How can I use that? I can calculate N factorial as N*F(N-1).
3. Ergo: my function is  F(int N){return N*(N-1);}
4. Now the edge cases: how do I get started and how do I stop. In the case starting is not a problem, but stopping is.
5. F(int N){return if(N<=1) return 1; else return N*(N-1);}
6. job done.

> end side bar

For those who think this a joke, it isn't. In math is it "proof by induction", but in real life it's a useful thinking technical for some problems. Imagine a world in which your problem is solved, and ask what it looks like. Some of the thing you see in that world are the things you have to make true to solve your problem.



So, suppose the problem is solved. Every garment specification contains not only the geometry of the pieces but also the construction information. So it can be drawn in 3D or made into a garment without any additional information - without any human intervention.

And when the design is changed, the construction information is maintained or may be changed too.
How to do that is work for you programmers but it looks pretty straightforward.

* Changing the size of a piece does not change the construction information. If I need to sew side A1 of piece A to side B1 of piece B, then I'm still going to need to do it if I make piece A smaller. But that side A1 and side B1 have to be the same length, so the programming can also know that size B1 needs to be smaller and so piece B needs to smaller.
    * Yes, Ms. Designer Reader, I understand that there are exceptions to these rules. For example, sometimes side A1 is not the same length as side B1. Perhaps several pieces are to be sewn to piece A along side A1, and B is just one of them. But that fact is already in the Construction Information, so the programming knows and can deal with it. 
You might ask how did it get there. The answer is: we assumed we solved that problem.

* 