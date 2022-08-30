
# Instructions

The basic syntax is of form : 

`Instruction ;`

Any white space around the semicolon is ignored. So these are equivalent: 

*          INSTRUCTION ;
*          INSTRUCTION            ;   
*          INSTRUCTION 
               ;

An instruction may consist of multiple words, separated by a space. Multiple spaces and other whitespaces are compressed to a single space. 

# Variables

Variables are declared as 

`VARIABLE NAME ;` 

Variables are initialized with their default value, as described in type system.

Any valid utf-16 character can be used in variable name, including white space - besides for two exceptions.

* Symbols used for operators 
* Symbols reserved for SDCN program control

Certain combination for such variable names may create conflict. Such as, the combination (the "word") `TYPE` is reserved to access a variable type. Defining something as : 


* `TYPE : "monkey" ; `

will cause the entire definition of TYPE to be re-written during the programs lifetime, and things like : 

*       r : 1;

will cause error, if one wanted to find out the `TYPE` of `r` and expected to receive `NUMERICAL`.  

To initialize with a value, the following is used : 

`VARIABLE NAME : VALUE ;`

All whitespace around the colon (`:`) is ignored.

Complex variables such as mathematical objects, and objects will be described later. 

Variable names are case sensitive. We have used variable names as upper case, but they don't have to be. 

# Comments
Comments are given by `~ COMMENT  {;};`. Anything between a `~` sign, and a `;` that is not between balanced number of `{}`, is a comment. 

Hence : 

*        ~ comment comment {comment does not stop here ; {{ nor "{" here; }} } but at the net semicolon ; ` 

is a comment. The first semicolon occurs after a open `{`, so it is not the end of the comment. The second semicolon occurs after two more (so 3 in total) open `{` -s . A further open `{` is enclosed in `""` -s. So It is not considered a open `{`. The third semicolon is preceded by three close `}`-s. So this semicolon will designate the end of a comment. 

Also : 

*        ~ { EVERYTHING GOES HERE " {{{{" MORE STUFF } ;

is a comment.