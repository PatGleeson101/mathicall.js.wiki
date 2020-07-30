# Vectors
> The `vec` module provides common vector operations.

[Key information]: #key-information
[info]: #key-information

#### Contents
[Key information]

- [Dot product](#dot-product)
- [Cross product](#cross-product)
- [Scaling](#scaling)
- [Addition](#addition)
    - [Two vectors](#two-vectors)
    - [Several vectors](#several-vectors)
- [Subtraction](#subtraction)
- [Magnitude](#magnitude)
    - [Get magnitude](#get-magnitude)
    - [Set magnitude](#set-magnitude)
    - [Normalizing](#normalizing)
- [Angles](#angles)
    - [Between vectors](#between-vectors)
- [Component-wise](#component-wise)
    - [Fractional part](#fractional-part)

## Key information
- Dependencies: `std`
- Vectors:
    - Represented as **Array**s or **TypedArray**s. **TypedArray**s are faster.
    - Example: [13, -12, 17.5].
    - Returned vectors are always **Float64Array**s.
- Dimensions:
    - An _n_-dimensional vector, such as a _2D_ vector or _3D_ vector, has _n_ elements in its array. These are known as _components_.
    - Several functions have specific variants for common dimensions (2D & 3D). These are faster than the nonspecific variant.
- Currently, the original vector is never modified.
- Angles are in radians.

## Functions
### Dot product
>```javascript
>.dot(vec1, vec2)
>```
###### Output
(**Number**) The dot product of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector][info].<br>
###### Variants
`.dot2(vec1, vec2)` | Assumes `vec1` and `vec2` are [2D][info].<br/>
`.dot3(vec1, vec2)` | Assumes `vec1` and `vec2` are [3D][info].
###### Example
```javascript
let product = vec.dot([3, 4], [1.5, 2.5]); //14.5
```
###### Behaviour
See [Key information] for general behaviour.


### Cross product
>```javascript
>.cross3(vec1, vec2)
>```
###### Output
(**Float64Array**) The cross product of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [3D vector][info].
###### Example
```javascript
let product = vec.cross3([12.5, 6, -4], [-1, -1.5, 3]); //[12, -33.5, -12.75]
```
###### Behaviour
See [Key information] for general behaviour.


### Scaling
>```javascript
>.scale(vec, k)
>```
###### Output
(**Float64Array**) `vec` scaled by factor `k`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector][info].<br/>
(**Number**) `k` | The scale factor.
###### Variants
`.scale2(vec, k)` | Assumes `vec` is [2D][info].<br/>
`.scale3(vec, k)` | Assumes `vec` is [3D][info].
###### Example
```javascript
let scaled = vec.scale([6.4, 10, 5, -4], 2.5);
//[16, 25, 12.5, -10]
```
###### Behaviour
See [Key information] for general behaviour.


### Addition
#### Two vectors
>```javascript
>.add(vec1, vec2)
>```
###### Output
(**Float64Array**) The sum of `vec1` and `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector][info].
###### Variants
`.add2(vec1, vec2)` | Assumes `vec1` and `vec2` are [2D][info].<br/>
`.add3(vec1, vec2)` | Assumes `vec1` and `vec2` are [3D][info].
###### Example
```javascript
let result = vec.add([1, 2, 3, 4], [-2, 1, 4, 5.5]);
//[-1, 3, 7, 9.5]
```
###### Behaviour
See [Key information] for general behaviour.


#### Several vectors
>```javascript
>.sum(vec1, vec2, vec3...)
>```
###### Output
(**Float64Array**) The sum of `vec1`, `vec2`, `vec3`...
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2`, `vec3`... | A [vector][info].
###### Variants
`.sum2(vec1, vec2, vec3...)` | Assumes each vector is [2D][info].<br/>
`.sum3(vec1, vec2, vec3...)` | Assumes each vector is [3D][info].
###### Example
```javascript
let resultant = vec.sum([10,2,6,7], [9.5,10.5,2,4], [-8, 12, 3.5, 2]);
//[11.5, 24, 20, 13]
```
###### Behaviour
See [Key information] for general behaviour.


### Subtraction
>```javascript
>.sub(vec1, vec2)
>```
###### Output
(**Float64Array**) `vec1` minus `vec2`.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector][info].
###### Variants
`.sub2(vec1, vec2)` | Assumes `vec1` and `vec2` are [2D][info].<br/>
`.sub3(vec1, vec2)` | Assumes `vec1` and `vec2` are [3D][info].
###### Example
```javascript
let result = vec.sub([2, 3], [1, 7.5]);
//[1, -4.5]
```
###### Behaviour
See [Key information] for general behaviour.


### Magnitude
#### Get magnitude
>```javascript
>.mag(vec)
>```
###### Output
(**Number**) The magnitude of `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector][info].
###### Variants
`.mag2(vec)` | Assumes `vec` is [2D][info].<br/>
`.mag3(vec)` | Assumes `vec` is [3D][info].
###### Example
```javascript
let size = vec.mag([3, 4]); //5
```
###### Behaviour
See [Key information] for general behaviour.


#### Set magnitude
>```javascript
>.scaleTo(vec, m)
>```
###### Output
(**Float64Array**) `vec` scaled to have magnitude `m`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector][info].<br/>
(**Number**) `m` | The new magnitude.
###### Variants
`.scaleTo2(vec, m)` | Assumes `vec` is [2D][info].<br/>
`.scaleTo3(vec, m)` | Assumes `vec` is [3D][info].
###### Example
```javascript
let vecOfLength10 = vec.scaleTo([3, 4], 10);
//[6, 8]
```
###### Behaviour
See [Key information] for general behaviour.


#### Normalizing
>```javascript
>.normalized(vec)
>```
###### Output
(**Float64Array**) `vec` scaled to have magnitude 1.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector][info].
###### Variants
`.normalize2(vec)` | Assumes `vec` is [2D][info].<br/>
`.normalize3(vec)` | Assumes `vec` is [3D][info].
###### Example
```javascript
let unitVec = vec.normalized([3, 4]);
//[0.6, 0.8]
```
###### Behaviour
See [Key information] for general behaviour.


### Angles
#### Between vectors
>```javascript
>.angle(vec1, vec2)
>```
###### Output
(**Number**) The angle between `vec1` and `vec2`, in radians.
###### Input
(**Array**/**TypedArray**) `vec1`, `vec2` | A [vector][info].
###### Variants
`.angle2(vec)` | Assumes `vec1` and `vec2` are [2D][info].<br/>
`.angle3(vec)` | Assumes `vec1` and `vec2` are [3D][info].
###### Example
```javascript
let angle = vec.angle([0, 1], [1, 0]); //1.5707...
```
###### Behaviour
See [Key information] for general behaviour.


### Component-wise
#### Fractional part
>```javascript
>.fract(vec)
>```
###### Output
(**Float64Array**) The fractional part of each component in `vec`.
###### Input
(**Array**/**TypedArray**) `vec` | A [vector][info].
###### Variants
`.fract2(vec)` | Assumes `vec` is [2D][info].<br/>
`.fract3(vec)` | Assumes `vec` is [3D][info].
###### Example
```javascript
let fractionalPart = vec.fract([10.70, 9, -38.012, 73.99]);
//[0.70, 0, -0.012, 0.99]
```
###### Behaviour
See [Key information] for general behaviour.