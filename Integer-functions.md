# Integer functions
> The `int` module provides integer maths functions.

#### Contents
[Key information](#key-information)<br/>
[Functions](#functions)<br/>
[Factorial](#factorial)<br/>
[n choose r](#n-choose-r)<br/>
[n permute r](#n-permute-r)<br/>
[Greatest common divisor](#greatest-common-divisor)<br/>
[Lowest common multiple](#lowest-common-multiple)<br/>
[Integer pairing](#integer-pairing)<br/>
[Modular exponentiation](#modular-exponentiation)<br/>

## Key information
- Dependencies: `std`
- Behaviour is undefined for _non-integer_ or _non-**Number**_ inputs.
- Output values larger than `Number.MAX_SAFE_INTEGER` are approximate.
- Results exceeding `Number.MAX_VALUE` return `Number.MAX_VALUE`.<br/>

## Functions

### Factorial
>```javascript
>.factorial(n)
>```
###### Output
(**Number**) `n` factorial, often denoted `n!`
###### Input
(**Number**) `n` | An integer.<br>
###### Example
```javascript
let result = int.factorial(4); //24
```
###### Behaviour
Negative input will return `undefined`<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


### n choose r
>```javascript
>.choose(n, r)
>```
###### Output
(**Number**) The number of _unordered_ combinations of `r` items which can be chosen from a group of `n` items.
###### Input
(**Number**) `n` | An integer.<br>
(**Number**) `r` | An integer.<br>
###### Example
```javascript
let result = int.choose(10, 2); //45
```
###### Behaviour
Cases where `n` < `0`, `r` < `0` or `r` > `n` return 0.
See [Key information](#key-information) for general behaviour.
<br/><br/>


### n permute r
>```javascript
>.permute(n, r)
>```
###### Output
(**Number**) The number of _ordered_ permutations of `r` items which can be chosen from a group of `n` items.
###### Input
(**Number**) `n` | An integer.<br>
(**Number**) `r` | An integer.<br>
###### Example
```javascript
let result = int.permute(12, 4); //11880
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Greatest common divisor
>```javascript
>.gcd(a, b)
>```
###### Output
(**Number**) The greatest common divisor of `a` and `b`.
###### Input
(**Number**) `a` | An integer.<br>
(**Number**) `b` | An integer.<br>
###### Example
```javascript
let common = int.gcd(63, 14); //7
```
###### Behaviour
`gcd(0, 0)` returns `0`.<br/>
Otherwise, the returned value is always positive, even for negative input.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Lowest common multiple
>```javascript
>.lcm(a, b)
>```
###### Output
(**Number**) The lowest common multiple of `a` and `b`.
###### Input
(**Number**) `a` | An integer.<br>
(**Number**) `b` | An integer.<br>
###### Example
```javascript
let multiple = int.lcm(24, 10); //120
```
###### Behaviour
The returned value is always non-negative.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Integer pairing
>```javascript
>.pair(a, b)
>```
###### Output
(**Number**) A single integer unique to the ordered pair (`a`, `b`)
###### Input
(**Number**) `a` | An integer.<br>
(**Number**) `b` | An integer.<br>
###### Example
```javascript
let hash = int.pair(-16, 51); //10435
```
###### Behaviour
The returned value may be positive or negative.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


>```javascript
>.upair(a, b)
>```
###### Output
(**Number**) A single non-negative integer unique to the ordered pair (`a`, `b`)
###### Input
(**Number**) `a` | A non-negative integer.<br>
(**Number**) `b` | A non-negative integer.<br>
###### Example
```javascript
let uhash = int.upair(11, 15); //236
```
###### Behaviour
All inputs are converted to positive values.<br/>
See [Key information](#key-information) for general behaviour.
<br/><br/>


### Modular exponentiation
>```javascript
>.mpow(base, exp, m)
>```
###### Output
(**Number**) The remainder when `base` to the power of `exp` is divided by `m`.
###### Input
(**Number**) `base` | The base.<br>
(**Number**) `exp` | The exponent.<br>
(**Number**) `m` | The 'modulus'.<br>
###### Example
```javascript
let remainder = int.mpow(168, 51, 17); //9
```
###### Behaviour
See [Key information](#key-information) for general behaviour.
<br/><br/>