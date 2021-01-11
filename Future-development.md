# Future development

This document describes the work-in-progress features of MathicallJS, as well as proposed features that are likely to appear in future versions.

#### Contents
[Work in progress](#work-in-progress)<br/>
[Proposed features](#proposed-features)<br/>

## Work in progress
### General
- Developer guide
- Full debug implementation
- Cascading library options
	- setOutputArrayType(), setOutputFloatArrayType() & setOutputIntArrayType()

### Sublibraries
#### Array
- Count occurences in array
- Union, intersection, difference and symmetric difference of arrays (union(), intersect(), diff(), symdiff())
- Array sorting

#### Matrix
- Optimised matrix multiplication for square 2D, 3D & 4D matrices
- Matrix-vector multiplication, with optimised 2D, 3D & 4D variants.

#### Complex
- Full documentation

#### Random (temporarily unavailable)
- Complete transition to _beta-3.0.0_ library structure
- Support for normal, exponential and binomial distributions
- Random sphere sampling
- Support for both random sequences and random mappings

#### Noise (temporarily unavailable)
- Complete transition of Perlin noise to new library structure
- n-dimensional Perlin noise

#### Statistics (new)
- Sum, mean, median & mode
- Variance and standard deviation
- Optional frequency input
- Probability density, cumulative distribution and inverse functions for uniform, normal, and exponential distributions

#### Numerical (new)
- Approximate given value as a fraction

## Proposed features
### General
- Better code commenting
- Code formatting / prettifying
- Availability as an `npm` package
- Async, GPU and web-worker support, with corresponding cascading library options
	- Node.js compatability for these features
- A directory of examples
- Test suite / benchmark suite
- Eventual shift of API documentation to GitHub pages site
- Polyfills where appropriate

### Sublibraries
#### Standard
- Accurate n-th root algorithm

#### Vector
- Better support for polar form
- Quaternions

#### Matrix
- Row reduction (rref)
- Determinant for >2D matrices
- Inversion of >2D matrices
- Complex matrices
- Sparse matrices
- Eigenvalues/vectors
- Integer powers of matrices ( pow(mat, n) )
- Cofactor matrix

#### Integer
- Prime number generation
- Primality checking
- Prime factorisations
- Factor listing

#### Random (temporarily unavailable)
- Improved range of underlying algorithms for random number generation
	- Linear & permuted congruential generators, xorshift*
	- Optional parameter to select specific algorithm
- Generate sets of random values

#### Noise (temporarily unavailable)
- Worley noise
- OpenSimplex noise

#### Array
- Concatenate typed arrays
- Optimise maximum linear search length
- Multidimensional arrays
- Optional parameter in `indexOf` to find last (instead of first) occurrence.
- Optional parameters for start and stop indices in all array operations

#### Numerical (new)
- Numerical definite integrals
- Numerical derivatives
- Iterative equation solving
- Numerical optimisation

#### Statistics (new)
- Linear/general regression
- Coefficient of correlation & determination

#### Signal (new)
- Fast Fourier transform
- Array convolution

#### Symbolic (new)
- Expression evaluation
- Function creation from expression
- Equation solving
- Symbolic derivatives
- Symbolic integrals
- LaTeX support
- AsciiMath support
- Ability to add custom functions to symbolic expression library

#### Colour (new)
- Conversion between different colour representations

#### Interpolate (new)
- Interpolation methods (e.g. bilinear interpolation)