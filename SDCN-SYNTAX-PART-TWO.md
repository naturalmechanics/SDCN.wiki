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


 ## Accessing Attributes  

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


For example, the attributes for types, defined previously, can be called like this : 

    boolvar : FALSE;
    vtype : boolvar'TYPE;

`vtype` will contain `BOOLEAN` .

    numericVar : - 1893.00281 ;
    nsyms : numericVar'ALLOWEDSYMBOLS;


`nsyms` will contain `+-.0123456789`.

If a computer for example implements square root of -1 in hardware level, then it will return the symbol for it as well as the rest above.

 ## Setting attributes 

Given : 

        var : { 
                subvar : value1 ;
              };

 A consequent statement such as : `var'subvar : value2 ;` would update the value. This would be the same as if the original definition was: 

        var : { 
                subvar : value2 ;
              };


 ## Complex Variable Types

We could have something like : 

*      person : { 
                name : "Some |" fancy |" name " ;
                age : -99 ;
                salary :  {
                  main : {
                    base   : 1000;
                    grants :  500;  
                    };
                  allowance : 100;
                };
              };
 
Calling `person'TYPE` can't return one of the types we defined above. This will return a tensor. 

In this case, the tensor is 

        [    [COMPOUND] 
             [
                        [VERBATIM] 
                        [NUMERICAL]
                        [      [COMPOUND]  
                               [ 
                                        [   [COMPOUND] 
                                            [
                                                  [NUMERICAL] 
                                                  [NUMERICAL]
                                            ] 
                                        ] 
                                        [NUMERICAL] 
                               ] 
                        ] 
             ] 
        ]

 # Command syntax

A command is prefixed with a `!`. 

For example, to load a include file (or a module), one uses : 

* `! USE modulename;`

The `!` symbol tells the compiler/interpreter that what follows is a command. 

We will see more uses of the `!` syntax soon. 

