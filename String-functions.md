
#### `concat`

Concatenates the piped value with the given string.

```javascript
Input:
    { string: "foo" }

{{string concat bar}} -> "foobar"
```

#### `replace`

Replaces the matched substring.

If a regular expression and a pipe is supplied as its arguments, the pipe will have access to the following: `0` the matched substring, `1`...`n` matched substrings of parenthesized sub-patterns in order, `index` the position of the matched substring, and `input` of the input string.

> **Note:** Any escape character (`\`) in regular expression needs to be escaped itself. For example a valid regular expression `/\w/g` needs to be written as `/\\w/g`.

```javascript
Input:
    { string: "foo/bar/baz" }

{{string replace / -}} -> "foo-bar/baz"
{{string replace /(\\w)(\\w*)/g [ $0 upper concat $1 ]}} -> "Foo/Bar/Baz"
```
#### `substr`

Extracts a substring of the piped value.

```javascript
Input:
    { string: "foo/bar/baz" }

{{string substr 0 3}} -> "foo"
```

#### `trim`, `trimstart`, `trimend`

Trims spaces from both start and end, or either end of a string.

```javascript
Input:
    { string: " foobar " }

{{string trim}} -> "foobar"
{{string trimstart}} -> "foobar "
{{string trimend}} -> " foobar"
```

#### `padstart`, `padend`, `removestart`, `removeend`

Pads or removes the given substring to or from either end of a string.

```javascript
Input:
    { foo: "baz", bar: "/baz" }

{{foo padstart /}} -> "/baz"
{{bar padstart /}} -> "/baz"
{{foo removestart /}} -> "baz"
{{bar removestart /}} -> "baz"
```

#### `cutbefore`, `cutbeforelast`, `cutafter`, `cutafterlast`

Extracts a substring before or after the first or last occurrence of a given substring.

```javascript
Input:
    { string: "foo/bar/baz" }

{{string cutbefore /}} -> "foo"
{{string cutbeforelast /}} -> "foo/bar"
{{string cutafter /}} -> "bar/baz"
{{string cutafterlast /}} -> "baz"
```

#### `split`

Splits the string by the separater and removes empty entries.

```javascript
Input:
    { string: "fooBAZfooBAZ" }

{{string split BAZ join ,}} -> "foo,foo"
```

#### `repeat`

Repeats the string with the given number of times.

```javascript
Input:
    { length: 3 }

{{length repeat foo}} -> "foofoofoo"
```

#### `upper`, `lower`, `ucfirst`

Converts the string to an uppercased or lowercased string.

```javascript
Input:
    { string: "fooBAZ" }

{{string upper}} -> "FOOBAZ"
{{string lower}} -> "foobaz"
{{string ucfirst}} -> "FooBAZ"
```

#### `length`

Gets the length of the array or string.

```javascript
Input:
    { array: [1, 2, 3], string: "foobar" }

{{array length}} -> "3"
{{string length}} -> "6"
```