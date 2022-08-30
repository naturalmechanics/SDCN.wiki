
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
* Symbols used for additional definitions

Certain combination for such variable names may create conflict. Such as, the combination (the "word") `TYPE` is reserved to access a variable type. Defining something as : 


* `TYPE : "monkey" ; `

will cause the entire definition of TYPE to be re-written during the programs lifetime. Now, if we later define a variable like : 

*       r : 1;

and then try to find out the `TYPE` of `r`, expecting to receive `NUMERICAL`, we might find an error, as `TYPE` has been redefined.  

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

For inline comments, everything between a `~` and the next valid instruction termination is considered a comment. That is to say : 

*        A : value ~ description of A and value ;

If the comment was not there, then the semicolon would have been a valid termination of the instruction. Thus, the comment is assumed to begin at the `~`, continuing till the `;`. In this case, the `;` is added to the previous instruction , making it `A : value; ` . This is an example of an inline comment.

# Blocks 

A block is delimited by `{}` -s. Everything that is inside a pair of `{}`-s, is conceptually considered a single thing. 

Thus, if we have a variable with white space in name, we can later access it as follows : 

*        Var Name : value ;
*        Other var : {Var name} ; 

In the LHS `Var name` can be considered a single thing, as everything left of a `:` can be easily identified as a single object. However, in the next line, in the RHS of `:`, it may not be unambiguous. For this reason, we can encompass the entire variable name inside `{}` s. We can go further and do : 

*        Third Var : { multiline commands and instructions go here.... };

Everything that is between the `{}` will be evaluated to a single object, and assigned to the `Third Var`.

Nameless blocks are possible : 

*         { 
                ....
          } ;

This is a blind block. That is, the variables inside this block are actually sub-variables of an unnamed variable. However, because the unnamed variable does not expose a known reference (i.e. we dont the name/address to refer to) - we will never be able to access the sub-variables. 

In the reverse side, if we did have a named block : 

*         blockname : { 
                ....
          } ;

Then all variable inside the block is sub-variable of `blockname` . That way every sub-variable, even dummy ones inside the block can be accessed using the `blockname'{sub-variable name}` syntax. So if a nameless function has ran in order to find the value of `blockname`, then the final state of every variable used by the function can be accessed by this syntax. Example : 


*        blockname : { 
             ...
             a : 1;
             b : 2 ;
             c : a+b;
         }


Here, we can access `blockname'a`, `blockname'b`, and `blockname'c`. 

A block in itself is considered either a single instruction, or part of a single instruction, regardless of the number of instructions inside the block.

So : 

*         VAR : { 
                   instruction #1;
                   instruction #2;
                   instruction #3;
                   instruction #4;
                   instruction #5;
                   instruction #6;
                   instruction #7;
                   instruction #8;
          } ;

is a single instruction. Adding, for example, an inline comment to this may look like this : 

*         VAR : { 
                   instruction #1;
                   instruction #2;
                   instruction #3;
                   instruction #4;
                   instruction #5;
                   instruction #6;
                   instruction #7;
                   instruction #8;
          } ~ HERE IS INLINE COMMENT ;
