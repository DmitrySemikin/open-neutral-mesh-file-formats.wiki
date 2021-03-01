# Neutral Triangular Mesh (Text) - v1 - Example #

This page provides as an illustration example of simple
Neutral Triangular Mesh file (text variant) and explains
its parts.

The example below defines 4 nodes:
(0, 0, 0), (1, 0, 0), (0, 1, 0), (1, 1, 1)
and the following groups of elements:
 - One "marked" node: 0
 - 3 edges: (0, 1), (1, 2), (3, 0), (1, 3)
 - 2 triangles: (0, 1, 2), (1, 2, 3)

```
            1            4
                    0.0                    0.0                    0.0
                    1.0                    0.0                    0.0
                    0.0                    1.0                    0.0                    
 1.000000000000000e+000 1.000000000000000e+000 1.000000000000000e+000
          101            1
            0
          202            4
            0            1
            1            2
            3            0
            1            3
          303            2
            0            1            2
            1            2            3
        10000            1 |< Beginning of group title - - - - - - - - - - - - - - - - - - - - - - - - - -end of group title >|
          303            0
        10000            3 Title of the second group.                                                                          
          101            0
          202            2
          202            1
```