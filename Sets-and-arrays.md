# Sets and arrays
> The `set` module provides array operations.

[Key information]: #key-information

#### Contents
[Key information]

- [Contains](#contains)
- [Count](#count)
- [Min](#min)
- [Max](#max)
- [Sum](#sum)
- [Mean](#mean)

## Key information
- No dependencies

## Functions

### Contains
>```javascript
>.contains(set, value)
>```
###### Output
(**Number**) The index of `value` in the array `set`, or `-1` if `value` is not contained.
###### Input
(**Array/TypedArray**) `set` | The set to be searched.<br/>
(**Number**) `value` | The value to be found.
###### Example
```javascript
let index1 = set.contains([1, 2, 3, 4], 3); //2
let index2 = set.contains([1, 2, 3, 4], 5); //-1
```
###### Behaviour
See [Key information] for general behaviour.


### Count
>```javascript
>.count(set, value)
>```
###### Output
(**Number**) The number of occurences of `value` in `set`.
###### Input
(**Array/TypedArray**) `set` | The set to be searched.<br/>
(**Number**) `value` | The value to be counted.
###### Example
```javascript
let occurrences = set.count([1, 2, 3, 4, 3, -1], 3); //2
```
###### Behaviour
See [Key information] for general behaviour.


### Min
>```javascript
>.min(set)
>```
###### Output
(**Number**) The lowest value in `set`.
###### Input
(**Array/TypedArray**) `set` | The set to be searched.
###### Example
```javascript
let lowest = set.min([8, 7, 6, 1, -5, 4.2]); //-5
```
###### Behaviour
See [Key information] for general behaviour.


### Max
>```javascript
>.max(set)
>```
###### Output
(**Number**) The highest value in `set`.
###### Input
(**Array/TypedArray**) `set` | The set to be searched.
###### Example
```javascript
let highest = set.max([8, 7, 6, 1, -5, 4.2]); //8
```
###### Behaviour
See [Key information] for general behaviour.


### Sum
>```javascript
>.sum(set)
>```
###### Output
(**Number**) The sum of the elements in `set`.
###### Input
(**Array/TypedArray**) `set` | The set to be summed.
###### Example
```javascript
let total = set.sum([8, 7, 6, 1, -5, 4.2]); //21.2
```
###### Behaviour
See [Key information] for general behaviour.


### Mean
>```javascript
>.mean(set)
>```
###### Output
(**Number**) The mean (average) of the values in `set`.
###### Input
(**Array/TypedArray**) `set` | The target set.
###### Example
```javascript
let avg = set.mean([8, 7, 6, 1, -5, 4.2]); //3.5333333
```
###### Behaviour
See [Key information] for general behaviour.