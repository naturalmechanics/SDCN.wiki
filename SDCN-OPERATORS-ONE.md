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

* `varname : 3 + 5 * (5 % 2 / 1)`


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

