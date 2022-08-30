Variable storage is dependent on memory, and thus hardware calls are needed.

# Arrays

Arrays are dynamic in nature. So the `2x` resize scheme is implemented. 

We write : 

           ARRAY : { 
               ELEMENTS : [UNDEF] ;
               FIRSTINS : -1;
               ( & ) : # { { SELF } {OPERANDS $ {0} } } { SELF & {OPERANDS $ {0} } }
               {
                    ? {
                           { 
                                 { ELEMENTS${0} = UNDEF} 
                               \ { OPERANDS'SIZE = 0}  
                           } { 
                                  ! {@ MEMORY} ' CREATE {OPERANDS $ {0}}'SIZE {ELEMENTS $ {0}};
                                  ! {@ MEMORY} ' INSERT {ELEMENTS $ {0}}  {OPERANDS $ {0}}; 
                           } ;
                           { 
                                  ? {
                                           { FIRSTINS `= -1  ~{no place left to insert} }  
                                           {
                                                FIRSTINS : ELEMENTS'SIZE;
                                                _ {0 (ELEMENTS'SIZE - 1) 1}
                                                  {
                                                        
                                                       ! {@ MEMORY} ' INCREASE {OPERANDS $ {0}}'SIZE {ELEMENTS};
                                                  } ;
                                                ! {@ MEMORY} ' INSERT {ELEMENTS $ {FIRTSINS}}  {OPERANDS $ {0}}; 
                                                FIRSTINS : FIRSTINS + 1;
                                                ? {FIRSTINS >= ELEMENTS'SIZE } {FIRSTINS : FIRSTINS - 1;}; 
                                           };
                                           {
                                                ! {@ MEMORY} ' INSERT {ELEMENTS $ {FIRTSINS}}  {OPERANDS $ {0}}; 
                                           };
                                    };
                           };
                      }
                };

           };