# Random numbers
> The `rand` module provides methods for generating pseudorandom numbers.

#### Contents
[Key information](#key-information)<br/>
[Multiplicative congruential generator](#multiplicative-congruential-generator)<br/>
[Indexed multiplicative congruential generator](#indexed-multiplicative-congruential-generator)<br/>
[Crypto](#crypto)<br/>
[Float to Float](#float-to-float)<br/>
[Vec2 to Float](#vec2-to-float)<br/>


## Key information
- Dependencies: `std`
- These methods are **not cryptographically secure**

## Features
### Multiplicative congruential generator
>```javascript
>.MCG(seed)
>```
###### Output
(**Function**) | A function that returns a random number when called. Generated numbers are uniformly distributed in the range [0, 1].
###### Input
(**Number**) `seed` | The seed for the MCG. A number from 1 to 214748364.
###### Example
```javascript
let getRandom = rand.MCG(786501);
getRandom(); //A random number
getRandom(); //A different random number
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Indexed multiplicative congruential generator
>```javascript
>.iMCG(seed)
>```
###### Output
(**Function**) | A function that returns a random number at a specific index in the sequence.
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
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Crypto
>```javascript
>.cryptoUint32(n)
>```

This is a wrapper for the browser's inbuilt `window.crypto` or `window.msCrypto` function.
###### Output
(**Uint32Array**) | An array containing `n` random unsigned integers.
###### Input
(**Number**) `n` | The number of random integers in the output array.
###### Example
```javascript
let randArray = rand.cryptoUint32(4);
//Example output: [190239, 1539581409, 909185981, 4001899432]
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Float to float
>```javascript
>.fromFloat(x)
>```

This function primarily exists for internal use in the [Noise](Noise-generation.md) module.
###### Output
(**Number**) | A random number from 0 to 1, based on the input number.
###### Input
(**Number**) `x` | A number.
###### Example
```javascript
let hashed = rand.fromFloat(19.5); //0.24277585432266022
```
###### Behaviour
The same input number always returns the same output value.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Float to float
>```javascript
>.fromVec2(vec2)
>```

This function primarily exists for internal use in the [Noise](Noise-generation.md) module.
###### Output
(**Number**) | A random number from 0 to 1, based on the input vector.
###### Input
(**Array**) `vec2` | A two-dimensional vector.
###### Example
```javascript
let hashed = rand.fromVec2([9, 1.1]); //0.39511477563246444
```
###### Behaviour
The same input vector always returns the same output value.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>