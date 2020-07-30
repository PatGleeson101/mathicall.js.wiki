# Random numbers
> The `rand` module provides methods for generating pseudorandom numbers.

[Key information]: #key-information

#### Contents
[Key information]<br/>
[Generating random numbers](#generating-random-numbers)

- [Seeded](#seeded)
- [Indexed](#indexed)
- [Cryptographic](#cryptographic)

[Random hashing](#random-hashing)

- [Float to float](#float-to-float)
- [2D vector to float](#2d-vector-to-float)


## Key information
- Dependencies: `std`
- These methods are **not cryptographically secure** unless otherwise specified.

## Generating random numbers
#### Seeded
A seeded multiplicative congruential generator.
>```javascript
>.MCG(seed)
>```
###### Output
(**Function**) A function that returns a uniformly-distributed random number from 0 to 1 when called.
###### Input
(**Number**) `seed` | The seed for the MCG. A number from 1 to 214748364.
###### Example
```javascript
let getRandom = rand.MCG(786501);
getRandom(); //A random number
getRandom(); //A different random number
```
###### Behaviour
See [Key information] for general behaviour.


#### Indexed
An _indexed_ seeded multiplicative congruential generator.
>```javascript
>.iMCG(seed)
>```
###### Output
(**Function**) A function that returns the value at a specific index in a pseudorandom sequence when called.
###### Input
(**Number**) `seed` | The seed for the iMCG. A number from 1 to 214748364.
###### Example
```javascript
let getIndexedRandom = rand.iMCG(786501);
getIndexedRandom(12); //The 12th pseudorandom number in the sequence
getIndexedRandom(58091); //The 58091th pseudorandom number in the sequence
getIndexedRandom(12); //The 12th pseudorandom number in the sequence again
```
###### Behaviour
See [Key information] for general behaviour.


#### Cryptographic
This is a wrapper for the browser's inbuilt `window.crypto` or `window.msCrypto` function.
>```javascript
>.cryptoUint32(n)
>```
###### Output
(**Uint32Array**) A **Uint32Array** containing `n` random unsigned integers.
###### Input
(**Number**) `n` | The number of random integers in the output array.
###### Example
```javascript
let randArray = rand.cryptoUint32(4);
//Example output: [190239, 1539581409, 909185981, 4001899432]
```
###### Behaviour
See [Key information] for general behaviour.


## Random hashing
#### Float to float
Used internally in the [Noise](Noise-generation) module.
>```javascript
>.floatfloat(x)
>```
###### Output
(**Number**) A randomly-distributed fraction from 0 to 1, determined by the input value.
###### Input
(**Number**) `x` | A number.
###### Example
```javascript
let hashed = rand.floatfloat(19.5); //0.24277585432266022
```
###### Behaviour
The same input value always returns the same output value.<br/>
See [Key information] for general behaviour.


#### 2D vector to float
Used internally in the [Noise](Noise-generation) module.
>```javascript
>.vec2float(vec2)
>```
###### Output
(**Number**) A randomly-distributed fraction from 0 to 1, determined by the input vector.
###### Input
(**Array**/**TypedArray**) `vec2` | A [2D vector](Vectors#key-information).
###### Example
```javascript
let float = rand.vec2float([9, 1.1]); //0.39511477563246444
```
###### Behaviour
The same input vector always returns the same output value.<br/>
See [Key information] for general behaviour.