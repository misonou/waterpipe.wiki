
#### `or`

Outputs the given argument instead of the piped value if it evaluates to false.

```javascript
Input:
    { zero: 0, falsy: false, nil: null, undef: undefined, empty: "" }

{{zero or 1}} -> "1"
{{falsy or 1}} -> "1"
{{nil or 1}} -> "1"
{{undef or 1}} -> "1"
{{empty or 1}} -> "1"
```

#### `choose`, `test`(`?`)

Returns either one of the two arguments depends on the piped value.

```javascript
Input:
    { isTrue: true, isFalse: false, strYes: "oui", strNo: "non" }

{{isTrue choose yes no}} -> "yes"
{{isTrue choose $strYes $strNo}} -> "oui"
{{? [ $isTrue ] yes no}} -> "yes"
{{? [ $isFalse ] [ $strYes upper ] [ $strNo upper ]}} -> "NON"
```
