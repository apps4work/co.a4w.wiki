

The state of the art for designing in 3D is
1. Design it in 2D
2. Add the [Construction Information](Construction-Information) - that some one "just knows", because the 3D software doesn't "just know". It has to be added by humans.
3. Draw it in 3D
4. Throw the construction information away and have someone in manufacturing who "just knows" recreate it.

If you dont like the result, go back to #1, rinse and repeat.

Show a millenial a 3D picture of a dress, that she's wants to be a bit shorter, and she will stick her finger on the screen at hem, swipe her finger up and wonder why the hem doesn't move with her finger.

It should. Obviously.

* Poke the side and make it tighter.
* Pull the side and make it looser.
* Pull the neck line and make it sluttier.

Why is this impossible?
It isn't!

The reasons given for why it is not done are:
1. It is impossibly complicated to deduce the altered 2D patterns from the altered 3D shape.
2. It takes too much computer power to rerender the 3D shape.

That's not how computers work. 
It is analogous to saying that we can't do WYSIWYG editing of documents (making change directly to the image of a document with all it's fancy fonts, kerning, and other visual effects), because we cant figure out how to turn the user's movement of some pixels into the changes in the source document.
And that we can't rerender the document with all it's fancy fonts, kerning, and visual effects at the speed that the user moves those pixels.

Those facts are true, but we can do WYSIWYG editing of documents.

The reason we can do it is that actions of the user do not move pixels. Actually they do not anything at all except send signals to software conveying the fact that user swiped her finger or moved the mouse (not thing on the screen, the thing in her hand). After that it is up to the software decide what that means.

The software does not change the pixels and try to figure what that move implies to the document. It changes the document and then rerenders it to find how the change to the document changes the pixels.

And it cheats. 
It only rerenders the pixels you can see, or even just the pixels you are focused on. 
And if all else fails, it changes what it renders to be something that it can render fast enough. 
Humans are easily fooled. 
The software can catch up on the rest of the rendering while the human is looking at something else.

You might ask "how does the programming know that the changes made to the 2D version of the dress are the changes that the user intended?"
The answer is: it doesn't.

The analogous question is how does the programming know that the users movement of the mouse (the thing in her hand) moves (with great precision) the thing on the screen the amount she intended. It doesn't. It just moves it a bit. If is not the amount she intended then she move it again,slower or faster, or in a difference direction. All of the precision is in the hand-eye coordination. The mouse hardware isn't very precise at all. 


The computer will train the human to feed it what it wants, and long as it doesn't make the relationship between what the human does and what effect is too complicated for humans.
What really helps though is predictability, which comes down repeatability. The same action gets the same result. Similar actions get similar results. 

So, dear Programmer Reader, go do that for a dress, or rather a garment, or rather any `Part` that has 2D  pieces and Construction Information. Make your Billion dollars.

Which get us to [How to fix the Construction Information Problem](How-to-fix-the-Construction-Information-Problem).





















***
[Prev: Open-Product-Licence](Open-Product-Licence) \| How-to-write-Software-To-Design-Clothes-in-3D \| [Next: Construction-Information](Construction-Information)  
Referenced by  [_book](_book) | [Chapter-2-The-Solution](Chapter-2-The-Solution) | [Contents](Contents) | [IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way](IMHO-The-Industry-Garment-designs-clothes-the-Wrong-Way) | [index](index) | [Open-Product-Licence](Open-Product-Licence) | [The-Role-Of-3D](The-Role-Of-3D) | [The-Story-in-One-Page](The-Story-in-One-Page)  

