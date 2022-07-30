We have discussed simple variable declarations and initialization.

We take a look at more complex methods. 

# Complex Variables

Variables can be nested. Similar to object oriented programming, attributes and methods can be aggregated. Complex variables are written as follows:

    Var : { 
        some data : value;
        some more data : value;
    };



`some data` (note, space is allowed) is now an attribute of `Var`, or a sub-variable. The same way, further nesting is possible. 

Example : 

    Var : { 
        some data : { 
            some other data : { 
                even other data : value;
                more other data : value; 
            };
            some different data : value;
        };
        some more data : value;
    };

Sub-variables, or attributes are accessed by a `'` (single tick) operator. Decimal point is used only for decimal point. Example : 

Given : 

    Var : {
        some data : value1;
        some more data : value2;
    };

Using

`Var'{some data}` will return `value1`. 

 Since `some data` has a space in it, it is enclosed in `{}`. 

 It'd be possible to use something like : 

`Var'{a command instruction}`. If the command instruction evaluates to `some data` (note: no quotes), it will return `value1` as well.

 Note : the space in variable name is experimental. So, this may change in future. 

 ## Attributes of Types 

For example, the attributes for types, defined previously, can be called like this : 

    boolvar : FALSE;
    vtype : boolvar'TYPE;

`vtype` will contain `FALSE` .

    numericVar : - 1893.00281 ;
    ntype : numericVar'ALLOWEDSYMBOLS;


`ntype` will contain `+-.0123456789`.

If a computer for example implements square root of -1 in hardware level, then it will return the symbol for it as well as the rest above.

 # Command syntax

A command is prefixed with a `!`. 

For example, to load a include file (or a module), one uses : 

* `! USE modulename;`

The `!` symbol tells the compiler/interpreter that what follows is a command. 

We will see more uses of the `!` syntax soon. 

