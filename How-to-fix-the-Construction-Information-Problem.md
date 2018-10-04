I am going to solve this problem in the way that mathematicians solve problems:

```
Assume the problem is solved
```

For programmers, this is actually how you write recursive solutions to problems.[^Trivial]
>sidebar[^Trivial]: 
>### Trivial example of solving a problem by assuming that you have solved it.
>How to write a function F(n) to calculate N factorial.
>1. _Assume that I have function F(n) to calculate N factorial_.
>2. How can I use that? I can calculate N factorial as N*F(N-1).
>3. Ergo: my function is  F(int N){return N*(N-1);}
>4. Now the edge cases: how do I get started and how do I stop. In the case starting is not a problem, but stopping is.
>5. F(int N){return if(N<=1) return 1; else return N*(N-1);}
>6. job done.


For those who think this a joke, it isn't. In math it is "proof by induction", but in real life it's a useful thinking technique for solving some problems. You imagine a world in which your problem is solved, and ask what it looks like. The things you see in that world are the things you have to make true to solve your problem.

So, suppose the problem is solved. Every garment specification contains not only the geometry of the pieces but also the construction information. So it can be drawn in 3D or made into a garment without any additional information - without any human intervention.

And when the design is changed, the construction information is maintained or may be changed too.
How to do that is work for you programmers but it looks pretty straightforward.

* Changing the size of a piece does not change the construction information. If I need to sew side A1 of piece A to side B1 of piece B, then I'm still going to need to do it if I make piece A smaller. But that side A1 and side B1 have to be the same length, so the programming can also know that size B1 needs to be smaller and so piece B needs to smaller.
    * Yes, Ms. Designer Reader, I understand that there are exceptions to these rules. For example, sometimes side A1 is not the same length as side B1. Perhaps several pieces are to be sewn to piece A along side A1, and B is just one of them. But that fact is already in the Construction Information, so the programming knows and can deal with it. 
You might ask how did it get there. The answer is: we assumed we solved that problem.

The harder cases are where the construction information has to changed. This would be when the designer decides to make non-sizing change to the design.

* Suppose she wants to make a slit, or a dart, or a gather. Probably by picking an icon and dragging to the place she wants it on the dress. So the program adds the construction information for the slit, dart or gather into the construction information for the dress, because the slit, dart or gather came with construction information.

* Suppose she wants to add a collar, or a belt, or a jacket. Not by adding individual pieces, but by picking them out of a library. They come with construction information too.

* Suppose she want to add a new feature to the design. Let's suppose she's the inventor of the Princess Seam, which is, basically, a wiggly line cut in the otherwise flat front of a dress. She uses the GUI to draw the wiggling line informing the software that the flat piece is now cut into two pieces, and from which the software knows (or at least assumes as the default case) should be sewn back together. (i.e. it knows the new construction information). The designer pulls and pushes the wiggly line to draw the cloth into the body with concave curves and rounded with convex curves until she likes the appearance of the result. The construction rule that the two pieces should be sewn back together along the new wiggly lines remains intact and correct.


My assertion here is that given the construction information for garment is in the garment specification (in the `Part`), smart editing software should not have any great difficulty maintaining that the "invariant" that construction information is in the in the `Part`.

So now the edge cases. Starting and Stopping.

Stopping isn't a problem. When the dress looks the way the designed wants it to look, and On Demand Factory will make the dress that looks like that. It has, by assumption, all the information it needs.

The problem is starting. [How do we get the egg into the chicken?](Getting-Started-with-Construction-Information)

















***
[Prev: Construction-Information](Construction-Information) \| How-to-fix-the-Construction-Information-Problem \| [Next: Getting-Started-with-Construction-Information](Getting-Started-with-Construction-Information)  
Referenced by  [_book](_book) | [Construction-Information](Construction-Information) | [Contents](Contents) | [How-to-write-Software-To-Design-Clothes-in-3D](How-to-write-Software-To-Design-Clothes-in-3D) | [index](index) | [The-Role-Of-3D](The-Role-Of-3D)  

