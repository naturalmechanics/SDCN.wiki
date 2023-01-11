Typing 
======

SDCN variables aren't explicitly typed. There is a type inference system.

The following Types are available. 

## Logical

Logical types represents the elements of logic. In a binary computer, this is  equivalent to boolean.

Boolean or logical values are written in all caps. 

* `TRUE`
* `FALSE`

To declare and initialize a logical, the following is used:

* `VARNAME : TRUE; `

or 

* `VARNAME : FALSE; `

In case of a ternary computer, it is assumed, that suitable words would be found for the three logic levels. For example, `-1` logic could be `FALSE`, `+1` could be `TRUE` and `0` could be `UNDEF`. If `UNDEF` is implemented in a binary computer, then it is considered an emulation of a trinary logic with 

* `-1 = FALSE`
* ` 0 = UNDEF`
* `+1 = TRUE `

## Numerical 

Any character string made of only decimal point (`.`), the negation operator, the plus sign and numbers is a numerical. 

Currently computers do not support complex numbers in the CPU machine code level. 

However, should a CPU exist that can support other numbers, such as complex numbers, quaternions, etc, then all symbols usable to represent such a system, not listed here, will count as numerical. 

This potentially breaks platform portability. The programmer is supposed to work with this consideration in mind.

Examples : 

* `2.4663`
* `- 4673.668`

Currently, engineering notation, such as `24.642e5 = 24.642 × 10^5` is not supported.


Efficient storage (such as single precision or double precision) is done automatically by the compiler / interpreter.

To declare and initialize a variable, do : 

* `VARNAME : 235.79;`

or 

* `varname : - 3453;`

The white space around the `-` sign is ignored.

## Native minimal chain

A native minimal chain is a collection of natively supported symbols. In a binary digital computer this will be bits.

Native minimal chains are delimited by `| |`.

Example : 

* `|00100111|`

In a ternary computer, it will be able to accept symbols responsible for the three ternary digits. 

However writing `|00112200|` in a binary computer would fail.

The proper storage of such chains is left to the compiler. If, for example, there are 9 bits, then properly distributing them to two bytes is the compiler's job.

## Verbatim 
Any valid chain of UTF16 characters is a verbatim. Verbatims are enclosed by `""`.

Example : 

* "My stuff..  äöñüfřßçńłæ 34643 +-÷^" 

Inside a verbatim, `|` acts as an escape.

* `|"` is an escaped double quote.
* `||` is an escaped escape character.

A single | character inside a verbatim will cause failure. 

Verbatims can contain new lines and other white spaces.

So this is a valid verbatim : 

*     " first line 
      Ğřeþñý
      
                           Last line"

The white spaces are treated verbatim.

A single character is also a verbatim. Example :  

* `var : "g";`

The best way of storing verbatims are left to the compiler / interpreter.

## Tensor

Every other type can be placed inside a tensor. 

A tensor is thus a collection of singleton values of other types, or other tensors. 

All elements in a tensor needs to be of the same type. 

Tensors are enclosed by `[]` and each singleton element is separated by a blank space. Additional whitespaces can be used, but will be compressed to single space. 

Example : 

*     booltensor : [TRUE 
             FALSE FALSE tab TRUE]; 

Here, `newline` and `tab` and neighboring blank space will be compressed to a single blank space. So it is equivalent to : 

* `booltensor : [TRUE FALSE FALSE TRUE]; `

A tensor can have multiple tensors as its singleton elements. Example :  

*     booltensor : [ 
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

**There are also other types, that we will review in [types part two](SDEN-VARIABLE-TYPE-SYSTEM-TWO).**

Type bootstraping
=================

The following methods are implemented by the compiler so that the types can be understood by the machine it is being used on. It is the minimal set of methods related to types needed to implement other methods.

## TYPE

Returns the type of a variable. 

The returns are : 

1. `LOGICAL` for logical
2. `NUMERICAL` for numerical 
3. `NATIVE` for native minimal array
4. `VERBATIM` for verbatim
5. `TENSOR` for tensors

## ALLOWEDSYMBOLS

This will return a set of allowed symbols for an allowed type. 

Example: for numerical type in a modern consumer binary digital computer of 2022, it will return `+-.0123456789`

If a computer for example implements square root of -1 in hardware level, then it will return the symbol for it as well as the rest above. 

For native minimal arrays, it returns the set of symbols allowed. For example, for digital binary, it will return `01`

## DEFAULTVALUE

Returns the default value for each type.

* For `LOGICAL` it's `FALSE` 
* For `NUMERICAL` it's `0.0`
* For `VERBATIM` it's `""` or empty string
* For `NATIVE MINIMAL CHAIN` it's the lowest value digit. For example, in binary, it's 0. In balanced ternary, it's the symbol for -1.

Return type is a verbatim.

## LENGTH

Returns the length of a chain, or the size of a tensor along the first dimension.

## SIZE

Returns the full size of a tensor, as a tensor. If the tensor is not a perfect hypercube, then the minimal hypercube spanning the tensor is returned.

## DIMENSION 

Returns the dimension of the tensor.

That being said, the exact syntax of calling these methods will be discussed later. 
