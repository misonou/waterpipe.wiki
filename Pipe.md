Advanced manipulations can be done through pipe and pipe function. 

A pipe consists of a list of arguments separated by spaces:

<code>{{<kbd>input</kbd>? <kbd>function</kbd> <kbd>args</kbd>* ...}}</code>


## Pipe function

While a pipe function accepts the previous evaluated value (a.k.a. input), reads arguments from the pipe and then returns a new value.

<pre>
{{array}} <kbd>&#x279c;</kbd> [1,2,3,4]
{{array length}} <kbd>&#x279c;</kbd> 4
{{array.0 * 10}} <kbd>&#x279c;</kbd> 10
{{string upper padstart /}} <kbd>&#x279c;</kbd> /FOO
</pre>


## Pipe argument

There are three possible roles for an argument in a pipe:
1. Input value
2. Pipe function
3. Argument to pipe function

which can be one of the following forms:

|   | Evaluated | Constant | Inferred | Lambda |
| - | - | - | - | - |
| **Syntax** | `$arg` | `"arg"` | `arg` | `[ ... ]` |
| Input value (first argument) | ✓ | ✓ | ✓ (See note) | ✓ |
| Pipe function |  |  | ✓ |  |
| Argument to pipe function | ✓ | ✓ | ✓ | ✓ |

### Evaluated and constant argument

Evaluated and constant arguments are pretty simple that the former are
always evaluated as an object path while the latter are always as is.

However, both mode cannot be used to resolve pipe functions.

<pre>
{{value "add" 2}} <kbd>&#x279c;</kbd>
{{value $add 2}} <kbd>&#x279c;</kbd>
</pre>

### Inferred argument

The following precendence take places if it represents argument to pipe function:
1. Numbers, booleans, `undefined` and `null` are always as constants
2. Evaluated value if it is an *accepted* object path (see note below)
3. Constant string value

<pre>
{{value}} <kbd>&#x279c;</kbd> 3
{{value * 2}} <kbd>&#x279c;</kbd> 6
{{value * value}} <kbd>&#x279c;</kbd> 9
{{value * invalidPath}} <kbd>&#x279c;</kbd>
</pre>

> **Note**: Unless pipe functions are declared as variadic 
  (see [Variadic functions](Variadic-functions)) which can operate advanced pipe operations,
  if the input value is a primitive value, only object paths that evaluate to primitive
  values are accepted.

<pre>
{{string}} <kbd>&#x279c;</kbd> object
{{object}} <kbd>&#x279c;</kbd> {}

{{string == object}} <kbd>&#x279c;</kbd> true
{{string == "object"}} <kbd>&#x279c;</kbd> true
{{string == $object}} <kbd>&#x279c;</kbd> false
</pre>

### Lambda argument

A lambda argument is denoted by an open bracket (`[`) argument,
through coming segments until a balanced close bracket (`]`) argument.

Almost in all circumstances pipe functions accept lambda as arguments unless otherwise specified.

<pre>
{{values}} <kbd>&#x279c;</kbd> [1,2,3,4]
{{values where [ even ]}} <kbd>&#x279c;</kbd> [2,4]
{{values map [ + 1 ]}} <kbd>&#x279c;</kbd> [2,3,4,5]
</pre>

Lambda can be nested.

<pre>
{{? [ any [ even ] ] yes no}} <kbd>&#x279c;</kbd> yes
</pre>


## Escaping characters in arguments

The backslash character (`\`) is used for escaping in arguments.

It escapes the next whitespace character in inferred arguments;
or escapes the next double-quote character in constant arguments:

<pre>
{{&print Single\ argument}} <kbd>&#x279c;</kbd> Single argument
{{&print "\"Single argument\""}} <kbd>&#x279c;</kbd> "Single argument"
</pre>
