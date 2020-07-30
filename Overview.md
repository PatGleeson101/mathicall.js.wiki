# Welcome to the MathicallJS wiki!
> MathicallJS is a javascript maths library designed to provide a **simple API** and **fast performance**.

[LICENSE]: https://github.com/PatGleeson101/MathicallJS/blob/master/LICENSE

#### Contents
[Getting started](#getting-started)<br/>
[Key information](#key-information)<br/>
[Features](#features)<br/>
[License](#license)<br/>
[Contributing](#contributing)<br/>
[Examples](#examples)

## Getting started

### Including `mathicall.js` (recommended)
The simplest way to get started with MathicallJS is to download `mathicall.js` and run it in your html page:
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

### Selecting modules (alternative)
Including the entire MathicallJS library can be avoided by loading only select modules:
```html
<script src="path/to/selectedmodule.js"></script>
```
If a module depends on other MathicallJS modules, these must be loaded first. Dependencies can be found under _Key information_ on a module's wiki page, or at the top of its `.js` file.<br/>

This method **does not** create a global `MATHICALL` object. Instead, loaded modules are available globally:
```javascript
std.fract(1.577); //0.577
```

## Key information
- MathicallJS is based heavily on **Array**s and **TypedArray**s.
    - Includes vectors and matrices.
    - Original arrays are never modified, unless specified by the user.
- Errors and debugging:
    - Each function's known behaviour is documented in its wiki section.
    - Currently, MathicallJS does not throw custom errors or warnings, or validate input. An implementation of these debug features that maintains speed is in development.
    - Currently, invalid input that does not cause an error may return unexpected results. 

## Features
- [Random noise generation](Noise-generation)
- [Random number generation](Random-numbers)
- [Vectors](Vectors)
- [Matrices](Matrices)
- [Array and set operations](Sets-and-arrays)
- [Integer functions](Integer-functions)
- [Standard module](Standard-module)

For planned features, see [Planned features](Planned-features).

## License
MathicallJS is provided under the MIT license (See [LICENSE]).

## Contributing
There are no guidelines for contributing at this stage. Make a pull request and we'll go from there!

## Examples
Basic examples are available on each module's wiki page.