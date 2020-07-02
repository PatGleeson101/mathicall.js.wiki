# Vectors
> The `vec` module provides common vector operations.

#### Contents
[Conventions](#conventions)\
[Operations](#operations)\
[-Fractional component](#fractional-component)\
[-Dot product](#dot-product)\
[-Cross product](#cross-product)\
[-Summation](#summation)\
[-Addition](#addition)\
[-Subtraction](#subtraction)\
[-Magnitude](#magnitude)\
[-Scalar multiplication](#scalar-multiplication)\
[-Angles](#angles)

## Conventions
- Vectors are represented as arrays, for example: [13, -12, 17.5]
- Operations never modify the original array(s)
- Angles are in radians
- Most operations come in 2D, 3D and non-dimension-specific variants.\
See MathicallJS Principles for broader conventions.

## Component-wise operations
### Dot product
`dot(vec1, vec2)` returns the dot product of two vectors.\
`dot2(vec1, vec2)` assumes the vectors are two-dimensional.\
`dot3(vec1, vec2)` assumes the vectors are three-dimensional.\
Edge-case behaviour:
- `dot(vec1, vec2)` acts according to the length of the first vector

### Cross product
`cross3(vec1, vec2)` returns the cross product of two three-dimensional vectors.

### Summation
### Addition
### Subtraction
### Magnitude
### Scalar multiplication
### Angles
### Component-wise operations

