
Formatting functions are provided in a separate JavaScript file `jquery.template.format.js`.

#### `:printf`

Formats the piped value by the specified format.
The function uses [sprintf.js](https://github.com/alexei/sprintf.js).

A shorthand syntax is also supported where the pipe function name itself is the formatting expression starting with the percent character (`%`).

```javascript
Input:
    { foo: 65530, bar: 0.5 }

{{foo :printf %x}} -> "65530"
{{bar :printf %.2f}} -> "0.50"
{{foo %x}} -> "65530"
{{bar %.2f}} -> "0.50"
```

#### `:query`

Converts key-value pairs from an object to a query string, or to be specific an `application/x-www-form-urlencoded` encoded string.

```javascript
Input:
    { foo: "baz", bar: 1 }

{{:query}} -> "foo=baz&bar=1"
```


#### `:date`

Converts the timestamp or string to the equivalent date in the specified format. The function uses the [standard](https://msdn.microsoft.com/en-us/library/az4se3k1.aspx) and [custom](https://msdn.microsoft.com/en-us/library/8kb3ddd4.aspx) date and time format strings of Microsoft .NET Framework.

It is also useful to extract date and time components from the given timestamp or date string.

```javascript
Input:
    { timestamp: 1370000000000, string: "2013-05-31" }

{{timestamp :date yyyy-MM-dd}} -> "2013-05-31"
{{timestamp :date f}} -> "Friday, 31 May 2013 19:33"
{{string :date f}} -> "Friday, 31 May 2013 08:00"
{{string :date M}} -> "5"
```