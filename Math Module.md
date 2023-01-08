# Import the Module

```
from Technology import math
```

## Function

This module is used for mathematical algorithms

## PascalTriangle
```
PascalTriangle(limit:int) -> list
```

This function is a generator that generates a series of Pascal's Triangles, the only difference from the `PascalTriangle_Loop` function is that this function can limit the number of layers generated

**Parameter_Role**
- limit: Use to limit the number of layers this function generates


### Example
```
Array = PascalTriangle(limit=20)
# Print the series
for each in Array:
 print(each)
```

## PascalTriangle_Loop

This function is used to output an infinite number of Pascal's Triangle series