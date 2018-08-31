

The state of the art for designing in 3D is
1. Design in 2D
2. Add the [Construction Information](Construction-Information) - that some one "just knows", because the 3D software doesn't "just know"
3. Draw it in 3D

If you dont like the result, go back to #1, repeat and rinse.

Show a millenial a 3D picture of a dress, that she's should be a bit shorter, and she will stict her finger on the screen at hem, swipe her finger up and winder why the hem doesn't move with her finger.

It should. Obviously.

* Poke the side and make it tighter.
* Pull the side and make it looser.
* Pull the neck line and make it sluttier.

Why is this impossible?
It isn't?

The reasons given for why it is not done are:
1. It is impossible complicated to deduce the altered 2D patterns from the altered 3D shape.
2. It takes too much computer power to rerender the 3D shape.

That's not how computers work. It is analogous to say that we can't do WYSIWYG editing of documents (making change directly to the image of a document with all it's fancy fonts, kerning, and other visual effects), because we cant figure out how to turn the user's movement of some pixels into the changes in the source document And that we can't rerender the document with all it's fancy fonts, kerning, and visual effects at the speed that the user moves those pixels.

Those facts are true, but we can do WYSIWYG editing of documents.

The reason we can do it is that actions of the user do not move pixels. Actually they do not anything at all except send signals to software encoding the fact that user swiped her finger or moved the mouse (not thing on the screen, the thing in her hand). After that it is up to the software decide what that means.

It does not change the pixels and try to figure what that move implies to the document. It changes the document and then rerenders it to find how the change to the document changes the pixels.

And it cheats. It only rerenders the pixels you can see, or may just the pixels you are focused on. And if all else fails, it changes what it renders to be something that it can render fast enough. People are easily fooled. 

So, dear Programmer Reader, go do that for a dress, or rather a garment, or rather any `Part` that has 2D  pieces and Construction Information.

Which get us to [How to fix the Construction Information Problem](How-to-fix-the-Construction-Information-Problem).



