Typing 
======

SDCN variables aren't explicitly typed. There is a type inference system.

The following Types are available. 

## BOOLEAN 

Boolean values are written in all caps. 

* `TRUE`
* `FALSE`

To declare and initialize a boolean, the following is used:

* `VARNAME : TRUE; `

or 

* `VARNAME : FALSE; `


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

Two declare and initialize a variable, do : 

* `VARNAME : 235.79;`

or 

* `varname : - 3453;`

The white space around - is ignored.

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

A single | charachter inside a verbatim will cause failure. 

Verbatims can contain new lines and other white spaces.

So this is a valid verbatim : 

* `" first line newline
Ğřeþñý newline
  newline tab tab tab  Last line"`

Again, `newline` and `tab` are place holders, because github does not display those properly.

The white spaces are treated verbatim.

A single charachter is also a verbatim. 

The best way of storing verbatims are left to the compiler / interpreter.

## Tensor

Every other type can be placed inside a tensor. 


**There are also other types, that we will review in [types part two](SDEN-VARIABLE-TYPE-SYSTEM-TWO).**

## Type bootstraping

The following methods are implemented by the compiler so that the types can be understood by the machine it is being used on. It is the minimal set of methods related to types needed to implement other methods.

### TYPE

Returns the type of a variable. 

The returns are : 

1. `BOOLEAN` for boolean
2. `NUMERICAL` for numerical 
3. `NATIVE` for native minimal array
4. `VERBATIM` for verbatim

### ALLOWEDSYMBOLS

This will return a set of allowed symbols for an allowed type. 

Example: for numerical type in a modern consumer binary digital computer of 2022, it will return `+-.0123456789`

If a computer for example implements square root of -1 in hardware level, then it will return the symbol for it as well as the rest above. 

For native minimal arrays, it returns the set of symbols allowed. For example, for digital binary, it will return `01`

### DEFAULTVALUE

Returns the default value for each type.

* For `BOOLEAN` it's `FALSE` 
* For `NUMERICAL` it's `0.0`
* For `VERBATIM` it's `""` or empty string
* For `NATIVE MINIMAL ARRAY` it's the lowest value digit. For example, in binary, it's 0. In balanced ternary, it's the symbol for -1.


