#### `equals`(`==`), `notequals`(`!=`)

Checks if the piped value is equal, or not equal, to the supplied argument.
The comparison is done by its string representation.

<pre>
{{foo}} <kbd>&#x279c;</kbd> bar
{{foo == bar}} <kbd>&#x279c;</kbd> true
{{foo != baz}} <kbd>&#x279c;</kbd> true
</pre>

#### `more`(`>`), `less`(`<`), `ormore`(`>=`), `orless`(`<=`), `between`

Checks if the piped value is more than, less than, more than or equal to, less than or equal to,
or between the supplied argument(s).

> **Note:** In constrast to the native comparison operator, `undefined` and `null` are always less than any other values; and arrays are compared element by element recursively.

<pre>
{{foo}} <kbd>&#x279c;</kbd> [1,3,5]
{{bar}} <kbd>&#x279c;</kbd> [1,3]
{{baz}} <kbd>&#x279c;</kbd> [2,4]

{{foo.0 < 3}} <kbd>&#x279c;</kbd> true
{{foo.0 between 0 2}} <kbd>&#x279c;</kbd> true
{{foo > bar}} <kbd>&#x279c;</kbd> true
{{foo > baz}} <kbd>&#x279c;</kbd> false
</pre>

#### `contains`(`*=`), `like`

Checks if the string contains a substring or matches the given pattern.

> **Note:** Any escape character (`\`) in regular expression needs to be escaped itself. For example a valid regular expression `/\w/g` needs to be written as `/\\w/g`.

<pre>
{{"foobar" contains foo}} <kbd>&#x279c;</kbd> true
{{"foobar" like /^foo/i}} <kbd>&#x279c;</kbd> true
</pre>

#### `startswith`(`^=`), `endswith`(`$=`)

Checks if the string starts or ends with the given substring.

<pre>
{{"foobar" ^= foo}} <kbd>&#x279c;</kbd> true
{{"foobar" $= bar}} <kbd>&#x279c;</kbd> true
</pre>

#### `iequals`(`~=`), `inotequals`(`!~=`)

Checks if the string is equal, or not equal, to the given string by case-insensitive comparison.

<pre>
{{"foobar" ~= Foobar}} <kbd>&#x279c;</kbd> true
{{"foobar" !~= Foobar}} <kbd>&#x279c;</kbd> false
</pre>