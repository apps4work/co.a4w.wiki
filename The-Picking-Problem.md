
What happens to the pieces of cloth on the table once the Cutter has cut up a sheet of cloth? We pick up them and sew them back together again. The "Picking Problem" is the "picking up" part of that answer. Why is it a problem?

> sidebar
If the process of making a garment is to chop up a sheet of cloth and then sew the pieces back together again, why not miss out both steps? See [The Role of 3D](The-Role-Of-3D).

In Long-Run manufacturing, it isn't. The cutter cuts maybe 10, maybe as many as 250 plies (layers) of cloth, using a layout that has been optimized to jam in as many left-leg pieces as can be fitted on the table. The Picker (a person) simply picks up a few of these piles and takes them to the sewers. Nothing complicated. 

If the layout (the Marker, as it is called) contains left legs and right legs, it's not hard for the Picker to distinguish the piles of one from the other, and, having learnt, then be able to cut and pick up 10 or hundreds of copies of the same cut, with the left and right piles in the same place.

In On-Demand manufacturing, we never do the same thing twice. The Marker is made for a single use of one-ply cut. The layout of the left leg and right leg pieces are unique for this one cut, and so is the position of all the rest of the pieces of that garment; and they may be mixed in with pieces from a dozen other garments, including perhaps slight variations in sizes of the same garment. The Picker cannot learn the position of the pieces because it is a one-off marker. What she might learn is the shape of frequent pieces but even then it is dangerous if she actually uses that knowledge because pieces with slight variations may appear the same when they are not.

Therefore, our picking must be done by something that knows which pieces are where - specifically which piece of which garment is where on the table.

This is an obvious task for a robot, but we could not find a suitable robot at the time 
(See [Levels of Automation](Levels-of-Automation) ). Fortunately, we were not unique in having this type of picking requirement. We bought a laser device that would direct a human through the picking process, identifying the pieces to be picked up, in a specified order, in defined groups of pieces. The lady who operates this is named Angel, so we say that picking is done by a "Laser-Controlled Angel".

We bought the laser from the same company as the cutter, so I didn't expect the data to control the laser to be any issue.
 
Surprisingly, the salesman told me that I had to do the work to provide it with the data, because how else would the laser know where the piece of cloth is to pick up?

"Why do I need to tell it?" I asked. "Surely it obeys the dog-with-no-legs rule? (i.e. where do you find a dog with no legs? Where you put it.). Your cutter just cut the piece; it knows exactly where it cut; it has no legs; pick it up from there!"
  
But cardinality got me again. I suppose I should not have been surprised to discover that in order to get the information from the cutter into the laser required a human to load a file, rather than a program to program communication, neither from my manufacturing supervision program nor the vendor's Cutter control software. And I had written the crappiest, most unprofessional piece of software I had ever (yet) produced, to fake the actions of a human, to make their GUI work with a human.

But that wasn't the big problem. The file needed by the laser isn't the same file that is sent to the cutter. It is a completely different file. It is a dxf file. DXF being a Documented Standard File Format. But, happily, the pattern software could export a dxf file; what's more a "Standard dxf file".

I guess I should not have been surprised to discover that it would only export the file if a human told it to. And it was a different GUI. So yes, that was when I got to write the absolutely crappiest piece of software I have ever written, that operates like a blind person feeling around a screen trying to find the button to press.

But that still wasn't the big problem. That was when I learnt that "Documented DXF Standard File Format" and  exported "Standard dxf file" are two completely different things. It wasn't that the file format wasn't a PITA (that's a programming term; it stands for Pain In The Neck); it was, but that's a few days of work to overcome. It was that the exported "standard data file" did not contain the information that was needed to direct the laser. It contained the position and shapes of the pieces, but did not contain, in a program-reliable way, the identity of the pieces. It wasn't that the source program didn't know the data. In fact, it "labelled" the pieces in the sense that if you printed the file, a human could tell you 95% of the time which piece went with which label. So I ended up writing a program equivalent to a blind man reading a print out. The program found the right association easily 90% of the time; with a lot more programming, it got to 95% to match the human; and, like a human, the remaining 5% was a toss up so it got 2 to 3% wrong. That's unprofessional programming, but the best that could be done even with 100 of hours of work.

Why is that a cardinality problem? Why don't other users of cutters with laser pickers have the same problem? Because their markers are used over and over again, thousands of times, manufacturing the same parts (typically not cloth parts) and so they can afford to create -- by hand if necessary -- a unique file to drive the laser.

We use a Marker once. It has to be created automatically; to have the matching laser-control file created automatically; and to furnish the cutter and laser files correctly and in sync to the devices. We do this over and over again, every few minutes. Long-Run manufacturers that use the laser picker do it very rarely - typically when they reconfigure their manufacturing production line.










































***
[Prev: Our-Small-Problem](Our-Small-Problem) \| The-Picking-Problem \| [Next: The-Big-Problem](The-Big-Problem)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [Levels-of-Automation](Levels-of-Automation) | [Our-Small-Problem](Our-Small-Problem) | [The-Role-Of-3D](The-Role-Of-3D)  

