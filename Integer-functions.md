# Integer functions
> The `int` module provides integer maths functions.

[Key information]: #key-information

#### Contents
[Key information]<br/>

- [Factorial](#factorial)
- [n choose r](#n-choose-r)
- [n permute r](#n-permute-r)
- [Greatest common divisor](#greatest-common-divisor)
- [Lowest common multiple](#lowest-common-multiple)
- [Integer pairing](#integer-pairing)
- [Modular exponentiation](#modular-exponentiation)

## Key information
- Dependencies: `std`
- Behaviour is undefined for _non-integer_ or _non-**Number**_ inputs.
- Output values larger than `Number.MAX_SAFE_INTEGER` are approximate.
- Results exceeding `Number.MAX_VALUE` return `Number.MAX_VALUE`.

## Functions

### Factorial
>```javascript
>.factorial(n)
>```
###### Output
(**Number**) `n` factorial, often denoted `n!`.
###### Input
(**Number**) `n` | A non-negative integer.
###### Example
```javascript
let result = int.factorial(4); //24
```
###### Behaviour
Negative input will return `undefined`.<br/>
See [Key information] for general behaviour.


### n choose r
>```javascript
>.choose(n, r)
>```
###### Output
(**Number**) The possible number of _unordered_ combinations of `r` items from a group of `n` items.
###### Input
(**Number**) `n` | The total number of items.<br/>
(**Number**) `r` | The selected number of items.
###### Example
```javascript
let result = int.choose(10, 2); //45
```
###### Behaviour
Returns `0` if `n` < `0`, `r` < `0` or `r` > `n`.<br/>
See [Key information] for general behaviour.


### n permute r
>```javascript
>.permute(n, r)
>```
###### Output
(**Number**) The possible number of _ordered_ permutations of `r` items from a group of `n` items.
###### Input
(**Number**) `n` | The total number of items.<br>
(**Number**) `r` | The selected number of items.
###### Example
```javascript
let result = int.permute(12, 4); //11880
```
###### Behaviour
See [Key information] for general behaviour.


### Greatest common divisor
>```javascript
>.gcd(a, b)
>```
###### Output
(**Number**) The greatest common divisor of `a` and `b`.
###### Input
(**Number**) `a`, `b` | An integer.
###### Example
```javascript
let common = int.gcd(63, 14); //7
```
###### Behaviour
`gcd(0, 0)` returns `0`.<br/>
Otherwise, the returned value is always positive, even for negative input.<br/>
See [Key information] for general behaviour.


### Lowest common multiple
>```javascript
>.lcm(a, b)
>```
###### Output
(**Number**) The lowest common multiple of `a` and `b`.
###### Input
(**Number**) `a`, `b` | An integer.
###### Example
```javascript
let multiple = int.lcm(24, 10); //120
```
###### Behaviour
The returned value is always non-negative.<br/>
See [Key information] for general behaviour.


### Integer pairing
#### Signed
>```javascript
>.pair(a, b)
>```
###### Output
(**Number**) A single integer unique to the ordered pair (`a`, `b`).
###### Input
(**Number**) `a`, `b` | An integer.
###### Example
```javascript
let hash = int.pair(-16, 51); //10435
```
###### Behaviour
The returned value may be positive, negative or 0.<br/>
See [Key information] for general behaviour.


#### Unsigned
>```javascript
>.upair(a, b)
>```
###### Output
(**Number**) A single non-negative integer unique to the ordered pair (`a`, `b`).
###### Input
(**Number**) `a`, `b` | A non-negative integer.
###### Example
```javascript
let uhash = int.upair(11, 15); //236
```
###### Behaviour
All inputs are converted to non-negative values.<br/>
See [Key information] for general behaviour.


### Modular exponentiation
>```javascript
>.mpow(base, exp, m)
>```
###### Output
(**Number**) The remainder when `base` to the power of `exp` is divided by `m`.
###### Input
(**Number**) `base` | The base.<br>
(**Number**) `exp` | The exponent.<br>
(**Number**) `m` | The _modulus_.
###### Example
```javascript
let remainder = int.mpow(168, 51, 17); //9
```
###### Behaviour
See [Key information] for general behaviour.