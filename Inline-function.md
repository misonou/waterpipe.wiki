Some pipe functions accept functions as arguments. In such case, it will read, if it is followed by an open bracket (`[`) argument, through coming segments until a balanced close bracket (`]`) argument.

```javascript
Input:
    { simple: [1, 2, 3, 4], complex: [
        { value: 1 },
        { value: 2 },
        { value: 3 },
        { value: 4 }
    ] }

{{simple where [ even ]}} -> "[2,4]"
{{complex map [ $value + 1 ]}} -> "[2,3,4,5]"
```

Function arguments can be nested.

```javascript
Input:
    [1, 2, 3, 4]

{{? [ any [ even ] ] yes no}} -> "yes"
```
