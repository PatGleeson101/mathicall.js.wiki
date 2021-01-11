# Getting started with MathicallJS
> MathicallJS is a javascript library that unites different areas of mathematics under a single fast API.

[README]: https://github.com/patgleeson101/mathicall.js/blob/master/README.md

**If you haven't done so already, read the [README] for important information about how to access MathicallJS**. The [README] also contains useful background information, including the purpose of the project.

#### Contents
[Fundamentals](#fundamentals)<br/>
[Contributing](#contributing)<br/>
[Examples](#examples)<br/>

## Fundamentals
A major aim of MathicallJS is that lots of fast mathematics can be accessible with just a few key concepts.

#### Data
Maths is full of different _things_: integers, vectors, complex numbers, matrices, sets, arrays, and so on. MathicallJS represents these using _numeric_ data - values of type **Number** (except _Infinity_ or _NaN_), either on their own, in an **Array** or **TypedArray**, or in the occasional array of arrays. This is perfect for being fast and flexible, as it avoids the excess memory and restricted behaviour of class instances and allows users (and MathicallJS) to take advantage of the speed of Javascript's inbuilt **Arrays**/**TypedArrays**. 

For example, the literal `[0, 2]` can be used as a vector, complex number, array or flattened matrix. Flattened matrices are an example of general _flattened_ data, in which a single array is used to store multidimensional data. This is faster than _nested_ data, which uses arrays of arrays, and is why the nested matrix `[ [2, 3], [6, 1] ]` needs to be flattened to `[2, 3, 6, 1]` with the additional properties `.rows = 2` and `.cols = 2`.


#### Function-oriented
MathicallJS is _function-oriented_; you can expect to see `myFunc(myArray)` instead of `myArray.myFunc()`. This is partly for simplicity, so that the entire library follows the same convention, but primarily for flexibility, to allow MathicallJS to work with pure **Number** and **Array** data without being restricted to MathicallJS-specific classes. 

MathicallJS functions often have optimised versions for common data sizes. For example, the dot product has optimised versions (`dot2`, `dot3` & `dot4`) for 2D, 3D and 4D vectors, respectively. 


#### Library structure
The MathicallJS library divides its functions into _sublibraries_ according to mathematical field and how they interpret array data. Each sublibrary can also have its own sublibraries, grouped by similar criteria. For example, the `complex` sublibrary interprets arrays as complex numbers, and is split into the `polar` and `rect` subsublibraries depending on whether these should be interpreted in polar or rectangular form. Each sublibrary is accessed as a property of the previous - for example, `complex.rect.add([2, 3], [4, 5]) //[6, 8]`. This is called the _sublibrary chain_. 

The sublibrary chain is great for organisation, especially when it makes sense for functions to have the same name in different contexts. For example, `standard.min(a, b)` returns the minimum of two numbers, while `array.min(arr)` returns the minimum of an array. As the sublibrary chain is wordy, _caching_ a function is recommended to make it easier to use throughout a program.
```javascript
//Assuming library loaded under the 'Mathicall' namespace
//Cache desired functions
const dot = Mathicall.vector.rect.dot;
const smult = Mathicall.vector.rect.smult;

//Use function
let myNum = dot([2, 3], [-0.5, 0.1]); //-0.7
let myVec = [4, 5];

let newVec = smult(myVec, myNum); //[-2.8, -3.5]
``` 
 
A more detailed description of the library structure, intended for developers, will be available in the upcoming _Developer guide_.

#### Debugging
**Debugging hasn't been fully implemented yet, but here's how it will work:**

As a general rule of programming, providing debug information is highly useful but difficult when speed is required. To provide the benefits of errors and warnings during development without damaging the performance of working code, MathicallJS separates debugging into `debug` mode, which fits into the sublibrary chain - simply insert `.debug` immediately before the desired function. For example, `vector.rect.dot([2, 2], [3, 3])` becomes `vector.rect.debug.dot([2, 2], [3, 3])`. 

Debug mode still calls the exact same function - it just performs additional checks before and afterwards for problems with the input and output, and throws an error or warning if needed.

When outside debug mode, MathicallJS functions assume they are being used correctly - this helps them run faster. If incorrect input is given, the function's behaviour is called _undefined_, meaning that we don't know what will happen - it might throw an error, break silently, or even work fine. **Debug** mode makes sure that incorrect input is handled properly.

Problematic input may be of the wrong type (**String**, **Object**, etc. instead of **Number**, **Array** or **TypedArray**), or ignore function-specific requirements like being positive, an integer, etc.


#### Common optional parameters
MathicallJS tries to be minimal with the parameters that functions require - anything not needed to produce a correct result will be taken care of automatically. However, providing a bit of extra information about the input or desired output can speed up computation, reduce memory usage and help MathicallJS integrate better into an existing environment. Here are some common optional parameters:

- `target` | Since creating new arrays is expensive, you can often pass functions an existing array where the output will be stored. This is especially useful if you would like to overwrite an input array with the output, or in for-loops where a single output array can be defined beforehand and then reused in every iteration.

- `sorted` | Computations on larger arrays can be much, _much_ faster if we know that the array is sorted. Passing `sorted=true` into a function lets MathicallJS make use of this knowledge. It doesn't matter whether the input is ascending or descending.

In future, you may also see the `outType` parameter. This will be for cases where no `target` is provided, but the output is desired in a specific array type other than the default. The default output array type is currently `Float64Array`.


## Contributing
If you're interested in contributing to MathicallJS, read [CONTRIBUTING](https://github.com/patgleeson101/mathicall.js/blob/master/.github/CONTRIBUTING.md).

## Examples
Very simple examples are available in the [API documentation](API-documentation).