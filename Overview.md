# Welcome to the MathicallJS wiki!
> MathicallJS is a javascript library designed to provide a **simple API** and **fast performance** for a range of mathematics.

#### Contents
[Getting started](#getting-started)<br/>
[What to expect](#what-to-expect)<br/>
[Features](#features)<br/>
[Licence](#licence)<br/>
[Contributing](#contributing)<br/>
[Examples](#examples)

## Getting started
### Including ```mathicall.js``` (recommended)
The simplest way to get started with MathicallJS is to download ```mathicall.js``` and run it in your html page:
```html
<script src="path/to/mathicall.js"></script>
```
This creates the global `MATHICALL` object from which all modules can be accessed. In keeping with the **simple API** principle, caching frequently-used functions is recommended; the following examples are equivalent but the last is best practice.
```javascript
MATHICALL.std.fract(1.577); //Returns 0.577
```
```javascript
const std = MATHICALL.std;
std.fract(1.577); //Returns 0.577
```
```javascript
const std = MATHICALL.std;
const fract = std.fract;
fract(1.577) //Returns 0.577
```
### Choosing modules (alternative)
Loading the entire MathicallJS library can be avoided by including select modules instead of `mathicall.js`. If a module depends on other MathicallJS modules, the dependencies must be loaded in the same way prior to loading the target module. A list of dependencies can be found on each module's page.

## What to expect
- MathicallJS is heavily array-based. 
- With speed in mind, MathicallJS functions do not validate input or throw errors. Instead, common causes of errors or unexpected behaviour are documented on each module's page.

## Features
[Random noise generation (.noise)](Noise-generation.md)<br/>
[Random number generation (.rand)](Random-numbers.md)<br/>
[Vectors (.vec)](Vectors.md)<br/>
[Color conversion (.color)](Color-conversion.md)<br/>
[Standard module (.std)](Standard-module.md)<br/>
[Hashing (.hash)](Hashing.md)<br/><br/>
For planned features, see [Planned features](Planned-features).

## Licence
MathicallJS is provided under the MIT licence. See [LICENCE](https://github.com/PatGleeson101/MathicallJS/blob/master/LICENSE)
## Contributing
There are no guidelines for contributing at this stage. Make a pull request and we'll go from there!
## Examples
Currently, the only examples available are those provided on each module's page.