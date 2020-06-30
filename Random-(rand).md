## Randomness (rand)
The MathicallJS rand module allows pseudorandom number generation. **These algorithms are not cryptographically secure**. Pseudorandom numbers are designed to appear random, while being reproducible computationally if the same seed is given.
You can view the WIP page to see future additions.

### Multiplicative congruential generator - MCG(_seed_)
MCG(_seed_) returns a pseudorandom number generator, seeded with _seed_, an integer from 1 to 214748364. Each call of the returned function gives the next number in the pseudorandom number sequence. The output is uniformly distributed in the range [0, 1].

Usage
```javascript
const getRandom = MATHICALL.rand.MCG(786501);
getRandom(); //A random number
getRandom(); //A different random number
```

### _Indexed_ multiplicative congruential generator - iMCG(_seed_)
iMCG(_seed_) returns a pseudorandom number generator similar to that returned by MCG(_seed_), seeded with an integer from 1 to 214748364. Unlike MCG, the function returned by iMCG gives a specific number from the random sequence, identified by an _index_. This is useful for situations in which the same random number must be produced repeatedly in the same context.

Usage
```javascript
const getIndexedRandom = rand.iMCG(786501);
getIndexedRandom(12); //The 12th pseudorandom number in the sequence
getIndexedRandom(58091); //The 58091th pseudorandom number in the sequence
getIndexedRandom(12); //The 12th pseudorandom number in the sequence again
getIndexedRandom(); //Error: missing argument
```

### Inbuilt crypto functions - cryptoUint32
cryptoUint32(_n_) returns a Uint32Array containing n integers from the platform's inbuilt cryptographic random number generator - window.crypto or window.msCrypto, depending on platform. 

Usage
```javascript
console.log(rand.cryptoUint32(4));
//[190239, 1539581409, 909185981, 4001899432] //Example output
```
