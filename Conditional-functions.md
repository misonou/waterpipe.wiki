
#### `or`

Outputs the given argument instead of the piped value if it evaluates to false.

<pre>
{{zero}} <kbd>&#x279c;</kbd> 0
{{falsy}} <kbd>&#x279c;</kbd> false

{{zero or 1}} <kbd>&#x279c;</kbd> 1
{{falsy or 1}} <kbd>&#x279c;</kbd> 1
{{undefined or 1}} <kbd>&#x279c;</kbd> 1
</pre>

#### `choose`, `test`(`?`)

Returns either one of the two arguments depends on the piped value.

<pre>
{{truthy}} <kbd>&#x279c;</kbd> true
{{values}} <kbd>&#x279c;</kbd> [2,4,6,8]

{{truthy choose yes no}} <kbd>&#x279c;</kbd> yes
{{? truthy yes no}} <kbd>&#x279c;</kbd> yes
{{? [ values any odd ] yes no}} <kbd>&#x279c;</kbd> no
</pre>
