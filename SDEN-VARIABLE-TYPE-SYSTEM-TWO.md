# Label Type 

We have mentioned a few things before, such as : 

*    numericVar : - 1893.00281 ;
     nsyms : numericVar'ALLOWEDSYMBOLS;

`nsyms` will contain `+-.0123456789`.

and 

*       person : { 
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
 
Calling `person'TYPE` returns a tensor :  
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

This raises the question, what exactly are the things like `VERBATIM`, and what makes up the tensor as we see above? This is another type of variable, called label type. They appear as verbatims, or strings when output to stdout. But internally, they are represented by a native minimal chain. All variable names, method names, special commands, special characters, operators, function names, functions, etc are represented by a label type.

A label type can be prefixed by an `@`, followed by a verbatim, without the `"` marks. For example : 


*   var1 : var3 

