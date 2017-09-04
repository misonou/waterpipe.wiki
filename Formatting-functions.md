
Formatting functions are provided in a separate JavaScript file `waterpipe.format.js`.

#### `:printf`

Formats the piped value by the specified format.
The function uses [sprintf.js](https://github.com/alexei/sprintf.js).

<pre>
{{foo}} <kbd>&#x279c;</kbd> 65530
{{bar}} <kbd>&#x279c;</kbd> 0.5

{{foo :printf %x}} <kbd>&#x279c;</kbd> 65530
{{bar :printf %.2f}} <kbd>&#x279c;</kbd> 0.50
</pre>

A shorthand syntax is also supported where the pipe function name itself is the formatting expression starting with the percent character (`%`).

<pre>
{{foo %x}} -> 65530
{{bar %.2f}} -> 0.50
</pre>

#### `:query`

Converts key-value pairs from an object to a query string, or to be specific an `application/x-www-form-urlencoded` encoded string.

<pre>
{{&values}} <kbd>&#x279c;</kbd> {foo:"baz",bar:1}
{{&values :query}} <kbd>&#x279c;</kbd> "foo=baz&bar=1"
</pre>

#### `:date`

Converts the timestamp or string to the equivalent date in the specified format. The function uses the [standard](https://msdn.microsoft.com/en-us/library/az4se3k1.aspx) and [custom](https://msdn.microsoft.com/en-us/library/8kb3ddd4.aspx) date and time format strings of Microsoft .NET Framework.

It is also useful to extract date and time components from the given timestamp or date string.

<pre>
{{timestamp}} <kbd>&#x279c;</kbd> 1370000000000
{{date}} <kbd>&#x279c;</kbd> 2013-05-31

{{timestamp :date yyyy-MM-dd}} -> "2013-05-31"
{{timestamp :date f}} -> "Friday, 31 May 2013 19:33"
{{date :date f}} -> "Friday, 31 May 2013 08:00"
{{date :date M}} -> "5"
</pre>