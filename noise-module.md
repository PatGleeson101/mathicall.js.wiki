## Noise generation
The MathicallJS noise module provides Perlin noise and Worley noise as its two 'coherent' noise functions, which produce smooth random values in the range [0, 1].

## Perlin Noise
There are currently two implementations of Perlin noise: Perlin2(), for 2D, and Perlin() for any dimension of noise.
### Perlin2
An instance of Perlin2 noise must first be initialised:
```javascript
const perlin = MATHICALL.noise.Perlin2();
```
### .value(x, y)
.value returns the noise value at specified coordinates x and y.
```javascript
perlin.value(1.5, 1.5); //Example return value: 0.7899
```
### .grid(xMin, yMin, xCount, yCount, xStep, yStep, amplitude = 1)
.grid is an optimised method for efficiently generating a rectangular grid of 2D Perlin noise. This is approximately 5x faster than calling .value for each point in a grid. .grid Returns a Float32Array of noise values ordered by row.\
Parameters:\
xMin: the starting x-coordinate\
yMin: the starting y-coordinate\
xCount: the number of points sampled horizontally\
yCount: the number of points sampled vertically\
xStep: the horizontal distance between samples\
yStep: the vertical distance between samples\
amplitude (optional): the magnitude of the returned values. Defaults to 1.\
```javascript
perlin.grid(1.5, 1.5, 100, 100, 0.05, 0.05, 255);
//Output: [0.0111, 0.01300, 0.01500...]
```