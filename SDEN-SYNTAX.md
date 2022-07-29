
# Instructions

The basic syntax is of form : 

`Instruction ;`

Any white space around the semicolon is ignored. So these are equivalent: 

*  `INSTRUCTION ;`
*  `INSTRUCTION    &nbsp; &nbsp; &nbsp;  ;   `
*  `INSTRUCTION 
         ;`

An instruction may consist of multiple words, separated by a space. Multiple spaces and other whitespaces are compressed to a single space.

# Variables

Variables are declared as 

`VARIABLE NAME ;` 

Variables are initialized with their default value, as described in type system.

Any valid utf-16 character can be used in variable name, including white space. 

To initialize with a value, the following is used : 

`VARIABLE NAME : VALUE ;`

Complex variables such as mathematical objects, and objects will be described later. 

