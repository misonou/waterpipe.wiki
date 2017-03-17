The basic construct consist of an object path in a double-braced expression.

```
{{object_path}}
```

This is basically the same as Javascript's `.` or `[]` operator, except that it is short-circuited if at any step it evaluates to `undefined` or `null`.

See [Object Path](Object-Path.md) for full explanations.

## Pipe

Advanced manipulations can be done through pipes. A pipe consists of an object path with pipe functions and their arguments separated in spaces:

```
{{[object_path] fn1 [args ...] [fn2 [args ...] ...]}}
```

Pipe function accepts the previous evaluated value (a.k.a. piped value) and reads arguments from the pipe and then returns a new value.

```javascript
Input:
    { string: "foo", array: [1, 2, 3, 4] }

{{array length}} -> "4"
{{array.0 * 10}} -> "10"
{{string upper padstart /}} -> "/FOO"
```

If the object path does not exist neither on the input object nor the globals, it will be recognized as a pipe function. Therefore, object paths can be omitted for shorthand if there is no collision with pipe function names.

```javascript
Input:
    "foobar"

{{upper}} -> "FOOBAR"
```
See [Arguments](Arguments.md) for full explanations.