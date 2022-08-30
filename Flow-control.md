### `if` statement

The <code>{{if <kbd>exp</kbd>}}</code> statement is available for branching logics.

<pre>
{{value}} <kbd>&#x279c;</kbd> 1
{{array}} <kbd>&#x279c;</kbd> [1,2,3]

{{if value odd}} <kbd>&#x279c;</kbd> true
    Value is odd.
{{elseif array any [ odd ]}} 
    Some numbers in the array is odd.
{{else}}
    There is no odd numbers.
{{/if}}
</pre>

The `&&` and `||` pipe functions are available for compound logic.

<pre>
{{if value odd &amp;&amp; array all [ odd ]}} <kbd>&#x279c;</kbd> false
    All numbers are odd.
{{/if}}
</pre>


### `foreach` statement

All objects in JavaScript are iterable by the `foreach` statement.

<pre>
{{foreach obj}} <kbd>&#x279c;</kbd> {"foo":"a","bar":"b"}
    {{.}} <kbd>&#x279c;</kbd> a <kbd>&#x279c;</kbd> b
{{/foreach}}
</pre>

Special variables are available for information on the current iteration.

Variable | Shorthand | Description
| - | - | - |
`{{#key}}` | `{{#}}` | Key of current iteration
`{{#index}}` | `{{##}}` | Zero-based index of current iteration
`{{#count}}` |  | Total iteration count

> **Note:** Shorthand variable must be in evaluated mode (`$.`, `$_`, `&#` and `&##`) when placing for argument.

<pre>
{{foreach obj}} <kbd>&#x279c;</kbd> {"foo":"a","bar":"b"}
    {{##}}. {{#}}={{.}} <kbd>&#x279c;</kbd> 0. foo=a <kbd>&#x279c;</kbd> 1. bar=b
{{/foreach}}

{{foreach array}} <kbd>&#x279c;</kbd> [1,2]
    {{##}}. {{#}}={{.}} <kbd>&#x279c;</kbd> 0. 0=1 <kbd>&#x279c;</kbd> 1. 1=2
{{/foreach}}
</pre>

Foreach control will push a new scope, so any object paths are resolved based on iterated object:

<pre>
{{foreach array}} <kbd>&#x279c;</kbd> [{"a":2},{"a":3}]
    {{a}} <kbd>&#x279c;</kbd> 2 <kbd>&#x279c;</kbd> 3
{{/foreach}}
</pre>
