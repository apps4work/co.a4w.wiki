> fixme

I am going to solve this problem in the way that mathematicians solve problems:

> Assume the problem is solved

For programmers, this is actually how you write recursive solutions to problems.
> fixme me side bar
Trivial example. How to write a function F(n) to calculate N factorial.
1. Assume that I have function F(n) to calculate N factorial.
2. How can I use that? I can calculate N factorial as N*F(N-1).
3. Ergo: my function is  F(int N){return N*(N-1);}
4. Now the edge cases: how do I get started and how do I stop. In the case starting is not a problem, but stopping is.
5. F(int N){return if(N<=1) return 1; else return N*(N-1);}
6. done

> end side bar

For those who think this a joke, it isn't. In math is it "proof by induction", but in real life it's a useful thinking technical for some problems. Imagine a world in which your problem is solved, and ask what it looks like. Some of the thing you see in that world are the things you have to make true to solve your problem.



So, suppose the problem is solved. Every garment specification contains not only the geometry of the pieces but also the construction information. So it can be drawn in 3D or made into a garment.

And when the design is changed, the construction information is maintained or may be changed too.