### Pipe Arguments

Arguments are evaluated by the following rules in order:

1. If it is preceded by a dollar sign (`$`), treat as an object path and evaluates it
1. Keyword `true`, `false`, `undefined` and `null` which evaluates to JavaScript equivalents
1. A floating point number if valid
1. A string

```javascript
Input:
    { value: 3 }

{{value * 2}} -> "6"
{{value * $value}} -> "9"
{{$value * $value}} -> "9"
```

> **Note:** To express characters which are used as control characters as an argument, use the backslash character (`\`). The baskslash character itself needs to be escaped in JavaScript string literals.

```javascript
Input:
    { string: "This is a string." }

{{string indexOf \\ }} -> "4"
```

> **Note:** Since putting an empty string as an argument is intrinsically impossible, it can be achieved by a declaring it on the globals by `$.template.globals` or by the `let` or `as` pipe function:

```javascript
{{# substr 0 0 as EMPTY_STR}}
{{let EMPTY_STR [ substr ]}}
```
