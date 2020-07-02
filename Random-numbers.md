# Random numbers
> The `rand` module provides methods for generating pseudorandom numbers.

#### Contents
[Key information](#key-information)<br/>
[Features](#features)<br/>
[Multiplicative congruential generator](#multiplicative-congruential-generator)<br/>
[Indexed multiplicative congruential generator](#indexed-multiplicative-congruential-generator)<br/>
[Crypto](#crypto)<br/>


## Key information
- These methods are **not cryptographically secure**

## Features
### Multiplicative congruential generator
>```javascript
>.MCG(seed)
>```
###### Output
Type: **Function** | A function that returns a random number when called. Generated numbers are uniformly distributed in the range [0, 1].
###### Input
`seed` | The seed for the MCG. A number from 1 to 214748364.
###### Example
```javascript
let getRandom = rand.MCG(786501);
getRandom(); //A random number
getRandom(); //A different random number
```
###### Unexpected behaviour
Working on it!<br/><br/>


### Indexed multiplicative congruential generator
>```javascript
>.iMCG(seed)
>```
###### Output
Type: **Function** | A function that returns a random number at a specific index in the sequence.
###### Input
`seed` | The seed for the iMCG. A number from 1 to 214748364.
###### Example
```javascript
let getIndexedRandom = rand.iMCG(786501);
getIndexedRandom(12); //The 12th pseudorandom number in the sequence
getIndexedRandom(58091); //The 58091th pseudorandom number in the sequence
getIndexedRandom(12); //The 12th pseudorandom number in the sequence again
getIndexedRandom(); //Error: missing argument
```
###### Unexpected behaviour
Working on it!<br/><br/>


### Crypto
>```javascript
>.cryptoUint32(n)
>```

This is a wrapper for the browser's inbuilt `window.crypto` or `window.msCrypto` function.
###### Output
Type: **Uint32Array** | An array containing `n` random integers.
###### Input
`n` | The number of random integers in the array.
###### Example
```javascript
let randArray = rand.cryptoUint32(4);
//Example output: [190239, 1539581409, 909185981, 4001899432]
```
###### Unexpected behaviour
Working on it!<br/><br/>