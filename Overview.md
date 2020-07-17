# Welcome to the MathicallJS wiki!
> MathicallJS is a javascript maths library designed to provide a **simple API** and **fast performance**.

#### Contents
[Getting started](#getting-started)<br/>
[Key information](#key-information)<br/>
[Features](#features)<br/>
[Licence](#licence)<br/>
[Contributing](#contributing)<br/>
[Examples](#examples)

## Getting started

### Including `mathicall.js` (recommended)
The simplest way to get started with MathicallJS is to download ```mathicall.js``` and run it in your html page:
```html
<script src="path/to/mathicall.js"></script>
```
This creates the global `MATHICALL` object from which all modules can be accessed. Below are three examples of using a function from the `std` module. The second and third examples are recommended if you are using these functions frequently.
```javascript
MATHICALL.std.fract(1.577); //0.577
```
```javascript
const std = MATHICALL.std;
std.fract(1.577); //0.577
```
```javascript
const std = MATHICALL.std;
const fract = std.fract;
fract(1.577) //0.577
```

### Choosing modules (alternative)
Loading the entire MathicallJS library can be avoided by including only select modules. These can be loaded in the same way as [loading `mathicall.js`](#including-`mathicall.js`-(recommended)). If a module is dependent upon other MathicallJS modules, these modules must be loaded first in the same way. A module's dependencies can be found on its wiki page, or at the top of its `.js` file.

## Key information
- MathicallJS is heavily array-based. 
- With speed in mind, MathicallJS functions do not validate input or throw errors. Instead, common causes of errors or unexpected behaviour are documented on each module's page. This is still a work in progress.
- In cases involving arrays, most functions return new arrays.

## Features
[Random noise generation (.noise)](Noise-generation.md)<br/>
[Random number generation (.rand)](Random-numbers.md)<br/>
[Vectors (.vec)](Vectors.md)<br/>
[Matrices (.mat)](Matrices.md)<br/>
[Array and set operations (.set)](Sets-and-arrays.md)<br/>
[Integer functions (.int)](Integer-functions.md)<br/>
[Standard module (.std)](Standard-module.md)<br/><br/>
For planned features, see [Planned features](Planned-features.md).

## License
MathicallJS is provided under the MIT license. See [LICENSE](https://github.com/PatGleeson101/MathicallJS/blob/master/LICENSE)
## Contributing
There are no guidelines for contributing at this stage. Make a pull request and we'll go from there!
## Examples
Currently, the only examples available are those provided on each module's wiki page.