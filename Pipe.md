Advanced manipulations can be done through pipes. A pipe consists of an object path with pipe functions and their arguments separated in spaces:

<code>{{<kbd>input</kbd> <kbd>function</kbd> <kbd>args*</kbd>}}</code>

Pipe function accepts the previous evaluated value (a.k.a. input), reads arguments from the pipe and then returns a new value.

<pre>
{{array}} <kbd>&#x279c;</kbd> [1,2,3,4]
{{array length}} <kbd>&#x279c;</kbd> "4"
{{array.0 * 10}} <kbd>&#x279c;</kbd> "10"
{{string upper padstart /}} <kbd>&#x279c;</kbd> "/FOO"
</pre>

If the input object path is [invalid](Object-path#nonexistent-and-invalid-path), it will try to be resolved as a pipe function. 
Therefore, object paths can be omitted for shorthand if there is no collision with pipe function names.

<pre>
{{.}} <kbd>&#x279c;</kbd> foo
{{upper}} <kbd>&#x279c;</kbd> FOO
</pre>


## Pipe Argument

There is no true distinctions between each possible role of an argument.

However, arguments can be assigned different evaluation mode:
1. Auto mode
2. Forced evaluation (`$arg`)
3. Forced constant (`"arg"`)

In auto mode, argument is evaluated as follow:
1. For numbers, booleans and the keyword `undefined` and `null` evaluates as in forced constant mode
2. Try to evaluation as in forced evaluation mode
3. If evaluation fails in invalid path, treat as a constant value of string

```javascript

{{value * 2}} -> "6"
{{value * $value}} -> "9"
{{$value * $value}} -> "9"
```

### Escape character

### Function argument