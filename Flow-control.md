### Conditionals

The `{{if pipe}}...{{elseif pipe}}...{{else}}` construct is available for branching logics.

```javascript
Input:
    { value: 1, array: [3, 4, 5] }

{{if value odd}}
    Value is odd.
{{elseif array any [ odd ]}}
    Some numbers in the array is odd.
{{else}}
    There is no odd numbers.
{{/if}}
```

For complex logic, the logical pipe functions can be used. See [Control Functions](#control-functions).


### Iterables


All objects in JavaScript is iterable by the ``{{foreach [pipe]}}`` construct.

Object paths are evaluated against the current iterated object. The special object path `#` returns the current iterated key or index; `##` returns the current iterated index (regardless of array or object); and `#count` returns the total count.

```javascript
Input:
    { values: { foo: "a", bar: "b" }, array: [1, 2, 3] }

{{foreach values}}
    {{##}}. {{#}}={{.}}
{{/foreach}}       -> "0. foo=a
                       1. bar=b"

{{foreach array}}
    {{#}}={{.}}
{{/foreach}}       -> "0=1
                       1=2
                       2=3"

{{foreach}}
    {{#}}={{.}}
{{/foreach}}       -> "values={"foo":"a","bar":"b"}
                       array=[1,2,3]"

{{foreach array where [ odd ]}}
    {{#}} out of {{#count}}={{.}}
{{/foreach}}       -> "0 out of 2=1
                       1 out of 2=3"
```