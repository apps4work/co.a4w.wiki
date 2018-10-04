Linix nerds have at their disposal an incredibily power tool: 
[Linux Pipes](https://www.guru99.com/linux-pipe-grep.html)

This enables Linux command line users to compose, in one line,  complex  programs out of existing programs. Those existing program require much time skill and time to create, than composing them into the complex program. the composition happens at key stroking. A simple example
```
find -name '*.txt | wc
```
is a composition of 
* the `find` command which finds the names of files in a folder hierarchy matching a certain pattern, 
* the "word count' command `wc` which counts the number of words. 
The `|` composes the two commands by making the output of the first command be the input into the second. The output of the composed command is a number - the total number of words of all the files with names ending in ".txt" in the current folder.

Writing the commands `find` and `wc` is real programming. Composing them is not. But it does require a writing command lines, knowing what commands exist, their often obscure, short, name and their cryptic options.

But it is easy to envisage a GUI that would have the same functional effect, but providing a more human palatable interface to choose the command, the options and the composition.



















































































***
[Prev: Extending-Parts](Extending-Parts) \| Function-Part-Piping \| [Next: Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work)  
Referenced by  [_book](_book) | [Contents](Contents) | [Extending-Parts](Extending-Parts) | [Function-Parts-and-Apps-For-Work](Function-Parts-and-Apps-For-Work) | [index](index) | [OPM-Ingestion-Process](OPM-Ingestion-Process)  

