# 1. Components of the language 

Components of the language are :

* Literals
* Values
* Atomics
* Instructions
* Command symbols
* Operators 
* Enclosers


## Literals 

Everything that can be referred to by a name, may be somehow connected to a name. This name is a literal. Examples are: 

*        var1
*        some_name

## Values

Literals can be explicitly assigned to with a value. This are values. We will discuss about it later.

## Atomics

Everything that can be evaluated as some sort of a value is an atomic. For example: 

*        1 = 2

This will evaluate to FALSE. 

## Instruction 

Everything that explicitly either

* Calls a function
* Invokes a command
* Makes a change to a literal

Is an instruction.

## Command symbols 

Symbols exist for:

1. Commenting
2. Calling a command or a function
3. Calling a Hardware incl. Memory
4. Conditional expressions
5. Loops

## Operators

Operators are symbols used for certain functions.

## Enclosers

Certain blocks need to be enclosed. They have associated symbols.

1. `{}` for blocks and atomics and complex variables
2. `()` for arithmetic / mathematical 
 atomics
3. `""` for strings
4. `[]` for tensors
5. `$$` for minimal representables (see variable types and bootstrapping)
6. `~~` for comments 


# 2. Compiling / Interpreting 

Both can be implemented. We assume a JIT compiler (JITC) for this purpose. 

# 3. Basic actions

## 3.1 Writing an atomic

An Atomic can be evaluated to something, but unless it is necessary, the JITC will not take any action.

An atomic can be written as either

*        { atomic }

Or 

*        ( atomic) 

The first syntax is general, the second one  is for mathematical Atomics, establishing precedence or avoiding ambiguity. 

## 3.2 Writing an instruction 

An instruction can be written as 

*        instruction ;

Instructions must be terminated with a `;`.  All atomics must be embedded in an instruction. 

## Variables 

A variable is created when a literal is created. 

*         somevar;

This is an instruction that will always be evaluated. This does a few things.

1. Creates a pointer of undefined type in the memory (stack or heap can be defined, and we will discuss them later)
2. Creates a literal with the name `somevar`, and inserts it to the stack. Scope will be discussed later.
3. Assigns the undefined pointer to the variable. 

A variable can be given a value when the assignment syntax is used:

*         variable: value;

This is also an instruction. Depending on value, a proper pointer will be created, the literal `variable` will be inserted to stack, and the pointer will be assigned to it.

If the literal `variable` already existed with a pointer, undefined or otherwise, then the new pointer will replace the old one. 

*          variable ;
           variable : 1;

The first line creates an undefined pointer, inserts it into the proper memory location (details left to JITC). Then, a literal `variable` is created in the stack, and the undefined pointer is associated to it.

The second line then creates a pointer to a suitable memory space for the numerical value `1`. Then the pointer is associated with the already existing literal `variable`, overwriting the already existing undefined pointer. 

Now, if we do 

*         variable : "a string" ;

Then again, a pointer to a suitable memory space to hold `a string` will be created (note, double quotes are not saved). Then the original pointer to `1` associated with the literal `variable` will be overwritten. 

## 3.3 Writing a comment 

A comment is written as 

*        ~ here goes comment 2368+×{{$`"""~

Depending on the situation either of these can happen: 
1. If the comment is between instruction, then the comment may be terminated with a `;`. Example:

*        v:1;
         ~ comment is here ~;
         u:2;

2. If the comment is embedded in an instruction, it is not terminated with a `;`. Example:

*        v: ~comment goes here ~ 1;

## Whitespace 

Whitespace sometimes is meaningful. Details will be discussed in the next chapters. But consecutive Whitespace will be compressed to a single blank space. Tab, beeline,carriage return and other non-blankspace whitespaves will be converted to a single blankspace.
