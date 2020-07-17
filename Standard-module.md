# Standard module
> The `std` module provides basic maths functions.

#### Contents
[Key information](#key-information)<br/>
[Functions](#functions)<br/>
[Min](#min)<br/>
[Max](#max)<br/>
[Lerp](#lerp)<br/>
[Mod](#mod)<br/>
[Fract](#fract)<br/>

## Key information
- No dependencies
- Behaviour is undefined for non-numeric inputs

## Functions
### Min
>```javascript
>.min(x, y)
>```

This is faster than the inbuilt Math.min() function.
###### Output
(**Number**) | The lower value of `x` and `y`
###### Input
(**Number**) `x` | A number<br>
(**Number**) `y` | A number<br>

###### Example
```javascript
let smallest = std.min(-1, 3.5); //-1
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Max
>```javascript
>.max(x, y)
>```

This is faster than the inbuilt Math.max() function.
###### Output
(**Number**) | The higher value of `x` and `y`
###### Input
(**Number**) `x` | A number<br>
(**Number**) `y` | A number<br>

###### Example
```javascript
let biggest = std.max(-1, 3.5); //3.5
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Lerp
>```javascript
>.lerp(x, y, r)
>```
###### Output
(**Number**) | A value linearly interpolated between `x` and `y` by ratio `r`.
###### Input
(**Number**) `x` | A number<br>
(**Number**) `y` | A number<br>
`r` | **Number** | The ratio by which to interpolate<br/>

###### Example
```javascript
let partway = std.lerp(7, 9, 0.2); //7.4
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Mod
>```javascript
>.mod(x, m)
>```
###### Output
(**Number**) | The difference between `x` and the largest multiple of `m` smaller than `x`.
###### Input
(**Number**) `x` | A number<br/>
(**Number**) `m` | The modulus<br/>

###### Example
```javascript
let remainder = std.mod(33, 7); //5
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Fract
>```javascript
>.fract(x)
>```
###### Output
(**Number**) | The fractional part of `x`.
###### Input
(**Number**) `x` | A number.<br/>

###### Example
```javascript
let frationalPart = std.fract(3.041); //0.041
let otherFractionalPart = std.fract(-7.3); //-0.3
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>