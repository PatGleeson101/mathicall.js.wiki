# Noise generation
> The `noise` module provides coherent (smooth) noise generation.

**This module page is a work-in-progress**
#### Contents
[Key information](#key-information)<br/>
[Perlin noise](#perlin-noise)<br/>

## Key information
- Dependencies: `std`, `vec`, `rand`
- Noise functions output in the range [0, 1].
- 2D Perlin noise is the only noise function currently supported.

## Perlin noise

### 2D Perlin noise
2D Perlin noise can be generated using an instance of `Perlin2`.
```javascript
const perlin = noise.Perlin2();
```

#### Methods
>```javascript
>.value(x, y)
>```
###### Output
Type: **Number** | The noise value at specified coordinates (`x`, `y`)
###### Input
`x` | The desired x-coordinate<br/>
`y` | The desired y-coordinate
###### Example
```javascript
let noiseValue = perlin.value(1.5, 1.5); //Example return value: 0.7899
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


>```javascript
>.grid(xMin, yMin, xCount, yCount, xStep, yStep, amplitude = 1)
>```

This method is optimised for generating a grid of 2D Perlin noise, several times faster than calling `.value(x, y)` for each point.
###### Output
Type: **Float32Array** | An array of noise values ordered by row.
###### Input
`xMin` | The starting x-coordinate<br/>
`yMin` | The starting y-coordinate<br/>
`xCount` | The number of samples along the width of the grid<br/>
`yCount` | The number of samples along the height of the grid<br/>
`xStep` | The horizontal distance between samples. Should be considerably smaller than 1.<br/>
`yStep` | The vertical distance between samples. Should be considerably smaller than 1.<br/>
`amplitude` | (optional) The magnitude of the returned values. Defaults to 1.<br/>
###### Example
```javascript
let noiseValues = perlin.grid(1.5, 1.5, 100, 100, 0.05, 0.05, 255);
//[103.7, 103.8, 104.0,...] //Result has 10000 values ranging from 0 to 255
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


#### Properties
>```javascript
>.dimension
>```
###### Output
(**Number**) 2