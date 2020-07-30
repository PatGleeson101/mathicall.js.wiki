# Noise generation
> The `noise` module provides coherent (smooth) noise generation.

[Key information]: #key-information

#### Contents
[Key information]<br/>
[Perlin noise](#perlin-noise)

## Key information
- Dependencies: `std`, `vec`, `rand`
- Noise output is from 0 to 1.
- 2D Perlin noise is the only noise function currently supported.

## Perlin noise

### 2D Perlin noise
Generating 2D Perlin noise requires an instance of `Perlin2`.
```javascript
const perlin = noise.Perlin2();
```
#### Methods
##### Single octave
>```javascript
>.value(x, y, mode)
>```
###### Output
(_mode_: noise.VAL) (**Number**) The noise value at point (`x`, `y`).<br/>
(_mode_: noise.DER) (**Float64Array**) The gradient at point (`x`, `y`).<br/>
(_mode_: noise.ALL) (**Object**) An object containing both the noise value and gradient at point (`x`, `y`).

- (**Number**) `.val` | The value.
- (**Float64Array**) `.deriv` | The gradient.
###### Input
(**Number**) `x` | The x-coordinate.<br/>
(**Number**) `y` | The y-coordinate.<br/>
(**Number**) `mode` | Determines whether the noie value, gradient, or both are returned.
###### Example
```javascript
let noiseValue = perlin.value(1.5, 1.5, noise.VAL); //Example return value: 0.7899
```
###### Behaviour
See [Key information] for general behaviour.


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
###### Behaviour
See [Key information] for general behaviour.


##### Grid of values
>```javascript
>.grid(xMin, yMin, xCount, yCount, xStep, yStep, amplitude = 1)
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
(**Number**) (_optional_) `amplitude` | The magnitude of the returned values. Defaults to 1.
###### Example
```javascript
let noiseValues = perlin.grid(1.5, 1.5, 100, 100, 0.05, 0.05, 255);
//[103.7, 103.8, 104.0,...] //Result has 100*100 values ranging from 0 to 255
```
###### Behaviour
This method is optimised for generating a grid of 2D Perlin noise, several times faster than calling `.value(x, y)` for each point.<br/>
See [Key information] for general behaviour.


#### Properties
>```javascript
>.dimension
>```
###### Output
(**Number**) 2