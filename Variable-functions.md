#### `as` <kbd>string</kbd>

Stores the input to global variable with the given name, and outputs the value.

<pre>
{{value}} <kbd>&#x279c;</kbd> foo
{{value as tmpvar}} <kbd>&#x279c;</kbd> foo
{{tmpvar}} <kbd>&#x279c;</kbd> foo
</pre>

#### `let` <kbd>string</kbd> <kbd>value</kbd> [<kbd>string</kbd> <kbd>value</kbd> ...]

Defines global variable(s) with given names and values.
In contrast to `as`, `let` does not return values to output.

<pre>
{{value}} <kbd>&#x279c;</kbd> foo

{{let tmpvar value}} 
{{tmpvar}} <kbd>&#x279c;</kbd> foo

{{let tmpvar [ value upper ] tmpvar2 [ value length ]}}
{{tmpvar}} <kbd>&#x279c;</kbd> FOO
{{tmpvar2}} <kbd>&#x279c;</kbd> 3
</pre>

### Global variable scope

Global variables, although are readable everywhere even in template inclusion,
are overwritable within the template which they are declared only.

```javascript
waterpipe.pipes.innerTemplate = '{{tmpvar + 1 as tmpvar}}';
```

<pre>
{{let tmpvar 1}}
{{tmpvar}} <kbd>&#x279c;</kbd> 1
{{innerTemplate}} <kbd>&#x279c;</kbd> 2
{{tmpvar}} <kbd>&#x279c;</kbd> 1
</pre>
