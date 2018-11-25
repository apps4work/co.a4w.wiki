The Original Sin of Programmers

## Syntax Error!
Every programmer has encountered the error message "Syntax Error".
It is frustrating. There's a strong temptation to swear at the source of the error message; at the compiler, interpreter or other program that issues the message, or the programmer of that interpreter who couldn't be bothered to generate a more useful message.

But if he did, it is likely to be along the lines of "syntax error: missing semicolon near [code fragment]", (which generates the thought that if the interpreter knows there is a missing semi-colon, why does it need the semi-colon?
The programmers that try really hard can end up issuing a series of syntax error messages: 
1. missing semi-colon. Semi-colon added
2. unexpected semi-colon. Semi-colon ignored.

where the second semi-colon was the one that was added.

Or perhaps it was worse than that. You wrote something that includes a syntax error but it was not diagnosed. Instead the interpreter happily interpreted it as something else, and merrily did want you didn't want. 
The meaning of the program was changed because you left out a semi-colon, or added an extra quote, or a period, or a backslash, and so on.

This is also known as "a bug".

Since we programmers have to deal with complex relationship among data and methods and so on, that is hard to keep straight and often becauses weird and complex bugs, finding - eventually - that program is failing because you left out a comma is a really annoying waste of time.

Language developers try to make it easier for us by defining more restrictive syntaxes - making it harder to make a mistake that goes undiagnosed. i.e. making it easier to get the dreaded "syntax error".

Or by defining less restrictive syntaxes - no matter what you type it has meaning. i.e. making it more likely to do what you didn't mean (but what you said).

Or by defining syntaxes with more "special" characters; Characters with special unique meaning that can't be confused with other meanings - until they are. Use "}" instead of "fi" for the end of an "if" statement.

Or by defining systaxes with less "special" characters; less use indentation to show the end of an "if" statement.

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


## gui slaves

## std data fmt prison

## Pipes
