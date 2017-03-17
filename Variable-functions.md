#### `as`

Stores the piped value to the current globals, and outputs the piped value.

```javascript
Input:
    { value: "foo" }

{{value as tmpvar}} -> "foo"
{{value as tmpvar}}{{tmpvar}} -> "foofoo"
```

#### `let`

Stores the evaluated values to the current globals.

```javascript
Input:
    { value: "foo" }

{{let foo value}}{{foo}} -> "value"
{{let foo $value}}{{foo}} -> "foo"
{{let foo [ $value ] bar [ $value upper ]}}{{foo concat $bar}} -> "fooFOO"
{{let foo [ $value.length ] foo [ $foo repeat $value ] }}{{foo}} -> "foofoofoo"
```
