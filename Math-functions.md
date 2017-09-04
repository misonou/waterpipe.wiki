
#### `max`, `min`

Clamps the input value at the given maximum or minimum value.

<pre>
{{value}} <kbd>&#x279c;</kbd> 100

{{value max 10}} <kbd>&#x279c;</kbd> 10
{{value max 1000}} <kbd>&#x279c;</kbd> 100
{{value min 10}} <kbd>&#x279c;</kbd> 100
{{value min 1000}} <kbd>&#x279c;</kbd> 1000
</pre>

#### `round`, `floor`, `ceil`

Rounds the input value to the integer.

<pre>
{{value}} <kbd>&#x279c;</kbd> 10.4

{{value round}} <kbd>&#x279c;</kbd> 10
{{value floor}} <kbd>&#x279c;</kbd> 10
{{value ceil}} <kbd>&#x279c;</kbd> 11
</pre>

#### `plus`(`+`), `minus`(`-`), `multiply`(`*`), `divide`(`/`), `mod`(`%`), `pow`(`^`)

Performs basic arithmetic operations.

<pre>
{{value}} <kbd>&#x279c;</kbd> 10

{{value + 1}} <kbd>&#x279c;</kbd> 11
{{value - 1}} <kbd>&#x279c;</kbd> 9
{{value * 2}} <kbd>&#x279c;</kbd> 20
{{value / 2}} <kbd>&#x279c;</kbd> 5
{{value % 2}} <kbd>&#x279c;</kbd> 0
{{value ^ 2}} <kbd>&#x279c;</kbd> 100
</pre>
