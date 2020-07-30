# Matrices
> The `mat` module provides matrix operations.

[Key information]: #key-information
[info]: #key-information

#### Contents
[Key information]<br/>
[Creating matrices](#creating-matrices)

- [Literal](#literal)
- [Constant value](#constant-value)
- [Zeros](#zeros)
- [Identity](#identity)

[Multiplication](#multiplication)<br/>

- [Matrix x matrix](#matrix-multiplication)
- [Vector x matrix](#vector-premultiplication)
- [Matrix x vector](#zeros)

[Other functions](#other-functions)<br/>

- [Scaling](#scaling)
- [Transposing](#transposing)
- [Size](#size)

## Key information
- Dependencies: `vec`
- A matrix with `m` rows and `n` columns is represented as an **Array** of length `m` containing sub-arrays each of length `n`.<br/>
- The matrices returned by functions in this module contian **Float64Array**s as subarrays.

## Creating matrices

### Literal
The most flexible way to create a matrix is to express it as a literal.
###### Example
```javascript
let myMatrix = [ [1, -2, 3], [4, 5, 6], [10, 10, 10], [6, 3.2, 5] ];
```


### Constant value
>```javascript
>.constant(m, n, value)
>```
###### Output
(**Array**) A matrix of size `m`x`n` in which all entries are `value`.
###### Input
(**Number**) `m` | The number of rows.<br>
(**Number**) `n` | The number of columns.<br>
(**Number**) `value` | The value of each entry.
###### Example
```javascript
let result = mat.constant(2, 3, 7.2);
// [ [7.2, 7.2, 7.2], [7.2, 7.2, 7.2] ]
```


### Zeros
>```javascript
>.zeros(m, n)
>```
###### Output
(**Array**) A matrix of size `m`x`n` containing all `0`s.
###### Input
(**Number**) `m` | The number of rows.<br>
(**Number**) `n` | The number of columns.
###### Example
```javascript
let zeroMatrix = mat.zeros(2, 3);
// [ [0, 0, 0], [0, 0, 0] ]
```


### Identity
>```javascript
>.identity(m)
>```
###### Output
(**Array**) A square identity matrix of size `m`x`m`.
###### Input
(**Number**) `m` | The number of rows and columns in the matrix.
###### Example
```javascript
let id4 = mat.identity(4);
/* [ [1, 0, 0, 0], 
	 [0, 1, 0, 0], 
	 [0, 0, 1, 0], 
	 [0, 0, 0, 1] ] */
```


## Multiplication

### Matrix multiplication
>```javascript
>.mult(mat1, mat2)
>```
###### Output
(**Array**) The matrix product of `mat1` and `mat2`.
###### Input
(**Array**) `mat1` | A matrix, as described in [Key information](#key-information).<br>
(**Array**) `mat2` | A matrix, as described in [Key information](#key-information).<br>
###### Example
```javascript
const firstMat = [ [1, -5.5, 4], [50.86, 6, -1] ];
const secondMat = [ [0, 4], [3.14, -4], [12, 12] ];
let product = mat.mult(firstMat, secondMat);
// [ [-17.27, 26], [18.84, 179.44] ]
```
###### Behaviour
If the input matrices are not _conformable_, an error [_may_ be thrown](Overview#key-information). To be conformable, the number of columns in `mat1` and number of rows in `mat2` must be equal.<br/>
See [Key information] for general behaviour.


### Vector premultiplication
>```javascript
>.vmult(vec0, mat0)
>```
###### Output
(**Float64Array**) The result of `mat0` pre-multiplied by `vec0`.
###### Input
(**Array**) `vec0` | A vector, as described in [Vectors](Vectors#key-information).<br>
(**Array**) `mat0` | A matrix, as described in [Key information].
###### Example
```javascript
const vec0 = [1, 2, -3];
const mat0 = [ [0, 1], [-1, 5], [12, 10] ];
let result = mat.vmult(vec0, mat0);
// [-38, -19]
```
###### Behaviour
The input vector is treated as a row-vector. The number of components in `vec0` and the number of rows in `mat0` must be equal, else an error [_may_ be thrown](Overview#key-information).
See [Key information] for general behaviour.


### Vector postmultiplication
>```javascript
>.multv(mat0, vec0)
>```
###### Output
(**Float64Array**) The result of `mat0` post-multiplied by `vec0`.
###### Input
(**Array**) `vec0` | A vector, as described in [Vectors](Vectors#key-information).<br>
(**Array**) `mat0` | A matrix, as described in [Key information].
###### Example
```javascript
const mat0 = [ [8, 7, 6], [-1, 2, 1] ];
const vec0 = [1, 2, -3];
let product = mat.multv(mat0, vec0);
// [4, 0]
```
###### Behaviour
The input vector is treated as a column-vector. The number of columns in `mat0` and the number of components in `vec0` must be equal, else an error [_may_ be thrown](Overview#key-information).
See [Key information] for general behaviour.

## Other functions
### Scaling

>```javascript
>.scale(mat0, k)
>```
###### Output
(**Array**) `mat0` scaled by a facor of `k`.
###### Input
(**Array**) `mat1` | A matrix, as described in [Key information].<br>
(**Number**) `k` | The scale factor.
###### Example
```javascript
let scaledMat = mat.scale([ [4, 5], [1, -1] ], 3);
// [ [12, 15], [3, -3] ]
```
###### Behaviour
See [Key information] for general behaviour.


### Transposing

>```javascript
>.transpose(mat0)
>```
###### Output
(**Array**) The transposed matrix of `mat0`, equivalent to swapping rows and columns.
###### Input
(**Array**) `mat0` | A matrix, as described in [Key information].
###### Example
```javascript
let transposedMat = mat.transpose([ [4, 5], [1, -1], [0, 0] ]);
// [ [4, 1, 0], [5, -1, 0] ]
```
###### Behaviour
See [Key information] for general behaviour.


### Size

>```javascript
>.size(mat0)
>```
###### Output
(**Array**) An array `[m, n]`, where `m` is the number of rows in `mat0` and `n` the number of columns.
###### Input
(**Array**) `mat0` | A matrix, as described in [Key information].
###### Example
```javascript
let size = mat.size([ [4, 5], [1, -1], [0, 0] ]);
// [3, 2]
```
###### Behaviour
See [Key information] for general behaviour.