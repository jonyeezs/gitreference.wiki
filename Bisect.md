<pre>
                  | git bisect start |
                            |
                            V
               | git bisect good <commit> | ~ where <commit> is last known working
                            |
                            V
              | git bisect bad <commit> | ~ where <commit> is the known failing
                            |
                            V
                  ( is workspace working? )  <__________________
                            |                                   \
                            |                                    \
                            |                                     \      
                           / \                                     \
| git bisect good |<--Yes /   \ No-->| git bisect bad |             | No                 
         |                \   /              |                      |                
         \                 \./               |       ( see msg [...is the first bad commit] ? )  
          \__________________________________|_______________^      |              |    
                                                                    | Yes          | I messed up
                                                                    V              |
                                                           | git bisect reset |  <~'reset and do again
</pre>