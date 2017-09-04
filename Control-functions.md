
#### `|`

Concatenates the piped value and the following evaluated values into an array. Array elements are flatten down. In addition, `undefined` and `null` elements are removed from the result array.

<pre>
{{value}} <kbd>&#x279c;</kbd> 1
{{array}} <kbd>&#x279c;</kbd> [2,3,4]

{{ value | value }} <kbd>&#x279c;</kbd> [1,1]
{{ value | array}} <kbd>&#x279c;</kbd> [1,2,3,4]
{{ value | undefined}} <kbd>&#x279c;</kbd> [1]
</pre>

#### `&&`, `||`

Performs short-circuited logical *AND* and *OR* operation. The two logical pipe functions, like any other pipe functions, no precedence over the other and are evaluated from left to right.

Nested logical operations can be done by function arguments.

<pre>
{{value}} <kbd>&#x279c;</kbd> 1
{{array}} <kbd>&#x279c;</kbd> [2,3,4]

{{value odd && array length == 3}} <kbd>&#x279c;</kbd> true
{{value odd && [ array length == 0 || array any odd ]}} <kbd>&#x279c;</kbd> true
</pre>
