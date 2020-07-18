# Vectors
> The `vec` module provides common vector operations.

**This wiki page is out of date. You may need to look inside the `vec.js` file.**
#### Contents
[Key information](#key-information)<br/>
[Features](#features)<br/>
[Dot product](#dot-product)<br/>
[Cross product](#cross-product)<br/>
[Scalar multiplication](#scalar-multiplication)<br/>
[Summation](#summation)<br/>
[Addition](#addition)<br/>
[Subtraction](#subtraction)<br/>
[Magnitude](#magnitude)<br/>
[Angles](#angles)<br/>
[Fractional component](#fractional-component)

## Key information
- Dependencies: `std`
- Vectors are represented as arrays, for example: [13, -12, 17.5]
- Operations never modify the original array(s)
- Angles are in radians
- Most operations come in 2D, 3D and non-dimension-specific variants.<br/>

## Features
### Dot product
>```javascript
>.dot(vec1, vec2)
>```
###### Output
Type: **Number** | The dot product of vectors `vec1` and `vec2`
###### Input
`vec1` | An array of numbers<br>
`vec2` | An array of numbers
###### Variants
`.dot2(vec1, vec2)` | Assumes `vec1` and `vec2` have length 2<br/>
`.dot3(vec1, vec2)` | Assumes `vec1` and `vec2` have length 3
###### Example
```javascript
let product = vec.dot([3, 4], [1.5, 2.5]); //14.5
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Cross product
>```javascript
>.cross3(vec1, vec2)
>```
###### Output
Type: **Array** | The cross product of vectors `vec1` and `vec2`
###### Input
`vec1` | An array of three numbers<br/>
`vec2` | An array of three numbers
###### Example
```javascript
let product = vec.cross3([12.5, 6, -4],[-1, -1.5, 3]); //[12, -33.5, -12.75]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Scalar multiplication
>```javascript
>.smult(vec, k)
>```
###### Output
Type: **Array** | `vec` scaled by factor `k`
###### Input
`vec` | An array of numbers<br>
`k` | A number
###### Variants
`.smult2(vec, k)` | Assumes `vec` has length 2<br/>
`.smult3(vec, k)` | Assumes `vec` has length 3
###### Example
```javascript
let scaled = vec.smult([6.4, 10, 5, -4], 2.5); //[16, 25, 12.5, -10]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Summation
>```javascript
>.sum(vec1, vec2, vec3...)
>```
###### Output
Type: **Array** | The sum of `vec1`, `vec2`, `vec3`...
###### Input
`vec1`, `vec2`, `vec3`... | Each an array of numbers<br>
###### Variants
`.sum2(vec1, vec2, vec3...)` | Assumes each vector has length 2<br/>
`.sum3(vec1, vec2, vec3...)` | Assumes each vector has length 3<br/>
###### Example
```javascript
let resultant = vec.sum([10,2,6,7], [9.5,10.5,2,4], [-8, 12, 3.5, 2]);
//[11.5, 24, 20, 13]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Addition
>```javascript
>.add(vec1, vec2)
>```
###### Output
Type: **Array** | The sum of `vec1` and `vec2`
###### Input
`vec1` | An array of numbers<br>
`vec2` | An array of numbers
###### Variants
`.add2(vec1, vec2)` | Assumes each vector has length 2<br/>
`.add3(vec1, vec2)` | Assumes each vector has length 3<br/>
###### Example
```javascript
let result = vec.add([1, 2, 3, 4], [-2, 1, 4, 5.5]); //[-1, 3, 7, 9.5]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Subtraction
>```javascript
>.sub(vec1, vec2)
>```
###### Output
Type: **Array** | `vec1` minus `vec2`
###### Input
`vec1` | An array of numbers<br>
`vec2` | An array of numbers
###### Variants
`.sub2(vec1, vec2)` | Assumes each vector has length 2<br/>
`.sub3(vec1, vec2)` | Assumes each vector has length 3<br/>
###### Example
```javascript
let result = vec.sub([2, 3], [1, 7.5]); //[1, -4.5]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Magnitude
>```javascript
>.mag(vec)
>```
###### Output
Type: **Number** | The magnitude of `vec`
###### Input
`vec` | An array of numbers<br>
###### Variants
`.mag2(vec)` | Assumes `vec` has length 2<br/>
`.mag3(vec)` | Assumes `vec` has length 3<br/>
###### Example
```javascript
let size = vec.mag([3, 4]); //5
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


>```javascript
>.toMag(vec, m)
>```
###### Output
Type: **Array** | `vec` scaled to have magnitude `m`
###### Input
`vec` | An array of numbers<br>
`m` | The desired magnitude
###### Variants
`.toMag2(vec, m)` | Assumes `vec` has length 2<br/>
`.toMag3(vec, m)` | Assumes `vec` has length 3<br/>
###### Example
```javascript
let vecOfLength10 = vec.toMag([3, 4], 10); //[6, 8]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


>```javascript
>.normalized(vec)
>```
###### Output
Type: **Array** | `vec` scaled to have magnitude 1.
###### Input
`vec` | An array of numbers<br>
###### Example
```javascript
let unitVector = vec.normalized([3, 4]); //[0.6, 0.8]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Angles
>```javascript
>.innerAngle(vec1, vec2)
>```
###### Output
Type: **Number** | The angle in radians between `vec1` and `vec2`
###### Input
`vec1` | An array of numbers<br>
`vec2` | An array of numbers
###### Example
```javascript
let angle = vec.innerAngle([0, 1], [1, 0]); //1.5707...
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>

### Fractional component
>```javascript
>.fract(vec)
>```
###### Output
Type: **Array** | A new vector containing just the fractional part of each component of `vec`
###### Input
`vec` | An array of numbers<br>
###### Variants
`.fract2(vec)` | Assumes `vec` has length 2<br/>
`.fract3(vec)` | Assumes `vec` has length 3<br/>
###### Example
```javascript
let fractionalPart = vec.fract([10.70, 9, -38.012, 73.99]);
//[0.70, 0, -0.012, 0.99]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>