>comment
This is a possible introduction for the 'why' programmers should adopt the A4W/Part Interface, independent of the garment industry or making money with algorithms. It is a purely technical justification.


The Original Sin of Programmers

## Syntax Error!
Every programmer has encountered the error message "Syntax Error".
It is frustrating. There's a strong temptation to swear at the source of the error message; at the compiler, interpreter or other program that issues the message, or the programmer of that interpreter who couldn't be bothered to generate a more useful message.

But if he did, it is likely to be along the lines of "syntax error: missing semicolon near [code fragment]", (which generates the thought that if the interpreter knows there is a missing semi-colon, why does it need the semi-colon?
The programmers that try really hard can end up issuing a series of syntax error messages: 
1. missing semi-colon. Semi-colon added
2. unexpected semi-colon. Semi-colon ignored.

where the second semi-colon was the one that was added.

Or perhaps it was worse than that. You wrote something that includes a syntax error but it was not diagnosed. Instead the interpreter happily interpreted it as something else, and merrily did what you didn't want. 
The meaning of the program was changed because you left out a semi-colon, or added an extra quote, or a period, or a backslash, and so on.

This is also known as "a bug".

We programmers have to deal with complex relationship among data and methods and so on, that is hard to keep straight and often causes weird and complex bugs. If you find - eventually - that your program is failing because you left out a comma, it is a really annoying waste of time.

Language developers try to make it easier for us by defining more restrictive syntaxes - making it harder to make a mistake that goes undiagnosed. i.e. making it easier to get the dreaded "syntax error".

Or by defining less restrictive syntaxes - no matter what you type it has meaning. i.e. making it more likely to do what you didn't mean (but what you said).

Or by defining syntaxes with more "special" characters; Characters with special unique meaning that can't be confused with other meanings - until they are. Use "}" instead of "fi" for the end of an "if" statement.

>sidebar 
The king of special characters is a language called APL which has so many special characters, including all the greek alphabet and so many made up symbols that it could only be programmed using a special keyboard and a special monitor capable of inputting and displaying those characters. Not a problem if you are IBM and you make your own keyboards and displays. The modern equivalent is linux shells like bash, and the epitome out of that stable RegEx. Not having a special keyboard they make a long list of "normal" characters into special characters, giving endless 'fun' debugging weird behavior when a character turns out to have a special meaning you didn't know about.

Or by defining systaxes with less "special" characters. Heh, Let's use indentation to show the end of an "if" statement.

Or by defining syntaxes that are more intuitive - perhaps "english language" like syntaxes, thereby introducing the arbitrary and capricious weirdness of a language that has evolved, unguided, over thousands of years, into a language that needs to be precise and convenient for an entirely different purpose.

>sidebar
I happened to work with IBMers that had recently been involved in the development of the COBOL language, that split into groups that went on to develop SQL and PL/1, respectively. 
The SQL group carried forward COBOL's english-like verbosity, restrictive syntax and less special characters, while the PL/1 group rejected english-like verbosity (apart from the guy that insisted that `CASE` is not a verb, and that the verb should be `SWITCH`). PL/1 also adopted that principle that 'anything you say will be taken as what you', and while adopting some special characters (like `}` instead of COBOL's `END PARAGRAPH`, they generally reserved words.
So, example, this is valid PL/1 `if (if=then) { then=else;}  else {else=if;}`  (except for the odd syntax error - it as been awhile since I wrote in PL/1).

The conclusion that you should reach when you see "fixing problems" by going in diametrically opposite directions, is that there is something wrong with the solution that you can't fix.

## Syntax Directed Editors
This is where we really went wrong.


We solved that problem with 'Syntax Error' by using a editor that (sort of) understands the syntax.

fixme - pictures


>if color is the right way to represent structure, why do we need syntax?

>why do we need syntax at all?

The Syntax Directed Editor is a better way to do what we were doing before, but what we need is to step back and ask what we are trying to do.

What we are trying to do _with an editor_ is to construct a string of characters to pass to a compiler or interpreter or some other program that consumes a string of characters.

But what we are _trying to do_ is construct a program; a program is a complex, structured, object.
It is a complex, structured, object that can be represented as a string of characters as long as there are some rules that use some characters or combinations of characters to convey the structure. Those rules make up the syntax.

We have syntax because programs that consume the complex, structured, object that is a program requires that that object be serialized as a string.

That's OK. That's a fact of life. But why is it my job, as a programmer, to do the serialization?

Why do I have a program - Syntax Directed Editor - that _sometimes helps and sometimes gets in the way_ of the job of constructing the serialized object? Why is it my job at all? Why don't I have a program that just **does it**, completely and accurately every time?

## The Evolutionary Dead End
I once wrote a program in Octal. That's Hex, back in the days when we couldn't afford whole bytes. That's basically writing the one's and zero's that operates computer hardware. 
I am not quite old enough to remember setting one's and zero's with physical switches on the front of the computer, but that's where 'programming' started.

But we stopped doing that. We invented Symbolic Assemblers. That mean we could type (actually a punch card machine) the letters "AR TOTAL,NEXT" and that Assembler would replace the AR with the machine code (say '7F', now that we can afford whole bytes) for the instruction that added two registers and replace the symbols TOTAL and NEXT with the register numbers we had assigned to those symbols (say E and 5 ), to generate the machine instruction 7FE5.

We did not type '7FE5' and have the Syntax Directed Editor **guess** that we mean 'Add Register' and then **guess** that we would use registers TOTAL and NEXT.

But that's what we do with Syntax Directed Editors. We type that which the consuming programming requires and the Editor guesses the structure that we intend.

Note that structure comes first. No programmer types an "i" and then wonders (perhaps prompted by the Editor) whether he should use the "i" as the first letter of "if" or "import" or "int". 
He decided he needed an "if statement" and then typed the "i", and then the editor tried to guess the structure that the programmer intended.

Why does the programmer not just 'say' that he wants an 'if' statement (not the string, but the logical construct that is an if statement).

### Not just programs and programmers
We don't expect normal people to construct a complex structured object by editing its serialized string form.

If someone is designing an airplane, do they use Notepad to edit the SVG file?
If someone is constructing a drawing, do they use Notepad to edit a DXF file?

Do we give them a Syntax Directed Editor that understands the syntaxes, and will help a dress pattern designer know that an X coordinate should be preceded by the numeric code '70' and followed by a '80' and then the Y coordinate?

No, we provide them a Graphic User Interface that represents the semantic constructs that the normal person deals with, and the program is responsible for serialization in a string format complying with the rules of its syntax.

## Graphic User Interface Slaves
In constructing this book, my editor, Ashley, complained that I had not used the right kind of quotes. 
Her solution - her job, as she saw it, - was to use MS Word to go through the entire manuscript, laboriously correcting each erroneous quote.

My solution, because I am a programmer, was to modify the program that constructed the book to apply a new rule that produced the correct kind of quote. 

Ashley is a slave to a GUI. Her GUI is MS Word. She is a master user of MS Word. If something needs to done to a document, she knows how to make MS Word do it. 

If MS Word has a great way to do, then she has a great way to do it. Using MS Word's global replacement function, Ashley can change every occurrence, in the entire document, in the blink of an eye, of the word "he" into "she" (thus curing my sexism). MS Word is very clever; it does not change "the" into "tshe" because it has a `whole words only` option.

However MS Word does not have function to globally change the kind of quote I used into the kind of quote that it should be, because the correct quote depends on context that MS Word does not understand. MS Word no option that conveys that specific context.

But that does not defeat Ashley. She can change every quote in the entire document, _one at a time_.

This is not confined to GUIs for normal people. For example, the GitHub GUI.
I needed to move fractionally away from a policy of allowing every programmer in my company to have unlimited rights to every repo. I needed to restrict access to one repo. I do this, using the GitHub GUI, all I had to do was to explicitly give every programmer unlimited access rights to every repo, except for the special one. With 50 programmers and 50 repos "all I needed to do" was 2500 GUI operations each requiring just 3 interactions. 7500 interactions that might have taken 1 second each. So I get to spend 2 hours being a keyboard monkey; without making a mistake. A slave to a GUI.

I prefer to write a program to do it, because programs can be made to get it right. And if it doesn't get it right the first time, it can be fixed and run again, until it gets it right. 
And having got it, it will continue to get it right thereafter forever.

Ashley's solution did not fix all the quotes. It did not fix the erroneous quotes in chapters I hadn't written at the time (such as this one). It did not fix the quotes in the web version of the book, because it does not use MS Word format.
The GitHub solution did not fix the problem for programmers who hadn't joined or repos that had not been created. 

We'd both have to go back and do it again, continuing our GUI slavery.

## Nerds and GUI
We nerds depise GUIs. We like command line interfaces.
We like keyboard shortcuts and clever automatic expansions that bash gives us.

A CLI for github might have said
`github-grant user * rights * repo *`
and the job would be don by that one command.

And I might have put that command in my login profile or a crontab, so that it dealt with new users and repos.

Or I might have had to compose a script file to deal with the exception
```
for user in users 
   for right in rights
      for repo in repos
          if repo!='special' then
             github-grant user $user rights $right repo $repo
```
and put that in a crontab.

This is the power of command lines and why nerds despise GUIs.
A power command line user can do in seconds what a GUI user takes hours to do.

It also shows the weakness. `github-grant user * rights * repo *` as a bash command would not actual do what it appears to do. The `*` would be replaced by the names of files in my current directory, not users or rights or repo names, and the command would likely need more syntax to differentiate keywords from data words. It would likely have to be `github-grant --user '*' --rights '*' --repo '*'`

And the script, above, is not valid bash. It requires that addition of a whole bunch of baroque syntax to make it work.

## Everyone uses a GUI
Sorry, Nerds, but you use a GUI just like everyone else.

Unless you keep your One's and Zero's on paper tape or punched cards it is not possible to directly observe data in a computer. The closest you can get would be using a Oscilloscope or a Scanning Electron Microscope. The one's and zeros in a computer are accessible only to programs. 

Whatever program you use - whether it is `cat`,`notepad`, `vi`, or a fancy GUI - the program is translating the ones and zeros into a graphical form (even if it's only the glyphs of a font), based on convention or the assumption of a convention about how the data is structured (even if it only that the bits are grouped into eights or the groups of eight represent a certain glyph, or a special meaning such as 'end of line').

We have convinced ourselves that there is such a thing as 'human readable data'. There is not. There is only program readable data. This so-called "human readable format" is "text" - which is just a convention for a rather simple data structure.
We have lots of programs that can accept data that is this "text" format, which makes us think that itis a special format.

But then we need carry more structural information, so we invent "syntax": those special characters that encode the structure, and, of course, escapes characters to show when the special characters don't have their special meaning, and an escape for the escape to show that it isn't an escape.

But once we have done all that the text is no longer "human readable" or we define baroque syntax that purports to be human readable will creating different problems.

The source of this document - the one you are reading - is written in "markdown": A syntax that is designed to be human readable while being translatable into HTML (which is deemed not to be human readable). For example,instead of typing HTML with angle brackets and slashes, in order to get a heading, I can type the words of the heading and then type a line of equals signs (so that it looks like a heading) and the MarkDown interpreter will spot that and change it into an HTML heading.

I'd like to show you some of the human readable Markdown source, and compare it to the HTML that I'd have to type if I didn't use, but I have a problem:
* if I type some "markdown" syntax the interpreter that translates into the form you are reading is going to translate it into the presentation form that markdown defines, not the syntax that I write. So I have to figure out how to confuse the markdown interpreter so that it wont spot what looks like markdown syntax as being markdown syntax.
* because what humans do is kind of loosey-goosey the MarkDown syntax is kind of loosey-goosey, and different markdown interpreters recognize slight different "human readable" forms as Markdown, so that trivial differences can change the result significantly. i.e. undiagnosed 'syntax errors'. I can use this 'feature' to trick one Markdown editor in to ingorig something that looks like Markdown, but that wont work for another interpreter. I have Markdown interpreters that create HTML, MS Word (docx), and PDF output. Not only do they output the text with different appearances, they also interpret (or ignore) slightly different things as MarkDown syntax.

This false idea of 'human readable' is getting in the way of doing things efficiently and accurately.


## Model view controller (MVC)

MVC is a design pattern that programmers use all the time. 
In fact it is used so much that it will be better considered to be software engineering dogma and rather than a design pattern. 
It requires that the model - the digital representation of the real thing - be separated from the view - a particular way of looking at the real thing. The Controller is a part of the software that intermediates between the model and The view.

Mixing the model and the view is considered a software engineering no no.

Yet for our most precious piece of data - the program - we do it all the time.

There is an abstract construct known as `if` that contains three parts: a conditional expression and two other parts.
The semantics of the `if` construct is if they conditional expression evaluates to `true` then the `if` construct is logically replaced by the second part and if `false` it is logically replaced by the third part.

Any programming system for which the `if` construct has different meaning than that needs to be euthanized.

The view of the `if` construct as a literal string with particular special characters (syntax) delineating the semantic parts.  It is just one view of it. It is as arbitrary as the CEO's whim for changing the manifestation of The view in a GUI program.

In a sense, a syntax directed editor does distinguish between the model and The view in that it decorates the model with extra view information such as displaying a literal string as green characters. But it also displays the syntax required by an other view (the consuming interpreter's view) such as the quotes and it requires that the user types of syntax and it deduces the view.

I assert that it would be more useful two separate the view  from the model the  constructs of programming.


## Standard Data File Format Prison
In a DXF file, you can describe a polygon, but you can't say that it is a sleeve.
In a JSON file, you can say the value of 'x' is a number and that the value of 'Y' is a number, but you can't say that the number is coordinate, or that many of them make up a line, or that many of those make up a polygon, or that that represents a sleeve.

Standard Data File formats are intended to facilitate the communication of complex structured objects between two programs.
In practise they are prison cells which strictly limit the semantic information that can be communicated between the programs.
Their success at doing what they do, is done at the expense of not doing what they are needed to do.

And they are serialized string forms of the complex structured object and therefore requiring a syntax.

Standard Data File Formats are the wrong solution. And they are the wrong solution to the wrong problem.

The problem is transferring complex structured objects between programs.

## Pipes

## macro processing - Quote Hell

## macro processing - Quote Hell
