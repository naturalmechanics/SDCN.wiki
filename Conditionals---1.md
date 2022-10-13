Loops are designated with the `?` symbol. 

# Syntax 

The syntax is : 

*           ? {
                 {FIRST CONDITION} {
                               INSTRUCTION 1;
                               INSTRUCTION 2;
                               ~ ... ETC~;
                              };
                 {NEXT CONDITIONS} {
                               INSTRUCTIONS... ;
                              };
                  {ANOTHER CONDITION} { INSTRUCTIONS  ;
                              };
                  { INSTRUCTIONS IF ALL CONDITION FAILS; };
                  { INSTRUCTIONS TO EXECUTE ALLWAYS;};
              };

We said, that INSTRUCTIONS are `;` always executed.  But here we have some INSTRUCTIONS that are conditionally executed. The point is, in there own write, the an act as context free INSTRUCTIONS. So call them INSTRUCTIONS anyways. 

The `?` symbol signifies that the atomic following it, from the opening parentheses immediately following the symbol (whitespaces optional and only limited by computer memory needed to read and process them) up to the matching closing parentheses and semicolon, is a conditional. This atomic is called a conditional block.

The JITC will first evaluate the first atomic, given by `FIRST CONDITION`. If this evaluates to `TRUE`, then the instructions in the immediately following block will be executed. Then the control jumps to to the end of the conditional block. If there are two atomics without conditions, then it executes the last one, which stands for code to execute always. 



If not, the control jumps to the `NEXT CONDITION`. Again, if this evaluates to `TRUE`, the code is executed, finally moving to code to execute always, else jump to `ANOTHER CONDITION`. This continues as long as `CONDITION` are available.  A `CONDITION` and its related `INSTRUCTIONS` each are bounded in `ATOMIC`-s delimited by `{}` and together form a single `INSTRUCTION`, terminated by a `;`. So the JITC looks through such `INSTRUCTION`-s, made of pair `{}` delimited `ATOMIC`-s (pairs are terminated by `;`s) until the first of those `ATOMIC`-s in an `INSTRUCTION`-s evaluates to true, and then the `INSTRUCTION`-s in the second `ATOMIC` of the pair are executed. 

If no `CONDITION` evaluates to true, then the JITC the first `;` terminated `INSTRUCTION` composed of a single atomic, directly inside the conditional block. That is, grandchildren of the conditional blocks are not considered in search of an `INSTRUCTION` with a single `ATOMIC`. Then, children `INSTRUCTION`-s inside this `ATOMIC` are executed. 

If another `;` terminated `INSTRUCTION` composed of a single atomic, directly inside the conditional block is found, then it is executed no matter what. 

# 2. Complex conditions

It is possible to define a condition based on nameless functions which will be discussed later.

# 3. Multiple conditions and Operators

Conditions can be evaluation results of:

1. Relational Algebra
2. Boolean Algebra 
3. Function returns 
4. Command outputs
5. Category Algebra.

Functions, Commands, and Categorywill be discussed later.

## 3.1 Relational Algebra 

Relational Algebra is the result of certain  operators applied on operands.

### Relational Operators

We consider the following relational operators, built into SDCN. These are all order relations.

* `=` : The Equality Operator. 

This is applied as `a = b`. Whitespaces on both sides of the `=` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the values are equal. The rules of deciding equality follows. Otherwise, it returns `FALSE`.

* `>` : The Greater-Than Operator. 

This is applied as `a > b`. Whitespaces on both sides of the `>` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the value of `a` is unambiguously greater than the value of `b`. The rules of deciding greater-than nature, and resolving ambiguity follows. Otherwise, it returns `FALSE`.

* `<` : The Lesser-Than Operator. 

This is applied as `a < b`. Whitespaces on both sides of the `<` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the value of `a` is unambiguously lesser than the value of `b`. The rules of deciding lesser-than nature, and resolving ambiguity follows. Otherwise, it returns `FALSE`.

### Relational Rules

* Composition

It is possible to compose the relations to form new relations. The combination rules are given by operators of boolean algebra. 

*      `>||=` The greater than or equal operator 

This actually implies an `xor` relation. `a >||= b` implies that either `a >b` or `a=b` but not both at the same time. 

However, we might encounter sets of specific structures where either `a >b` or `a=b` or both at the same time can be true. We can represent that as `a>|=b`. These things we will discuss in operator composition. Now, let's only consider relations as mathematical objects.

Generally, we take a set of relations. Relations are normally defined as order on an one dimensional manifold. If you can write `a < b < c` then these things can be ordered as `a,b,c` on a line. But they dont have to be on a line. 

There are structures like posets, where we can have `a < b < c` but they will not be on a line, and there will be no relation defined between `a` and `c`. 

But, let there be a set `R` of relations, and a set `S` of statements. Let there be a set `A` of operators. Then we want 

*       for each `r_i` , `r_j` in `R` , for each `a` in A , `r_i a r_j` in `R`. 


So if we could define a symbol and a definition for `r_i`, `r_j`, and `a` then the definition of `r_i a r_j` will be defined implicitly too and `r_i a r_j` will be an implicit member of `R`

We define the following built in members in `A`. 

*        The convolution operator 
*        The inverse of convolution operator 
*        The involution operator 
*        The inverse of involution operator



## 3.2 Boolean Algebra 

It might be the case, that we want to  compose a result out of multiple `BOOLEAN` values. Boolean operators are used here.

### `BOOLEAN` operators

The following are built into SDCN.

* `&` The Intersection or `AND` operator

* `|` The Union or `OR` operator

* `` ` `` The `NOT` operator
