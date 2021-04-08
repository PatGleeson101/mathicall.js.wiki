# API Documentation

**Parts of this documentation are out of date, and are currently being updated.**

**Make sure you've read the [README](https://github.com/patgleeson101/mathicall.js/blob/master/README.md) for how to access MathicallJS functions**

#### Contents
[Debugging](#debugging)</br>
[Standard functions](#standard-functions)</br>
[Integer functions](#integer-functions)</br>
[Vectors](#vectors)</br>
[Matrices](#matrices)</br>
[Complex numbers](#complex-numbers)</br>
[Arrays](#arrays)</br>



## Debugging
Debugging is still a work in progress and is only available in certain sublibraries. In these sublibraries, inserting `debug.` before the desired function will use debug mode - e.g. `vector.rect.debug.dot([1, 2], [3, 4])`.


## Standard functions
The `standard` sublibrary provides several common maths functions. For convenience, some common functions and constants from javascript's inbuilt `Math` object are also exported. Debug mode is currently available in this sublibrary.

### General behaviour
- Undefined behaviour may result from non-**Number** inputs.

### Features
- [Linear interpolation (lerp)](#linear-interpolation-(lerp))
- [True modulo](#true-modulo)
- [Fractional part](#fractional-part)
- [Radians to degrees](#radians-to-degrees)
- [Degrees to radians](#degrees-to-radians)

#### Linear interpolation (lerp)
>```javascript
>lerp(x, y, r)
>```
###### Output
(**Number**) A value linearly interpolated between `x` and `y` by ratio `r`.
###### Input
(**Number**) `x` | The start value.<br/>
(**Number**) `y` | The end value.<br/>
(**Number**) `r` | The ratio by which to interpolate.
###### Example
```javascript
lerp(7, 9, 0.2); //7.4
```

#### True modulo
>```javascript
>mod(x, m)
>```
###### Output
(**Number**) The difference between `x` and the largest multiple of `m` that is smaller than `x`.
###### Input
(**Number**) `x` | A number.<br/>
(**Number**) `m` | The modulus.
###### Example
```javascript
mod(33, 7); //5
```

#### Fractional part
>```javascript
>fract(x)
>```
###### Output
(**Number**) The fractional part of `x`.
###### Input
(**Number**) `x` | A number.
###### Example
```javascript
fract(3.041); //0.041
fract(-7.3); //-0.3
```

#### Radians to degrees
>```javascript
>deg(radians)
>```
###### Output
(**Number**) The input value `radians` converted to degrees.
###### Input
(**Number**) `radians` | An angle in radians.
###### Example
```javascript
deg(3.141592); //180
```

#### Degrees to radians
>```javascript
>rad(degrees)
>```
###### Output
(**Number**) The input value `degrees` converted to radians.
###### Input
(**Number**) `degrees` | An angle in degrees.
###### Example
```javascript
rad(180); //3.141592...
```


## Integer functions
The `integer` sublibrary provides integer maths, such as combinatorics and common factors. Debug mode is currently available for this sublibrary.

### General behaviour
- Behaviour is undefined for _non-integer_ or _non-**Number**_ inputs.
- Output values larger than `Number.MAX_SAFE_INTEGER` are approximate.
- Results exceeding `Number.MAX_VALUE` return `Number.MAX_VALUE`.

### Features
- [Factorial](#factorial)
- [n choose r](#n-choose-r)
- [n permute r](#n-permute-r)
- [Greatest common divisor](#greatest-common-divisor)
- [Lowest common multiple](#lowest-common-multiple)
- [Modular exponentiation](#modular-exponentiation)

#### Factorial
>```javascript
>factorial(n)
>```
###### Output
(**Number**) `n` factorial, often denoted `n!`.
###### Input
(**Number**) `n` | A non-negative integer.
###### Example
```javascript
factorial(4); //24
```
###### Special behaviour
Negative input will return `undefined`.


#### n choose r
>```javascript
>choose(n, r)
>```
###### Output
(**Number**) The possible number of _unordered_ combinations of `r` items from a group of `n` items.
###### Input
(**Number**) `n` | The total number of items.<br/>
(**Number**) `r` | The selected number of items.
###### Example
```javascript
choose(10, 2); //45
```
###### Special behaviour
Returns `0` if `n` < `0`, `r` < `0` or `r` > `n`.


#### n permute r
>```javascript
>permute(n, r)
>```
###### Output
(**Number**) The possible number of _ordered_ permutations of `r` items from a group of `n` items.
###### Input
(**Number**) `n` | The total number of items.<br>
(**Number**) `r` | The selected number of items.
###### Example
```javascript
permute(12, 4); //11880
```

#### Greatest common divisor
>```javascript
>gcd(a, b)
>```
###### Output
(**Number**) The greatest common divisor of `a` and `b`.
###### Input
(**Number**) `a`, `b` | An integer.
###### Example
```javascript
gcd(63, 14); //7
```
###### Special behaviour
`gcd(0, 0)` returns `0`.<br/>
Otherwise, the returned value is always positive, even for negative input.<br/>


#### Lowest common multiple
>```javascript
>lcm(a, b)
>```
###### Output
(**Number**) The lowest common multiple of `a` and `b`.
###### Input
(**Number**) `a`, `b` | An integer.
###### Example
```javascript
lcm(24, 10); //120
```
###### Special behaviour
The returned value is always non-negative.


#### Modular exponentiation
>```javascript
>mpow(base, exp, m)
>```
###### Output
(**Number**) The remainder when `base` to the power of `exp` is divided by `m`.
###### Input
(**Number**) `base` | The base.<br>
(**Number**) `exp` | The exponent.<br>
(**Number**) `m` | The _modulus_.
###### Example
```javascript
mpow(168, 51, 17); //9
```


## Vectors
The `vector` sublibrary provides vector operations. Vectors are represented as an **Array** or **TypedArray**, with _n_ elements for an _n-dimensional_ vector. For example, `[13, -12, 17.5]` is a 3D vector. `vector` is split into sublibraries for rectangular and polar form. Rectangular form currently has more support.

### General behaviour
- Functions that return a vector provide a `target` parameter, to allow the result to be placed into an existing array. If no target is provided, a new **Float64Array** is returned.
- Most functions have variants optimised for common dimensions (2D, 3D & 4D).
- Angles are in radians.

### Features
- [Rectangular form](#rectangular-form)
- [Polar form](#polar-form)

### Rectangular form
Working with rectangular form should be done from the `vector.rect` sublibrary.

- [Dot product](#dot-product)
- [Cross product](#cross-product)
- [Scalar multiplication](#scalar-multiplication)
- [Addition](#addition)
- [Subtraction](#subtraction)
- [Magnitude](#magnitude)
- [Normalizing](#normalizing)
- [Contained angle](#contained-angle)
- [Fractional part](#fractional-part)
- [Convert to polar](#convert-to-polar)

#### Dot product
>```javascript
>dot(vec1, vec2)
>```
###### Output
(**Number**) The dot product of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector](#vectors).<br>
###### Variants
`dot2(vec1, vec2)` | Assumes `vec1` and `vec2` are [2D](#vectors).<br/>
`dot3(vec1, vec2)` | Assumes `vec1` and `vec2` are [3D](#vectors).<br/>
`dot4(vec1, vec2)` | Assumes `vec1` and `vec2` are [4D](#vectors).
###### Example
```javascript
dot([3, 4], [1.5, 2.5]); //14.5
```

#### Cross product
>```javascript
>cross3(vec1, vec2, ?target)
>```
###### Output
(**Float64Array**) The cross product of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [3D vector](#vectors).
###### Example
```javascript
cross3([12.5, 6, -4], [-1, -1.5, 3]); //[12, -33.5, -12.75]
```

#### Scalar multiplication
>```javascript
>smult(vec, k, ?target)
>```
###### Output
(**Float64Array**) `vec` scaled by factor `k`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector](#vectors).<br/>
(**Number**) `k` | The scale factor.
###### Variants
`smult2(vec, k, ?target)` | Assumes `vec` is [2D](#vectors).<br/>
`smult3(vec, k, ?target)` | Assumes `vec` is [3D](#vectors).<br/>
`smult4(vec, k, ?target)` | Assumes `vec` is [4D](#vectors).
###### Example
```javascript
smult([6.4, 10, 5, -4], 2.5); //[16, 25, 12.5, -10]
```

#### Addition
>```javascript
>add(vec1, vec2, ?target)
>```
###### Output
(**Float64Array**) The sum of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector](#vectors).
###### Variants
`add2(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [2D](#vectors).<br/>
`add3(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [3D](#vectors).<br/>
`add4(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [4D](#vectors).
###### Example
```javascript
add([1, 2, 3, 4], [-2, 1, 4, 5.5]); //[-1, 3, 7, 9.5]
```

#### Subtraction
>```javascript
>sub(vec1, vec2, ?target)
>```
###### Output
(**Float64Array**) `vec1` minus `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector](#vectors).
###### Variants
`sub2(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [2D](#vectors).<br/>
`sub3(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [3D](#vectors).<br/>
`sub4(vec1, vec2, ?target)` | Assumes `vec1` and `vec2` are [4D](#vectors).
###### Example
```javascript
let result = Mathicall.vec.sub([2, 3], [1, 7.5]);
//[1, -4.5]
```

#### Magnitude
>```javascript
>mag(vec)
>```
###### Output
(**Number**) The magnitude of `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector](#vectors).
###### Variants
`mag2(vec)` | Assumes `vec` is [2D](#vectors).<br/>
`mag3(vec)` | Assumes `vec` is [3D](#vectors).<br/>
`mag4(vec)` | Assumes `vec` is [4D](#vectors).
###### Example
```javascript
mag([3, 4]); //5
```

#### Normalizing
>```javascript
>.normalize(vec, ?target)
>```
###### Output
(**Float64Array**) A unit vector in the direction of `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector](#vectors).
###### Variants
`normalize2(vec, ?target)` | Assumes `vec` is [2D](#vectors).<br/>
`normalize3(vec, ?target)` | Assumes `vec` is [3D](#vectors).<br/>
`normalize4(vec, ?target)` | Assumes `vec` is [4D](#vectors).
###### Example
```javascript
normalize([3, 4]); //[0.6, 0.8]
```

#### Contained angle
>```javascript
>angle(vec1, vec2)
>```
###### Output
(**Number**) The angle between `vec1` and `vec2`, in radians.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector](#vectors).
###### Variants
`angle2(vec)` | Assumes `vec1` and `vec2` are [2D](#vectors).<br/>
`angle3(vec)` | Assumes `vec1` and `vec2` are [3D](#vectors).<br/>
`angle4(vec)` | Assumes `vec1` and `vec2` are [4D](#vectors).
###### Example
```javascript
angle([0, 1], [1, 0]); //1.5707...
```

#### Fractional part
>```javascript
>fract(vec, ?target)
>```
###### Output
(**Float64Array**) The fractional part of each component in `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector](#vectors).
###### Variants
`fract2(vec, ?target)` | Assumes `vec` is [2D](#vectors).<br/>
`fract3(vec, ?target)` | Assumes `vec` is [3D](#vectors).<br/>
`fract4(vec, ?target)` | Assumes `vec` is [4D](#vectors).
###### Example
```javascript
fract([10.70, 9, -38.012, 73.99]); //[0.70, 0, -0.012, 0.99]
```

#### Convert to polar
Currently, only 2D vectors can be converted to polar form.
>```javascript
>polar2(vec, ?target)
>```
###### Output
(**Float64Array**) `vec` represented in polar form.
###### Input
(**Array**/**TypedArray**) `vec` | A [2D vector](#vectors) in rectangular form.
###### Example
```javascript
polar2([3, 4]); //[5, 0.927295218]
```


### Polar form
Working with polar form should be done from the `vector.polar` sublibrary. This currently supports the 2D functions `dot2`, `smult2`, `normalize2` and `rect2`, as well as the function `mag` which will work with any dimension. Full documentation will be provided in future.


## Matrices
The `matrix` sublibrary provides matrix operations. Matrices are represented in _flattened_ form, meaning they are a single array instead of an array of arrays. 

### Features
- [Flatten 2D matrix](#flatten-2d-matrix)
- [Constant matrix](#constant-matrix)
- [Zeros matrix](#zeros-matrix)
- [Identity matrix](#identity-matrix)
- [Matrix multiplication](#matrix-multiplication)
- [Scalar multiplication](#scalar-multiplication-1)
<!-- Vector premultiplication-->
<!-- Vector postmultiplication-->
- [Determinant](#determinant)
- [Inverse](#inverse)
- [Transposing](#transposing)
- [Size](#size)


#### Flatten 2D matrix
To create a matrix from a nested array literal, use flatten:
###### Example
```javascript
let myMatrix = matrix.flatten([ [1, -2, 3], [4, 5, 6], [10, 10, 10], [6, 3.2, 5] ]);
```


#### Constant matrix
>```javascript
>constant(m, n, value)
>```
###### Output
(**Array**) A matrix of size `m`x`n` in which all entries are `value`.
###### Input
(**Number**) `m` | The number of rows.<br>
(**Number**) `n` | The number of columns.<br>
(**Number**) `value` | The value of each entry.
###### Example
```javascript
let mat = matrix.constant(2, 3, 7.2);
console.log(mat); // [7.2, 7.2, 7.2, 7.2, 7.2, 7.2 ]
mat.rows; //2
mat.cols; //3
```

#### Zeros matrix
>```javascript
>zeros(m, n)
>```
###### Output
(**Array**) A matrix of size `m`x`n` containing all `0`s.
###### Input
(**Number**) `m` | The number of rows.<br>
(**Number**) `n` | The number of columns.
###### Example
```javascript
zeros(2, 3); //[0, 0, 0, 0, 0, 0]
```


### Identity matrix
>```javascript
>identity(m)
>```
###### Output
(**Array**) A square identity matrix of size `m`x`m`.
###### Input
(**Number**) `m` | The number of rows and columns in the matrix.
###### Example
```javascript
identity(4);
/* [ 1, 0, 0, 0, 
	 0, 1, 0, 0, 
	 0, 0, 1, 0, 
	 0, 0, 0, 1 ] */
```


#### Matrix multiplication
>```javascript
>mmult(mat1, mat2)
>```
###### Output
(**Array**) The matrix product of `mat1` and `mat2`.
###### Input
(**Array**) `mat1` | A [matrix](#matrices).<br>
(**Array**) `mat2` | A [matrix](#matrices).<br>
###### Example
```javascript
const firstMat = matrix.flatten([ [1, -5.5, 4], [50.86, 6, -1] ]);
const secondMat = matrix.flatten([ [0, 4], [3.14, -4], [12, 12] ]);
let product = matrix.mmult(firstMat, secondMat);
/* [ -17.27, 26,
	  18.84, 179.44 ] */
```
###### Special behaviour
If the input matrices are not _conformable_, an error [_may_ be thrown](Getting-started#debugging). To be conformable, the number of columns in `mat1` and number of rows in `mat2` must be equal.<br/>


#### Scalar multiplication
>```javascript
>smult(mat, k, ?target)
>```
###### Output
(**Array**) `mat` scaled by a facor of `k`.
###### Input
(**Array**) `mat` | A [matrix](#matrices).<br>
(**Number**) `k` | The scale factor.
###### Example
```javascript
let scaledMat = matrix.smult([ 4, 5, 1, -1], 3);
/* [ 12, 15,
      3, -3 ] */
```

#### Determinant
Currently, only the determinant of a 2x2 matrix can be computed.
>```javascript
>det2(mat)
>```
###### Output
(**Array**) The determinant of `mat`.
###### Input
(**Array**) `mat` | A 2x2 [matrix](#matrices).<br>
###### Example
```javascript
det2([1, 2, 3, -4]); //-10
```

#### Inverse
Currently, only the inverse of a 2x2 matrix can be computed.
>```javascript
>inverse2(mat, ?target)
>```
###### Output
(**Array**) The inverse of `mat`.
###### Input
(**Array**) `mat` | A 2x2 [matrix](#matrices).<br>
###### Example
```javascript
inverse2([1, 2, 3, -4]); //[0.4, 0.2, 0.3, -0.1]
```

#### Transposing
>```javascript
>transpose(mat, ?target)
>```
###### Output
(**Array**) The transposed matrix of `mat`, equivalent to swapping rows and columns.
###### Input
(**Array**) `mat` | A [matrix](#matrices).
###### Variants
###### Variants
`transpose2(mat, ?target)` | Assumes `mat` is 2x2.<br/>
`transpose3(mat, ?target)` | Assumes `mat` is 3x3.<br/>
`transpose4(mat, ?target)` | Assumes `mat` is 4x4.
###### Example
```javascript
let mat = matrix.flatten([ [4, 5], [1, -1], [0, 0] ])
transpose(mat);
/* [ 4,  1, 0, 
     5, -1, 0 ] */
```

#### Size
>```javascript
>size(mat)
>```
###### Output
(**Array**) An array `[m, n]`, where `m` is the number of rows in `mat` and `n` the number of columns.
###### Input
(**Array**) `mat` | A [matrix](#matrices).
###### Example
```javascript
let mat = matrix.flatten([ [4, 5], [1, -1], [0, 0] ]);
matrix.size(mat); // [3, 2]
```

## Complex numbers
Documentation on the way!


## Arrays
The `array` sublibrary provides array operations.

### Features
- [Index of value](#indexof)
- [Get unique values](#unique-values)
- [Min](#min)
- [Max](#max)
- [Sum](#sum)
- [Product](#product)

#### indexOf
>```javascript
>indexOf(arr, value, ?sorted)
>```
###### Output
(**Number**) The index of `value` in the array `arr`, or `-1` if `value` is not contained.
###### Input
(**Array/TypedArray**) `arr` | The array to be searched.<br/>
(**Number**) `value` | The value to be found.
###### Example
```javascript
let index1 = array.indexOf([1, 2, 3, 4], 3); //2
let index2 = array.indexOf([1, 2, 3, 4], 5); //-1
```

#### Unique values
>```javascript
>unique(arr, ?sorted)
>```
###### Output
(**Array**) An array containing each unique value from `arr`.
###### Input
(**Array/TypedArray**) `arr` | The array to be unique-ified.<br/>
###### Example
```javascript
array.unique([1, 1, 5, 6, -1, 5, 0.3, 0.31, 9, -1]) //[1, 5, 6, -1, 0.3, 0.31, 9]
```

#### Min
>```javascript
>min(arr, ?sorted)
>```
###### Output
(**Number**) The lowest value in `arr`.
###### Input
(**Array/TypedArray**) `arr` | The array to be searched.
###### Example
```javascript
let lowest = array.min([8, 7, 6, 1, -5, 4.2]); //-5
```

#### Max
>```javascript
>max(arr, ?sorted)
>```
###### Output
(**Number**) The highest value in `arr`.
###### Input
(**Array/TypedArray**) `arr` | The array to be searched.
###### Example
```javascript
let highest = array.max([8, 7, 6, 1, -5, 4.2]); //8
```

#### Sum
>```javascript
>sum(arr)
>```
###### Output
(**Number**) The sum of the elements in `arr`.
###### Input
(**Array/TypedArray**) `arr` | The array to be summed.
###### Example
```javascript
let total = array.sum([8, 7, 6, 1, -5, 4.2]); //21.2
```

#### Product
>```javascript
>prod(arr)
>```
###### Output
(**Number**) The product of the elements in `arr`.
###### Input
(**Array/TypedArray**) `arr` | The array whose elements are to be multiplied.
###### Example
```javascript
let product = array.prod([3, 4, 5]); //60
```