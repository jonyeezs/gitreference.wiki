<pre>
                    | git bisect start |
                              |
                              V
                 | git bisect good <commit> | ~ where <commit> is last known working commit
                              |
                              V
                | git bisect bad <commit> | ~ where <commit> is the failing commit
                              |
                              V
                  ( is workspace working? )  <___________________________
                               |                                          \ 
                               |                                           \
                               |                                            \      
                              / \                                            \
 | git bisect good | <---Yes /   \ No---> | git bisect bad |                  | No                 
         |                   \   /                     |                      |                  
         \                   \./                       |       ( see msg [...is the first bad commit] ? )  
          \____________________________________________|_______________^      |                |    
                                                                             | Yes            | I messed up
                                                                             V                |
                                                                      | git bisect reset |  <~'reset and do again
</pre>