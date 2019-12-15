## Randomness (randash)
MathicallJS's randash module allows pseudorandom number generation. **These algorithms are not cryptographically secure**. Pseudorandom numbers are designed to appear random, while being producible computationally. They are reproducible if the same seed is given.

### Multiplicative congruential generator - MCG(_seed_)
MCG(_seed_) returns a pseudorandom number generator, seeded with _seed_, an integer from 1 to 214748364. Seeding with 0 will result in a sequence of all 0s. Each call of the returned function gives the next number in the pseudorandom number sequence. These random numbers are uniform (i.e each is equally likely) and in the range 0 - 1.

Usage
```javascript
const getRandom = randash.MCG(786501);
getRandom(); //A random number
getRandom(); //A different random number
```

### _Indexed_ multiplicative congruential generator - iMCG(_seed_)
iMCG(_seed_) returns a pseudorandom number generator similar to that returned by MCG(_seed_), seeded with an integer from 1 to 214748364. Unlike MCG, the function returned by iMCG gives a specific number from the random sequence, identified by an _index_. This is useful for situations in which the same random number must be produced repeatedly in the same context.

Usage
```javascript
const getIndexedRandom = randash.iMCG(786501);
getIndexedRandom(12); //The 12th pseudorandom number in the sequence
getIndexedRandom(58091); //The 58091th pseudorandom number in the sequence
getIndexedRandom(12); //The 12th pseudorandom number in the sequence again
getIndexedRandom(); //Error: missing argument
```

### _2D_ indexed multiplicative congruential generator - iMCG2D(_seed_)
iMCG2D(_seed_) functions identically to iMCG(_seed_), however the returned function takes two integer arguments instead of one. This is useful for generating reproducible random numbers over a 2D grid. 

Usage
```javascript
const get2DIndexedRandom = randash.iMCG2D(786501);
get2DIndexedRandom(1, 3); //The random number assigned to coordinate (1, 3)
get2DIndexedRandom(58091, 999); //The random number assigned to coordinate (58091, 999)
get2DIndexedRandom(3, 1); //The random number assigned to coordinate (3, 1). Different to (1, 3)
get2DIndexedRandom(4); //Error: missing argument
```