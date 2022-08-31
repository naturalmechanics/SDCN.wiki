# 1. Variable names

Any valid utf-16 character can be used in variable name, including white space - besides for these exceptions.

1. Reserved symbols can't appear anywhere in variable name, unless used to create the name itself
2. Reserved keywords can't be reused as variable names, but can be used inside it, unless preceded or succeeded with a Whitespace.

A consequence is that `_` are not allowed inside variable names.

Whitespace may be used in variable names. The only place where it is unambiguous is in the left hand side of the `:` . Everywhere else, variable names with whitespace should be enclosed within `{}`-s .

Variable names are case sensitive. We have used variable names as upper case, but they don't have to be.

# 2. Variable types

It is not necessary to define a variable with its type. However a few basic primitive types exist. 

1. Label Type
2. Numeric Type
3. Verbatim Type
4. Boolean Type
5. Native Type
6. Tensor Type
7. Undef Type
8. Composite Type

## Label Type

Every literal, boolean constant, operator,  reserved symbol, etc is represented internally by the JITC in a suitable manner. Asking the names or expressions of these might cause the JITC to print a string. But internally these are not strings, these are LABEL types.

The default value of Label Type is an `UNDEF`. 

## Numeric Type

Any character string made of only decimal point (.), the negation operator, the plus sign and numbers is a numerical.

Currently computers do not support complex numbers in the CPU machine code level.

However, should a CPU exist that can support other numbers, such as complex numbers, quaternions, etc, then all symbols usable to represent such a system, not listed here, will count as numerical.

This potentially breaks platform portability. The programmer is supposed to work with this consideration in mind.

Examples :

*             2.4663
*        - 4673.668


Currently, engineering notation, such as `24.642e5 = 24.642 × 10^5`, is not supported.

Efficient storage (such as single precision or double precision) is done automatically by the JITC.

To declare and initialize a variable, do :

*        VARNAME : 235.79;

or

*        varname : - 3453;

The white space around the `-` sign is ignored.

The initial value (default value) is `0.0`.

## Verbatim Type

Any valid chain of UTF16 characters, including numerical, is a verbatim. Verbatims are enclosed by "".

Example :

*        "My stuff.. äöñüfřßçńłæ 34643 +-÷^"


Inside a verbatim, `|` acts as an escape.

`|"` is an escaped double quote.
`||` is an escaped escape character.

A single `|` character inside a verbatim will cause failure. Any number of whitespace after the first `|` will cause an error. Inside a Verbatim, all other reserved words and symbols can appear freely and does not need escaping. Verbatims can contain line breaks at will unless conflicting with anything above.

Verbatims can contain new lines and other white spaces.

So this is a valid verbatim :

*          " first line 
               Ğřeþñģsqýńķď§ 
                        
                       Last line"

The white spaces are treated verbatim, and will not be compressed.

A single character is also a verbatim. Example :

*          var : "g";

The best way of storing verbatims are left to the JITC.

The default value is `""`, the empty string.

## Boolean Type

Boolean values are written in all caps.

*          TRUE
*          FALSE

To declare and initialize a boolean, the following is used:

*          VARNAME : TRUE;

or

*          VARNAME : FALSE;

The words `TRUE` and `FALSE` are internally defined constant of Label Type. The default is `FALSE`. 

## Native Type

A Native Type is a collection of natively supported symbols. In a binary digital computer this will be bits.

Native Types are delimited by `| |`.

Example :

*        |00100111|

In a ternary computer, it will be able to accept symbols responsible for the three ternary digits.

However writing `|00112200|` in a binary computer would fail.

The proper storage of such types is left to the compiler. If, for example, there are 9 bits, then properly distributing them to two bytes is the compiler's job.

## Tensor Types

Every other type can be placed inside a tensor.

A tensor is thus a collection of singleton values of other types, or other tensors.

All elements in a tensor needs to be of the same type.

Tensors are enclosed by `[]` and each singleton element is separated by a blank space. Additional whitespaces can be used, but will be compressed to single space.

Example :

*          booltensor : [TRUE 
                 FALSE FALSE tab TRUE]; 

Here, newline and tab and neighboring blank space will be compressed to a single blank space. So it is equivalent to :

*          booltensor : [TRUE FALSE FALSE TRUE];


A tensor can have multiple tensors as its singleton elements. Example :

*          booltensor : [ 
              [   
                 [TRUE TRUE ] 
                 [TRUE TRUE FALSE ]
              ] 
              [    
                 [TRUE] 
                 [TRUE TRUE FALSE FALSE]
                 [FALSE TRUE]
              ]
          ] ;

The tensors inside the parent tensor does not have to be of the same size.

The default value is `[]` , the empty tensor.

## Undef Type

The `UNDEF` value, standing in for something undefined, is it's own type. Its default value is `UNDEF`.

## Composite Type

Variable can be used to express a collection of related values. That is expressed best with composition types.

A composite Type assigns a block containing definitions of related values to a variable. 

Example : 

*          a : { 
                 B : 1;
                 C : { 
                     X : 10;
                     Y : 40;
                     }; 
             };


The entire thing is conceptually the same as `a:some value; `. The part expressed by `some value` is a block containing further definitions. But all together, it is an instruction. Therefore, the syntax is `a: {};`

Inside the first `{}`, further composite variables can exist. An example is `C`. There is no limit of nesting levels. Every definition inside the block (such as `B:1`) is in itself another instruction, and therefore need to be terminated by a `;`.

### Accessing something inside a Composite Type

Consider: 

*         Person : { 
              Name : "John Doe";
          };

If we want to know the Person's name, then we use the `'` (apostrophe) operator. 

*         n : Person'Name ;

will set `n` to `"John Doe"`, the double quotes standing for Verbatim. 

### Accessing something inside a Composite Type

To set a value inside a composite type, we use a similar syntax.

*         Person'Name : "Max MustermannÄÖÜ;

This is equivalent to setting the variable as : 


*         Person : { 
              Name : "Max MustermannÄÖÜ";
          };

# 3. Variable scope and Garbage Collection 

A variable is only directly accessible outside a block, if the block is assigned to a label type. That is, if we had : 

*         { 
              Name : "John Doe";
          };

Notice, the block is an instruction, and thus needs to be delimited by a `;`. Then there is no way to access `Name` outside the parentheses. Everything inside the parentheses is destroyed once the program has moved past the closing parenthesis. 

However, the reverse is not true. If we had defined: 

*         a : 20;
          { 
              Name : "John Doe";
          };

Then, we can access `a` within the block delimited by `{}`. So, we could do: 

*         a : 20;
          { 
              Name : "John Doe";
              Age  : a;
          };

This would be valid. If the block was assigned to a name, that would work too. So,

*         a : 20;
          Person : { 
              Name : "John Doe";
              Age  : a;
          };

is also valid.


Going back to the discussion of scope, only by assigning the block to a literal can we access what is inside, and keep them alive. But sometimes we may not want to keep everything alive.

Consider : 


*         a : 20;
          Person : { 
              a : 10;
              b : 20;
              Name : "John Doe";
              AGE : (a+b);
          };

In this case, `a` and `b` inside `Person` take some memory. However after the control has gone past the closing parenthesis, we will probably not need `a` and `b`. So we need something to destroy `a` and `b`. 

So we do: 

*         a : 20;
          Person : { 
                TEMPSCOPE: {
                   a : 10;
                   b : 20;
                };
              Name : "John Doe";
              AGE : (a+b);
          };

`TELESCOPE` is an internally defined dummy variable and a reserved keyword. Everything that is defined inside `TEMPSCOPE` is, as an exception, available immediately outside the block of `TEMPSCOPE`. However, if the parent scope of `TEMPSCOPE` , or the document is existed, then everything that is inside `TEMPSCOPE` is deleted. In this example, the parent scope is `Person`, and existing it deletes `a` and `b`. 

Notice that inside `Person` we called `a` and `b` directly. If a variable (for example `a`) is in `TEMPSCOPE` then we dont need to prefix it with `TEMPSCOPE`. So, we don't need to write `(TEMPSCOPE'a + TEMPSCOPE'b)`. `(a+b)` is sufficient. 

# 4. Variable definition order and redefinition

For variables with unique names, the order of definition is not material.

*           a : b;
            ~ more definitions.... ~; 
            b : 10;

is a valid construction. This will set `a` to `10`. 

If the same variable is defined multiple times, then only the final definition up to the point, or if not yet defined, then the first definition after the point matters. 

So, consider: 

*         a : 1;
          a : 2; 
          a : 3;
          a : 4; 
          b : a;

sets `b` to `4`. This takes the final definition of `a`, up to the point `a` was referred to, in the line `b : a;`. The final value of `a` is also `4`.

*         b : a;
          a : 1;
          a : 2; 
          a : 3;
          a : 4; 

sets `b` to `1`. At the point `a` was referred to, in the line `b : a;`, `a` was not defined. So, the first definition of `a` after that, equating to `1`, is taken. Again, final value of `a` is `4`. 

*         a : 1;
          a : 2; 
          b : a;
          a : 3;
          a : 4; 


At the point `a` was referred to, in the line `b : a;`, `a` was already defined, and after the line more redefinitions follow.

But the last definition up to the point of reference is taken. This sets `b` to `2`. Once more, final value of `a` is `4`. 

If the redefinition was inside a composite variable, then upon exiting, the final value is the last definition before the composite variable. 


Example: 

*           a : 10;
            a : 20; 
            b : {
               c : a ;
               
               ~ here a has not yet been defined in this scope. The value of a is thus the last definition at any parent/ grandparent/great grandparent/.... scope. In this case it's 20. ~;
            
            a : 30; 
            
            ~ a is redefined ~ ;

            d : a; 
            
            ~ d is now 30~; 
            
            };
            
            ~ scope of b exited. a is again 20 ~;

If `a:30; ` was in `TEMPSCOPE` (i.e. ` TEMPSCOPE : { a:30;};` ), then the effect would have been the same. `d` will still be `30`. That is: 


*           a : 10;
            a : 20; 
            b : {
               c : a ;
               
               ~ here a has not yet been defined in this scope. The value of a is thus the last definition at any parent/ grandparent/great grandparent/.... scope. In this case it's 20. ~;
            
            TEMPSCOPE : { 
                  a : 30; 
            
                  ~ a is redefined ~ ;
            };
            
            d : a; 
            
            ~ d is now 30~; 
            
            };
            
            ~ scope of b exited. a is again 20 . Although the a inside b is destroyed,it does not affect a outside b. ~;

                       

# 5. Blank Spaces

The blank spaces around `:` are optional. They can be a string of whitespaces of any length as well, and can include blankspace,  tabs, newlines, carriage returns, etc. 

Same logic applies to semicolons, `{}` parentheses, and `()` brackets etc.

# 6. Minimal set of Built in functions relating to variables. 

The following definitions apply to all variables.

## 6.1 TYPE 

All the variables have a type. 

### Accessing the Type of variable.

The type of variables is accessed by the apostrophe syntax. Examples are: 

*         a: TRUE;
          b: a'TYPE;

Note the upper case. This will set `BOOLEAN` , a verbatim string, as the content of `b`.

*         a;
          b: a'TYPE;

This will set `LABEL`, a Verbatim string, as the content of `b`. 

*         a: - 56808.34;
          b: a'TYPE; 

This will set `NUMERIC` as the content of `b`.

*         a: " dfgvdrhnfģhnśãāäčvbžñ |" fgvcd ";
          b: a'TYPE; 

This will set `VERBATIM` as the content of `b`. 

*         a: [4 7 2 8 1] ;
          b: a'TYPE; 

This will set `TENSOR` as the content of `b`. 

*         a: { b: 10; c : "some stuff";};
          b: a'TYPE;

This will set `COMPOSITE` as the content of `b`. 

*         a: |0011100011100|;
          b: a'TYPE;

This will set `NATIVE` as the CONTENT of `b`. 

*         a: UNDEF;
          b: a'TYPE; 

This will set `UNDEF` as the CONTENT of `b`. 

### `UNDEF` vs `LABEL`

It appears, that at the initialization, `a;` the type is `UNDEF`. But in reality, it is not explicitly assigned as undefined.  At this stage, a dummy, undefined pointer  is associated with it, which may be platform dependent. So it may not pass a systematic `UNDEF` check. So it returns `LABEL`. 


Also, if we check the type of a variable holding a type, it will be a `LABEL`. That is: 


*          a: 34631;
           b: a'TYPE;
           c: b'TYPE;

This will set `LABEL` as the CONTENT of `c`, even though `b` contains `NUMERIC`, which is represented as a `VERBATIM`. 

### Defining a Type

Composite types return `COMPOSITE` when checking for type. But sometimes it may be desirable to receive a different answer. Example: 

*          worker : { 
              name : "John Doe";
              age  : 20;
           }; 
           b : worker'TYPE;

This will set `COMPOSITE` as the CONTENT of `b`. But we may want some who to signify, that a `worker` is a `person`. For this we can force the following. 

*          worker : { 
              name : "John Doe";
              age  : 20;
              TYPE : {
                    VERBATIM : "Person";
               };
           }; 
           b : worker'TYPE;

This will set `Person` as the CONTENT of `b`.

This is the only place where keywords like `TYPE` and `VERBATIM` is allowed as variable name on the left side of the `:`. 

It is also possible to force the type of other basic types. So for example, we can write : 

*           a: 19;
            a'TYPE'VERBATIM : "Prime Integer";

Here the `:` syntax is slightly different than the `COMPOSITE`. We cant use the parentheses syntax, because it is not a `COMPOSITE`. So we use the apostrophe symbol directly. 

Types can be redefined : 

*           a: 19;
            a'TYPE'VERBATIM : "Prime";
            a'TYPE'VERBATIM : "Integer";

Here the type is redefined. The same rules as the variable redefinition and precedence applies here. 

We can also use the direct apostrophe syntax for `COMPOSITE`-s. Example: 

*          worker : { 
              name : "John Doe";
              age  : 20;
           }; 
           worker'TYPE'VERBATIM : "Person";

This is the same as the other example above where type was defined inside the worker.

TYPES can't be defined inside a `TEMPSCOPE`. If defined inside a `TEMPSCOPE` it will generate an undefined behavior.      

### Type initialization and default values

While types aren't necessary, it is possible to force a variable to start with a type. Example: 

*           a: NUMERIC'DEFAULT;

Default values can be accessed using the apostrophe-`DEFAULT` construct. In the example above a pointer of numeric type is created. The exacts may depend on the platform. 

Assigning defaults of `COMPOSITE`-s will be discussed later. 



## 6.2 Size

This can't be redefined. This definition applies to every primitive types. 

*          a: 10; 
           b: a'SIZE ;

This sets a value of `1` inside `b`. `NUMERIC`, `UNDEF`, `LABEL`, and `BOOLEAN` returns `1` as size.

*          a: "23589hk468 ďģýwęëã ñ45÷÷×";
           b: a'SIZE;

This returns the count of minimal non-trivial `VERBATIM`-s inside the full `VERBATIM`. The minimal non-trivial `VERBATIM` is a single UTF-16 character. Therefore it sets the count of UTF-16 characters inside the `VERBATIM`. Double quotes are not included in the count. 

*         a: |00110011|;
          b: a'SIZE;

This, using the same reasoning as `VERBATIM`-s returns the number of `NATIVE` symbols in the chain. In this case, it is the count of `0`-s, and `1`-s. 

*         a : [ [1] [1 2] 9 [[1 2] [3 4 5]] ] ;
          b : a'SIZE; 

This returns a `TENSOR`. The final output,that is set inside `b` is: 

*         [4 [1] [2] 1 [2 [2] [3]]]

The first 4 indicates that the `TENSOR` has 4 children . The first one is a `TENSOR` in itself, and has 1 element. Next one is another `TENSOR` with 2 elements. Then a single `1`, indicating a `NUMERIC`, a `BOOLEAN` or an `UNDEF` or even a `LABEL` type. Then we get another `TENSOR`. Using the same logic, this is a `TENSOR` with 2 children, a `TENSOR` with 2 elements and another with 3.

Size of `COMPOSITE`-s will be discussed later.

## MEMSPAN

This describes the memory layout of a variable. Will also be discussed later.

## STORAGE

It is possible to access and dictate the method used to store a variable in memory. This will also be discussed later. 