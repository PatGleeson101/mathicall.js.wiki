# Planned features
> Several new features are planned for MathicallJS!

#### Contents
[Existing Modules](#existing-modules)<br/>
[New modules](#new-modules)<br/>
[Other features](#other-features)<br/>

## Existing modules
### Vectors
- Quaternion rotations
- Euler angles
- Polar form
- Optional vector class

### Random numbers
- Linear congruential generator (LCG)
- Permuted congruential generator (PCG)
- xorshift*
- Non-uniform distributions (e.g. normal distribution using ziggurat algorithm)
- Sphere sampling

### Noise generation
- Perlin noise in 3 and n dimensions (2 dimensions implemented)
- OpenSimplex noise in 2, 3 and n dimensions
- Worley noise in 2, 3 and n dimensions

### Matrices
- Row reduction
- Determinant
- Inversion

### Integers
- Prime number generation
- Primality checking
- Prime factorisation
- Smart overflow checking in `choose` and `permute` functions to quickly return `Number.MAX_VALUE` when overflow will occur

### Sets and arrays
- Set intersection, disjunction, and union
- Array sorting
- Median
- Mode

## New modules
- Interpolation
- Complex numbers
- Maths parser
- Statistics

## Other features
- Support for web workers
- Errors, warnings and debugging
- Optimisation of internally-used constants to increase speed
