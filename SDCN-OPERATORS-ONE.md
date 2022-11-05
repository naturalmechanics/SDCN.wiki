# Bootstrap operators

A minimal set of OPERATORS can be defined based on the platform SDCN is running on.

Any UTF-16 character chain, up to 4 elements long, can be used as a symbol for an operator. 

For digital binary computers, the following are defined : 

## Arithmetic Operators 

### + 

The mathematical plus operator. 

When used between two numericals, it returns the sum. Then, this operator is commutative, and associative.

### - 

The mathematical minus operator. 

When used between two numericals, it returns the value of first subtract second. This is not associative, or commutative.

If nothing further is mentioned, then the operator precedence for `-` alone is left to right.

### * 

The mathematical multiplication operator.

When used between two numericals, it returns the product. Then, this operator is commutative, and associative.

### /

The mathematical division operator. 

When used between two numericals, it returns the value of first divided by second, in floating point. This is not transitive, associative, or commutative.

If nothing further is mentioned, then the operator precedence for `/` alone is left to right.

### ^

The mathematical power operator. 

When used between two numericals, it returns the value of first raised to the power of second. This is not associative, or commutative.

If nothing further is mentioned, then the operator precedence for `^` alone is left to right.

### %

The mathematical modulo operaton operator. 

When used between two numericals, it returns the value of integer remainder of first dived by second. This is not associative, or commutative.

If nothing further is mentioned, then the operator precedence for `%` alone is left to right.

The precedence of the operators may be given by `()` or PEMDAS rule. `%` takes precedence after division.

It is suggested to enclose all mathematical operations in `()` anyway.

A variable can be set as : 

* `varname : 3 + 5 * (15 / 3 % 2)` . This sets the variable to `8`.

## Range operator

> ### .. 

> This is the range operator. This returns an integer range between the operands, both included. The return type is a 1D tensor.

> Example : `1 .. 10` returns `[1 2 3 4 5 6 7 8 9 10]`.

> Not a bootstrap operator

## Tensor and Chain Operators 

### & 

This is a concatenation operator. This can be applied on tensors and chains. This is associative but not commutative.

Applying on a chain, it adds the chains together.

**Native minimal chains**: `|0101| & |1100| = |01011100|`. Note that for native minimal chains in modern digital binary computers, a 4 digit binary code is generally padded with zeros to the left to make it 8 digits. But the `&` disregards the padding zeros.

**Verbatim**: `"abc" & "de" = "abcde"`. This is equivalent to string concatenation in usual languages.

Applying on a tensor, it adds the new objects along the final axis. Size is disregarded. If the operands are not of same dimension, the smaller dimensioned operand is elevated to the higher dimension. 

* `[ 1 2 3 4 ] & [ 5 6 ] = [1 2 3 4 5 6]` : concat along axis 1
* `[ [ 1 2 3 ] [ 4 5 6 ] ] & [7 8 9] = [ [ 1 2 3] [4 5 6] [ 7 8 9] ]` : concat along axis 2
* `[ [ 1 2 3 ] [ 4 5 6 ] ] & [7 8 ] = [ [ 1 2 3] [4 5 6] [ 7 8 ] ] ` : concat alone axis 2
* `[ [ 1 2 3 ] [ 4 5 6 ] ] & [ [7 8 9] [10 11 12]] = [ [ 1 2 3] [4 5 6] [ 7 8 9] [10 11 12] ]` : concat along axis 2
* `[ [ [ 1 2 1] [3 4 1]] [[ 5 6 1] [7 8 1]] ] & [9 10 1] = [ [ [ 1 2 1] [3 4 1]] [[ 5 6 1] [7 8 1]] [[9 10]]] ` : second operand elevated to 3 dimension and concatenated along axis 3. It is equivalent to `[ [ [ 1 2 1] [3 4 1]] [[ 5 6 1] [7 8 1]] ] & [ [ [9 10 1] ] ] `

### $

This is the slice operator. This returns a subset of a chain or a tensor. The first element is at index `0`.

On chains, `CHAINVAR $ {index}` will return the element in space.  Example : `|0011| $ {2} = 1`.

On chains, `CHAINVAR $ {start .. end}` will return the subchain between start and end. Example `"abcdefgh" $ {2..4} = "cde"`.

On tensors, this is slightly different. 

TBD

> ### << 

> Pop front 

> ### >> 

> Pop back

> ### .l 

> Return last index

> ### .> 

> Push front

> ### .<

> Push back

> These are not strictly necessary



## Logical operators

### ,

Logical OR

### ` (backtick)

Logical NOT

### 

\ Logical AND

## Comparison or Relational operators 

### `=` : The Equality Operator. 

This is applied as `a = b`. Whitespaces on both sides of the `=` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the values are equal. The rules of deciding equality follows. Otherwise, it returns `FALSE`.

### `>` : The Greater-Than Operator. 

This is applied as `a > b`. Whitespaces on both sides of the `>` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the value of `a` is unambiguously greater than the value of `b`. The rules of deciding greater-than nature, and resolving ambiguity follows. Otherwise, it returns `FALSE`.


### `<` : The Lesser-Than Operator. 

This is applied as `a < b`. Whitespaces on both sides of the `<` sign are arbitrary and subject only to hardware limitations. 

This will return `TRUE` if and only if, the value of `a` is unambiguously lesser than the value of `b`. The rules of deciding lesser-than nature, and resolving ambiguity follows. Otherwise, it returns `FALSE`.


### Relational Algebra and Rules

All relational operators ultimately investigate membership of a set. 

Let `a \in A, b \in B, r \in R`. Let `r` be a relation, then `a r b` is basically a test to see whether `(a,b) \in R` or not. `(a,b)` is an ordered pair, and `R` is a set that contains various ordered pairs `(a_prime, b_prime)` such that `a_prime \in A, b_prime \in B`. Therefore, a relation will ultimately evaluate to true or false, elements of boolean nature, upon which a boolean algebra may be applied.

 
* Composition

It is possible to combine relations to form new relations. 


> > > > It is possible to compose the relations to form new relations. The combination rules are given by operators of boolean algebra. 

> > > > *      `>\\=` The greater than or equal operator 

> > > > This actually implies an `xor` relation. `a >\\= b` implies that either `a >b` or `a=b` but not both at the same time. 

> > > > However, we might encounter sets of specific structures where either `a >b` or `a=b` or both at the same time can be true. We can represent that as `a>\=b`. These things we will discuss in operator composition. Now, let's only consider relations as mathematical objects.

> > > > Generally, we take a set of relations. Relations are normally defined as order on an one dimensional manifold. If you can write `a < b < c` then these things can be ordered as `a,b,c` on a line. But they dont have to be on a line. 

> > > > There are structures like posets, where we can have `a < b < c` but they will not be on a line, and there will be no relation defined between `a` and `c`. 

> > > > But, let there be a set `R` of relations, and a set `S` of statements. Let there be a set `A` of operators. Then we want 

> > > > *       for each `r_i` , `r_j` in `R` , for each `a` in A , `r_i a r_j` in `R`. 


> > > > So if we could define a symbol and a definition for `r_i`, `r_j`, and `a` then the definition of `r_i a r_j` will be defined implicitly too and `r_i a r_j` will be an implicit member of `R`

> > > > We define the following built in members in `A`. 

> > > > *        The convolution operator 
> > > > *        The inverse of convolution operator 
> > > > *        The involution operator 
> > > > *        The inverse of involution operator



## Type commands 

## && 

Structure composition

## $$

Structure Slicing

