# API Documentation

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
By default, functions in MathicallJS do not validate their input. To perform these checks, some functions can be called through the sublibrary's `debug` property - e.g. `vector.rect.debug.dot([1, 2], [3, 4])`. This feature is currently incomplete.


## Standard functions
Several common maths functions are available in the `standard` sublibrary.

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

#### Linear mapping
>```javascript
>linmap(x, domain, range)
>```
###### Output
(**Number**) `x` mapped linearly from the interval `domain` to the interval `range`
###### Input
(**Number**) `x` | A value to be mapped
(**Array/TypedArray**) `domain` | The input range
(**Array/TypedArray**) `range` | The mapped range
###### Example
```javascript
linmap(0.5, [0, 1], [10, 20]); //15
linmap(-3, [-1, 5], [0, 1]); //-0.3333333...
```


## Integer functions
The `integer` sublibrary provides integer maths, such as combinatorics and common factors.

### General behaviour
- Behaviour only defined for integer inputs of type **Number**.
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
Negative input will return `undefined`.<br/>
Values of `n` greater than `170` will overflow Javascript's **Number** type.


>```javascript
>computeFactorials(n)
>```
###### Output
(**Float64Array**) An array of all factorials up to `n!`.
###### Input
(**Number**) `n` | A non-negative integer.
###### Example
```javascript
factorial(4); //24
```
###### Special behaviour
Negative input will return an empty array.<br/>
Values of `n` greater than `170` will overflow Javascript's **Number** type.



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
Returns `0` if `n < 0`, `r < 0` or `r > n`.


>```javascript
>precomputeBinomials(n)
>```
This internally pre-computes all `choose(n, r)` up to the provided `n`, which is beneficial if a program calls `choose(n, r)` frequently. By default, values are precomputed up to `n = 30`.
###### Input
(**Number**) `n` | The maximum value of `n` to be precomputed.<br/>
###### Example
```javascript
precomputeBinomials(100);
```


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
The `vector` sublibrary provides vector operations. Vectors are represented as an **Array** or **TypedArray**, with _n_ elements for an _n-dimensional_ vector. For example, `[13, -12, 17.5]` is a 3D vector. `vector` is split into sublibraries for rectangular and polar form, with more support for the former.

### General behaviour
- For functions which return a vector, you can use the optional `target` parameter to provide an existing array into which the output will be stored. If no target is provided, a new **Float64Array** is returned.
- Most functions have variants optimised for common dimensions (2D, 3D & 4D).
- Angles are in radians.

### Features
- [Rectangular form](#rectangular-form)
- [Polar form](#polar-form)

### Rectangular form
Working with rectangular form can be done from the `vector.rect` sublibrary. Since rectangular form is far more common than polar, all functions in `vector.rect` are also accessible directly from `vector`.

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
>scale(vec, k, ?target)
>```
###### Output
(**Float64Array**) `vec` scaled by factor `k`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector](#vectors).<br/>
(**Number**) `k` | The scale factor.
###### Variants
`scale2(vec, k, ?target)` | Assumes `vec` is [2D](#vectors).<br/>
`scale3(vec, k, ?target)` | Assumes `vec` is [3D](#vectors).<br/>
`scale4(vec, k, ?target)` | Assumes `vec` is [4D](#vectors).
###### Example
```javascript
scale([6.4, 10, 5, -4], 2.5); //[16, 25, 12.5, -10]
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
>toPolar2(vec, ?target)
>```
###### Output
(**Float64Array**) `vec` represented in polar form.
###### Input
(**Array**/**TypedArray**) `vec` | A [2D vector](#vectors) in rectangular form.
###### Example
```javascript
toPolar2([3, 4]); //[5, 0.927295218]
```


### Polar form
Working with polar form should be done from the `vector.polar` sublibrary. This currently supports the 2D functions `dot2`, `scale2`, `normalize2` and `rect2`, as well as the function `mag` which will work with any dimension. Full documentation will be provided in future.

#### 2D dot product
>```javascript
>dot2(vec1, vec2)
>```
###### Output
(**Number**) The dot product of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A polar [vector](#vectors).<br>
###### Example
```javascript
dot2([1, 0], [2, Math.PI / 2]); //1.41...
```

#### Magnitude
>```javascript
>mag(vec)
>```
###### Output
(**Number**) The magnitude of `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A polar [vector](#vectors).
###### Example
```javascript
mag([3, Math.PI]); //3
```

#### 2D scalar multiplication
>```javascript
>scale2(vec, k, ?target)
>```
###### Output
(**Float64Array**) `vec` scaled by factor `k`.
###### Input
(**Array**/**TypedArray**) `vec` | A polar [vector](#vectors).<br/>
(**Number**) `k` | The scale factor.
###### Example
```javascript
scale2([4, Math.PI], 2.5); //[10, Math.PI]
scale2([4, Math.PI], -2.5); //[10, 0]
```

#### 2D normalizing
>```javascript
>.normalize2(vec, ?target)
>```
###### Output
(**Float64Array**) A unit vector in the direction of `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A polar [vector](#vectors).
###### Example
```javascript
normalize2([0.1, 0.57]); //[1, 1.57]
normalize2([0, 1.57]); //undefined
```
###### Special behaviour
If the input vector has a magnitude of `0`, the output is `undefined`.


#### Convert to 2D rectangular
>```javascript
>toRect2(vec, ?target)
>```
###### Output
(**Float64Array**) `vec` represented in rectangular form.
###### Input
(**Array**/**TypedArray**) `vec` | A [2D vector](#vectors) in polar form.
###### Example
```javascript
toRect2([20, Math.PI / 6]); //[17.32, 10]
```


## Matrices
The `matrix` sublibrary provides matrix operations. Matrices are represented as a single array in row-major form, with the additional properties `.nrows` and `.ncols`.

### Features
- [Flatten 2D matrix](#flatten-2d-matrix)
- [Constant matrix](#constant-matrix)
- [Zeros matrix](#zeros-matrix)
- [Identity matrix](#identity-matrix)
- [Matrix multiplication](#matrix-multiplication)
- [Scalar multiplication](#scalar-multiplication-1)
- [Vector premultiplication](#vector-premultiplication)
- [Vector postmultiplication](#vector-postmultiplication)
- [Determinant](#determinant)
- [Inverse](#inverse)
- [Transposing](#transposing)
- [Size](#size)
- [Equality](#equality)


#### Flatten 2D matrix
To create a matrix from a nested array literal, use `flatten`. Each sub-array is interpreted as a row.
###### Example
```javascript
let myMatrix = matrix.flatten([ [1, -2, 3], [4, 5, 6], [10, 10, 10], [6, 3.2, 5] ]);
```

#### Constant matrix
>```javascript
>constant(nrows, ncols, value)
>```
###### Output
(**Array**) A matrix of size `nrows x ncols` in which all entries are `value`.
###### Input
(**Number**) `nrows` | The number of rows.<br>
(**Number**) `ncols` | The number of columns.<br>
(**Number**) `value` | The value of each entry.
###### Example
```javascript
let mat = matrix.constant(2, 3, 7.2);
// [7.2, 7.2, 7.2, 7.2, 7.2, 7.2]
mat.nrows; //2
mat.ncols; //3
```

#### Zeros matrix
>```javascript
>zeros(nrows, ncols)
>```
###### Output
(**Array**) A matrix of size `nrows x ncols` containing all `0`s.
###### Input
(**Number**) `nrows` | The number of rows.<br>
(**Number**) `ncols` | The number of columns.
###### Example
```javascript
zeros(2, 3); //[0, 0, 0, 0, 0, 0]
```

### Identity matrix
>```javascript
>identity(n)
>```
###### Output
(**Array**) A square identity matrix of size `n`x`n`.
###### Input
(**Number**) `n` | The number of rows and columns in the matrix.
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
>mult(mat1, mat2)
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
let product = matrix.mult(firstMat, secondMat);
/* [ -17.27, 26,
	  18.84, 179.44 ] */
```
###### Special behaviour
If the input matrices are not _conformable_, an error [_may_ be thrown](Getting-started#debugging). To be conformable, the number of columns in `mat1` and number of rows in `mat2` must be equal.<br/>


#### Scalar multiplication
>```javascript
>scale(mat, k, ?target)
>```
###### Output
(**Array/TypedArray**) `mat` scaled by a factor of `k`.
###### Input
(**Array/TypedArray**) `mat` | A [matrix](#matrices).<br>
(**Number**) `k` | The scale factor.
###### Example
```javascript
let inMat = [ 4, 5, 1, -1]
inMat.nrows = 2;
inMat.ncols = 2;
let scaledMat = matrix.scale(inMat, 3);
/* [ 12, 15,
      3, -3 ] */
```

### Vector premultiplication
>```javascript
>.vmult(vec, mat)
>```
###### Output
(**Float64Array**) The vector obtained when `mat` is pre-multiplied by `vec`.
###### Input
(**Array**) `vec` | A [vector](#vectors).<br>
(**Array**) `mat` | A [matrix](#matrices)
###### Variants
`vmult2x2` | Assumes `mat` is 2x2 and `vec` is 2D.
###### Example
```javascript
const vec = [1, 2, -3];
const mat = matrix.flatten([ [0, 1], [-1, 5], [12, 10] ]);
let result = mat.vmult(vec, mat);
// [-38, -19]
```
###### Behaviour
The input vector is treated as a row-vector. The number of components in `vec` and the number of rows in `mat` must be equal, else an error [_may_ be thrown](Getting-started#debugging).


### Vector postmultiplication
>```javascript
>.multv(mat, vec)
>```
###### Output
(**Float64Array**) The vector result of `mat` post-multiplied by `vec`.
###### Input
(**Array**) `vec` | A [vector](#vectors).<br>
(**Array**) `mat` | A [matrix](#matrices).
###### Example
```javascript
const mat = matrix.flatten([ [8, 7, 6], [-1, 2, 1] ]);
const vec = [1, 2, -3];
let product = mat.multv(mat, vec);
// [4, 0]
```
###### Behaviour
The input vector is treated as a column-vector. The number of columns in `mat` and the number of components in `vec` must be equal, else an error [_may_ be thrown](Getting-started#debugging).


#### Determinant
Currently, only the determinant of a 2x2 matrix can be computed.
>```javascript
>det2x2(mat)
>```
###### Output
(**Array**) The determinant of `mat`.
###### Input
(**Array**) `mat` | A 2x2 [matrix](#matrices).<br>
###### Example
```javascript
det2x2([1, 2, 3, -4]); //-10
```

#### Inverse
Currently, only the inverse of a 2x2 matrix can be computed.
>```javascript
>inverse2x2(mat, ?target)
>```
###### Output
(**Array**) The inverse of `mat`.
###### Input
(**Array**) `mat` | A 2x2 [matrix](#matrices).<br>
###### Example
```javascript
inverse2x2([1, 2, 3, -4]); //[0.4, 0.2, 0.3, -0.1]
```
###### Special behaviour
If the input matrix is singular, the function returns `undefined`.


#### Transposing
Transposing is available for `2x2`, `3x3` and `4x4` matrices.
>```javascript
>transpose2x2(mat, ?target)
>transpose3x3(mat, ?target)
>transpose4x4(mat, ?target)
>```
###### Output
(**Array**) The transposed matrix of `mat`, equivalent to swapping rows and columns.
###### Input
(**Array**) `mat` | A [matrix](#matrices).
###### Example
```javascript
let mat = matrix.flatten([ [4, 5, 1], [1, -1, 4], [0, 0, 5] ]);
transpose3x3(mat);
/* [ 4,  1, 0, 
     5, -1, 0,
	 1,  4, 5 ] */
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

#### Equality
>```javascript
>isEqual(mat1, mat2)
>```
###### Output
(**Boolean**) `true` if the given matrices are equal, and `false` otherwise.
###### Input
(**Array**) `mat1`, `mat2` | A [matrix](#matrices).
###### Example
```javascript
const mat1 = matrix.flatten([ [4, 5], [1, -1], [0, 0] ]);
const mat2 = matrix.flatten([ [4, 5], [1, -1], [0, 0] ]);
matrix.isEqual(mat1, mat2); //true
```



## Complex numbers
Operations on complex numbers are available in the `complex` sublibrary. A complex number is represented as an array with two elements; for example, `[3, 4]`. By default, functions accessed through `complex` interpret these numbers in rectangular form; polar functions can be accessed through `complex.polar`.

### General behaviour
- For functions which return a complex number, you can use the optional `target` parameter to provide an existing array into which the output will be stored. If no target is provided, a new **Float64Array** is returned.
- Angles are in radians.

### Features
- [Shared functions](#shared-functions)
- [Rectangular only](#rectangular-only)
- [Polar only](#polar-only)


### Shared functions
The following functions are available for both rectangular and polar complex numbers.
<br/>

>```javascript
>conj(z, ?target)
>```
Returns the complex conjugate of `z`.


>```javascript
>real(z)
>```
Returns the real part of `z`.


>```javascript
>imag(z)
>```
Returns the imaginary part of `z`.


>```javascript
>arg(z)
>```
Returns the argument of `z`: the angle it makes with the real axis, from `0` to `2 * Math.PI`.


>```javascript
>abs(z)
>```
Returns the absolute value (magnitude) of `z`.

>```javascript
>mult(z1, z2, ?target)
>```
Returns the product of `z1` and `z2`.


>```javascript
>div(z1, z2, ?target)
>```
Returns `z1` divided by `z2`. Will not work if `z2` is `[0, 0]`.


>```javascript
>scale(z, k, ?target)
>```
Returns `z` scaled by factor `k`.


>```javascript
>inverse(z, ?target)
>```
Returns the multiplicative inverse of `z`.
<br/>
<br/>

### Rectangular only
>```javascript
>add(z1, z2, ?target)
>```
Returns the sum of `z1` and `z2`.


>```javascript
>sub(z1, z2, ?target)
>```
Returns `z1` minus `z2`.


>```javascript
>toPolar(z, ?target)
>```
Returns `z` represented in polar form.
<br/>
<br/>

### Polar only
>```javascript
>pow(z, n, ?target)
>```
Returns `z` raised to the power `n`, where `n` is any real number.

>```javascript
>toRect(z, ?target)
>```
Returns `z` represented in rectangular form.
<br/>
<br/>


## Arrays
The `array` sublibrary provides array operations. Several of these are inbuilt into javascript, but are reimplimented here to take advantage of sorted data.

### Features
- [Index of value](#indexof)
- [Get unique values](#unique-values)
- [Min](#min)
- [Max](#max)
- [Sum](#sum)
- [Product](#product)
- [Count occurrences](#count-occurrences)
- [Equality](#equality)
- [Sorting](#sorting)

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
###### Index
The corresponding `imin` function will return the _index_ of the smallest element.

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
###### Index
The corresponding `imax` function will return the _index_ of the largest element.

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


#### Count occurrences
>```javascript
>count(arr, value, ?sorted)
>```
###### Output
(**Number**) The number of occurrences of `value` in `arr`.
###### Example
```javascript
array.count([1, 2, 3, 3, 4], 3); //2
```


#### Equality
>```javascript
>isEqual(arr1, arr2)
>```
Returns `true` if the arrays have the same length and corresponding elements are equal, and `false` otherwise.
###### Example
```javascript
array.isEqual([1, 2, 3, 4], [1, 2, 3, 4]); //true
array.isEqual([4, 3, 2, 1], [1, 2, 3, 4]); //false
```


#### Sorting
Currently radix sort is only implemented for `Uint8Array`s.
>```javascript
>sortUint8(arr, ?target)
>```



## Random numbers
`random` contains functions for generating seeded and unseeded pseudorandom numbers, as well as Perlin noise.

### Unseeded random numbers
The following functions use `Math.random()` to generate values according to the given distribution. If `count` is defined they return an array containing the appropriate number of random values; if `count` is undefined, they return a single value.
>```javascript
>unif(?a, ?b, ?count) //Uniformly distributed real number(s) between a and b
>int(a, b, ?count) //Uniformly distributed integer(s) between a and b
>norm(?mean, ?sd, ?count) //Normally distributed number(s) centred at 'mean' with standard deviation 'sd'.
>exp(?lambda, ?count) //Exponentially distributed number(s) with mean 'lambda'
>```


### Seeded generators
A seeded sequence can be created using one of the following initialisers, corresponding with their unseeded counterparts.

If provided, `seed` should be an integer from 1 to 214748364.
>```javascript
>Unif(?a, ?b, ?seed)
>Int(a, b, ?seed)
>Norm(?mean, ?sd, ?seed)
>Exp(?lambda, ?seed)
>```

Below is an example using the `Unif` generator:
```javascript
const rand = Mathicall.random.Unif(10, 20, 10456);
rand(); // 13.456742...
rand(3); //[14.563478, 19.95867, 11.0133]
rand.seed(); //10456 [current seed]
rand.seed(10456); //Reset sequence with current seed
rand(); //13.456742... 
rand.seed(1345) //Set new seed
rand() //17.59743 [different sequence]
rand.range(); //[10, 20]
rand.range(0, 3) //Change range
rand() //1.1992...
```

### Perlin noise
A Perlin noise generator can be created similarly to other seeded random generators.

>```javascript
>Perlin2D(?range, ?seed)
>```

Here, `range` is an array defining the smallest and largest output values. It defaults to `[0, 1]`. Below is an example of generating a single value at a point `(x, y)`:

```javascript
const perlin = Mathicall.random.Perlin2D([0, 256]); //Seeded automatically
perlin(3.2, 0.1); //25.829
perlin(3.25, 0.15) //27.01 [nearby positions have similar values]
```

You can also generate layered 'fractal' perlin noise as well as a grid of single-layer noise, using the following properties of `perlin`.

##### Fractal value
>```javascript
>.fbm(x, y, octaves, lacunarity, persistence)
>```
###### Output
(**Number**) The sum of several octaves of noise at point (`x`, `y`).
###### Input
(**Number**) `x` | The x-coordinate.<br/>
(**Number**) `y` | The y-coordinate.<br/>
(**Number**) (_optional_) `octaves` | The number of noise layers, known as _octaves_. Defaults to 1.<br/>
(**Number**) (_optional_) `lacunarity` | The increase in noise frequency with each new layer. Defaults to 1.5.<br/>
(**Number**) (_optional_) `persistence` | The strength of each new layer relative to the last. Typically smaller than 1. Defaults to 0.7.
###### Example
```javascript
let noiseValue = perlin.fbm(3.1, 29.67, 3, 1.5, 0.7); //Example return value: 0.151502
```


##### Grid of values
>```javascript
>.grid(xMin, yMin, xCount, yCount, xStep, yStep)
>```
###### Output
(**Float32Array**) An array of noise values, ordered by row.
###### Input
(**Number**) `xMin` | The starting x-coordinate.<br/>
(**Number**) `yMin` | The starting y-coordinate.<br/>
(**Number**) `xCount` | The number of samples along the width of the grid.<br/>
(**Number**) `yCount` | The number of samples along the height of the grid.<br/>
(**Number**) `xStep` | The horizontal distance between samples. Should be considerably smaller than 1.<br/>
(**Number**) `yStep` | The vertical distance between samples. Should be considerably smaller than 1.<br/>
###### Example
See the `perlin2d.html` example in the `examples` directory.


### Hashing
You can also initialise a random mapping, which converts an input to a random number between zero and one; the same input will always return the same output. These are used internally in creating Perlin noise.

>```javascript
>Float1to1(?seed)
>Float2to1(?seed)
>```

###### Example
```javascript
const floatMap = Mathicall.random.Float1to1(10432) //Initialise a generator with seed 10432
floatMap(2.3) //0.985
floatMap(2.31) //0.195
floatMap(2.3) //0.985

const vecMap = Mathicall.random.Float2to1(999)
vecMap([6, 7]) //0.735
vecMap([6.1, 0.6]) //0.10912
vecMap([6, 7]) //0.735
```

## Numerical approximation
Numerical approximations are available in the `numerical` sublibrary. 

>```javascript
>frac(num, ?tolerance)
>```
Approximates `num` as a fraction, to within `tolerance`. The output is an array `[numerator, denominator]`.


>```javascript
>deriv(f, x)
>```
The approximate derivative of function `f` evaluated at `x`. For example:

```javascript
const deriv = Mathicall.numerical.deriv;

function xPlus1Squared(x) {
	return (x + 1) * (x + 1)
}

deriv(xPlus1Squared, 2.5) //6.999...
```

## Statistics
Working on it!