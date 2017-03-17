
#### `|`

When used in function arguments, concatenates the piped value and the following evaluated values into an array. Array elements are flatten down.

```javascript
Input:
    { array: [1, 2, 3, 4] }

{{array map [ $. | + 1 ]}} -> "[[1,2],[2,3],[3,4],[4,5]]"
```

#### `&&`, `||`

Performs short-circuited logical *AND* and *OR* operation. The two logical pipe functions, like any other pipe functions, no precedence over the other and are evaluated from left to right.

Nested logical operations can be done by function arguments.

```javascript
Input:
    { value: 1, array: [3, 4, 5] }

{{value odd && $array length == 3}} -> "true"
{{value odd && [ $array length == 0 || $array any [ odd ] ]}} -> "true"

```
