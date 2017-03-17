#### `equals`(`==`), `notequals`(`!=`)

Checks if the piped value is equal, or not equal, to the supplied argument.
The comparison is done by its string representation.

```javascript
Input:
    { bool: true, string: "true" }

{{bool == $string}} -> "true"
```

#### `more`(`>`), `less`(`<`), `ormore`(`>=`), `orless`(`<=`), `between`

Checks if the piped value is more than, less than, more than or equal to, less than or equal to,
or between the supplied argument(s).

> **Note:** In constrast to the native comparison operator, `undefined` and `null` are always less than any other values; and arrays are compared element by element recursively.

```javascript
Input:
    { foo: [1, 3, 5], bar: [1, 3], baz: [2, 4] }

{{foo.1 < 3}} -> "true"
{{foo.3 > 3}} -> "true"
{{foo > $bar}} -> "true"
{{baz > $foo}} -> "true"
{{foo.0 between 0 2}} -> "true"
```

#### `contains`, `like`

Checks if the string contains a substring or matches the given pattern.

> **Note:** Any escape character (`\`) in regular expression needs to be escaped itself. For example a valid regular expression `/\w/g` needs to be written as `/\\w/g`.

```javascript
Input:
    { string: "foobar" }

{{string contains foo}} -> "true"
{{string like /^foo/i}} -> "true"
```