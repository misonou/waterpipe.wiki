The basic construct consist of an object path in a double-braced expression.

```
{{object_path}}
```

This is basically the same as Javascript's `.` or `[]` operator, except that it is short-circuited if at any step it evaluates to `undefined` or `null`.

In addition, any part of the object path can be sub-evaluated by a preceding dollar sign (`$`).

```javascript
Input:
    [ "A", "B", "C", zero: 0, string: "foo", array: [1, 2, 3, 4] ]

{{0}} -> "A"
{{string}} -> "foo"
{{string.0}} -> "f"
{{string.length}} -> "3"
{{array}} -> "[1,2,3,4]"
{{array.0}} -> "1"
{{array.$zero}} -> "1"
{{array.$(array.0)}} -> "2"
{{array.foo.bar}} -> ""
```

If the first segment of an object path does not appear as a key on the input object, it will be evaluated against the current globals, and then the ultimate globals (`waterpipe.globals`).

```javascript
waterpipe.globals:
    { foo: "foo", baz: "baz", array: "array", inexist: "inexist" }

Globals:
    { foo: "bar" }

Input:
    { array: [] }

{{foo}} -> "bar"
{{baz}} -> "baz"
{{array.inexist}} -> ""
```