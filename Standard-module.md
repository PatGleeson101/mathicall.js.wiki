# Standard module
> The `std` module provides basic maths functions.

[Key information]: #key-information

#### Contents
[Key information]

- [Min](#min)
- [Max](#max)
- [Lerp](#lerp)
- [Mod](#mod)
- [Fract](#fract)

## Key information
- No dependencies
- Behaviour is undefined for non-**Number** inputs

## Functions
### Min
>```javascript
>.min(x, y)
>```
###### Output
(**Number**) The lower value of `x` and `y`.
###### Input
(**Number**) `x`, `y` | A number.
###### Example
```javascript
let smallest = std.min(-1, 3.5); //-1
```
###### Behaviour
Faster than the inbuilt `Math.min()`.<br/>
See [Key information] for general behaviour.


### Max
>```javascript
>.max(x, y)
>```
###### Output
(**Number**) The higher value of `x` and `y`.
###### Input
(**Number**) `x`, `y` | A number.
###### Example
```javascript
let biggest = std.max(-1, 3.5); //3.5
```
###### Behaviour
Faster than the inbuilt `Math.max()`.<br/>
See [Key information] for general behaviour.


### Lerp
>```javascript
>.lerp(x, y, r)
>```
###### Output
(**Number**) A value linearly interpolated between `x` and `y` by ratio `r`.
###### Input
(**Number**) `x` | The start value.<br/>
(**Number**) `y` | The end value.<br/>
(**Number**) `r` | The ratio by which to interpolate.
###### Example
```javascript
let partway = std.lerp(7, 9, 0.2); //7.4
```
###### Behaviour
See [Key information] for general behaviour.


### Mod
>```javascript
>.mod(x, m)
>```
###### Output
(**Number**) The difference between `x` and the largest multiple of `m` smaller than `x`.
###### Input
(**Number**) `x` | A number.<br/>
(**Number**) `m` | The modulus.
###### Example
```javascript
let remainder = std.mod(33, 7); //5
```
###### Behaviour
See [Key information] for general behaviour.


### Fract
>```javascript
>.fract(x)
>```
###### Output
(**Number**) The fractional part of `x`.
###### Input
(**Number**) `x` | A number.
###### Example
```javascript
let frationalPart = std.fract(3.041); //0.041
let otherFractionalPart = std.fract(-7.3); //-0.3
```
###### Behaviour
See [Key information] for general behaviour.