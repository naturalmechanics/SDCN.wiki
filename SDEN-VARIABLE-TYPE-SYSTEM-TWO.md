# Label Type 

We have mentioned a few things before, such as : 

*     numericVar : - 1893.00281 ;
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

A text based file represents a label with a string, a verbatim. Therefore, dynamically locating a variable would require manipulation of verbatimes, and then converting them so that the compiler/ interpreter can recognize them as a variable label.

If a different method were to be followed to declare variables, such as, say, a binary chain, then we'd need a method to mark that so that again, the compiler/interpreter would recognize them as a variable name. 

A label type can be prefixed by an `@`, followed by a verbatim, For example : 


*      var1 : "var";
       varid : "3";
       var2 : var1 & varid;
       var3 : val1;
       var4 : @ var2;


This converts the content of `var2` ( which is `"var3"`), recognizes due to the presence of the `@` that it should be a variable name, and then extracts the value of that variable (`var3`) and inserts it to `var4`.


# More Mathematical Types

Using the complex type system, we can define more mathematical types. These are, on a digital computer, secondary types, as they can't natively support these. But on a chaos computer, they may be natively supported. We can define : 

*       set : { 
             elements : UNDEF;
            
        };

or

*        group : { 
             set : UNDEF ;
             ops : UNDEF ;
             funcs   : UNDEF ;
             unities : UNDEF;
         }

`UNDEF`  simply means that this has not been defined yet. Notice, that is we call `group'TYPE`, it will return a tensor, like the `person` type above. But, if we want it to output `set` or `group`, then `TYPE` sub-variable needs to be defined. So if we had : 


*       set : { 
             elements : UNDEF;
             TYPE : "MATHEMATICS - SET";
        };

Then we will have `MATHEMATICS - SET` as output to `set'TYPE`.


# Commands and Syntax Associated with Mathematical Types

We can have the following additional commands and Syntax: 

## Setting Type

Mathematical Types and Complex Types let you explicitly set their types. For example, let : 

*       set : { 
             elements : UNDEF;
        };

Then, if we use `set'TYPE : "MATHEMATICS - SET";`, the `type` of `set` will be `"MATHEMATICS - SET";` from here on. The `type` is set by `TYPE` keyword. 

## Variables of Type

We said that SDCN does not have an enforceable type system. However, sometimes it may be useful to define a variable as belonging to a particular type, which will automatically grant them a structure. For example, we have 

*       Set : { 
             elements : UNDEF;
        };

We see, that a set is made of elements. In case of a group, the structure may be even more elaborate. We might want to define : 

*       S6 Group : { 
             elements : UNDEF;
             generators : [ 
                  {Definition of generator 1}
                  {Definition of generator 2}
                          ];
            inverse : some data;
            composition : some definition; 
        };

etc. Now, notice, that the group elements are not defined, however we defined the generators. In a different example, both elements and generators may be undefined. But let's consider this example here. If we could use this as a template for other variables which should also be S6 groups, then we would not have to redefine `generators` every time. 

This can be done using the `&&` operator. It is the structure mixing command. The syntax is: 

        A : && {S6 group} ;

This sets `A` as an empty `S6 group`. 

We might even have a set with some elements defined in it. We notice that `S6 Group` does not contain any element. But we might want to add the generators of an `S6 Group` to a set. We can manually create a new variable, and go like this : 

        set : { elemenets : [tensor] ; } ;
        S6 Group : { 
             elements : UNDEF;
             generators : [ 
                  {Definition of generator 1}
                  {Definition of generator 2}
                          ];
            inverse : some data;
            composition : some definition; 
        };
        VAR1 : {
          elements : set'elements;
          generators : {S6 group}'generators ;
          inverse : {S6 group}'inverse;
          ~ .... etc;
        }

But it'd be easier to do: 

        var1 : && set {S6 Group} ;

This combines all the data or sub-variable of `set` and all sub-variables of `{S6 Group}`. The operand order does not matter. If there exists a sub-variable of the same name in both, then `UNDEF` is overwritten. In the above example `{S6 Group}'elements` is `UNDEF`. So the final `var1'elements` is overwritten by `set'elements`. If the `{S6 Group}'elements` was defined, and the other `UNDEF`, then `var1'elements` would have been equal to `{S6 Group}'elements`. 

That being said if neither is undefined, then a substitution rule need to be applied. 

### If the name of the sub-variable is same in both, then we do : 

        var1 : && set {S6 Group} {substitution rule goes here} ;

Then, the substitution rules will be followed. 

### If the name of the sub-variables are different, then we do : 

        var1 : && set {S6 Group} {substitution rule goes here referring to sub-variable name in set and sub-variable name in S6 group } ;

The substitution rules may not be necessary, if one of the sub-variables is `UNDEF`. Notice, however, we have another block  containing `{substitution rule goes here referring to sub-variable name in set and sub-variable name in S6 group }`. This merges the sub-variable of `set` with a the mentioned sub-variable of `{S6 group}`, and returns under the name of the sub-variable of `set`.

So : 

        set : { elemenets : [tensor] ; } ;
        S6 Group : { 
             components : UNDEF;
             generators : [ 
                  {Definition of generator 1}
                  {Definition of generator 2}
                          ];
            inverse : some data;
            composition : some definition; 
        };
        VAR1 :  && set {S6 Group} {elements : function of {set'elements} {{S6 Group}'components}; };

will now merge `{set'elements}` and `{{S6 Group}'components} `, respecting the `UNDEF`-s using the funtion. We will refer to this result as `r`. `r` is set to sub-variable `elements` of `var1`. 

We could eliminate the `element:` part. Notice that the first operand to the first `&&` is `set`. Everything that remains after removing `set'` (note the single quote) from the first input to the function - in this case just the `element` - is pushed as a sub-variable of `VAR1`, and `r` is assigned to it. That is : `VAR1'elements : r;`. In this case order of input matters, the sub-variable name follows the name of the sub-variable of the first input to the function.

### Type transience 

If both `set` and `S6 Group` has a `TYPE` defined, with different types, then we will need a substitution rule like above. So we can do : 

        var1 : && set {S6 Group} {var1'TYPE : command to set type} ;

### More complex merging

Assume variables  : 

*         v1 : {
                a : {
                        a1:1 ;
                        a2 : 2;
                     }; 
                x :0;
               };


*         v2 : {
                b : {
                        a1 : 1 ;
                        a3 : 3;
                     }; 
                y : 9;
               };


A merging could look like : 

*          v3 : && v1 v2 {  && v1'a v2'b { some function with inputs v1'a'a2 and v2'a'a3  ;} ;} ;
TODO : MAY BE REPLACE `{  && v1'a v2'b` with `{ a var: && v1'a v2'b`

In this case, `some function` will take two inputs and return one output. The inputs, in order, will be `v1'a'a2` and `v2'a'a3`. This will result in : 

           v3 : {
                   a: {
                         a1: 1;
                         a2: output of some function (see above);
                         a3: 3;
                      };
                    x : 0;
                    y : 9;
                 };

We can also use a nameless function, and write, for example : 

*          v3 : && v1 v2 {  && v1'a v2'b { v1'a'a2 + v2'a'a3 ;} ;} ;

## Type Hierarchy 

Every group is also a set, but not every set is a group. However, imagine this definition: 

        set : { elemenets : [tensor] ; } ;
        S6 Group : { 
             components : UNDEF;
             generators : [ 
                  {Definition of generator 1}
                  {Definition of generator 2}
                          ]
            inverse : some data;
            composition : some definition; 
        };
        VAR1 :  && set {S6 Group} {
                                { function combining {set'elements} {{S6 Group}'components}; } ;
                                {  [set'TYPE {S6 Group}'TYPE ] ; } 

        }; 


So, if were to ask the type of `var1` after the merging, it will be a tensor, with the most elementary type being the first element of it, and rising in complexity hierarchy in every successive element. The tensor elements are thus of `LABEL TYPE`-s expressed in `VERBATIM`-s. 
