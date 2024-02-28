Templates can be predefined elsewhere and be included on use.

To make a template available for inclusion, defined the template on `waterpipe.pipes`:

```javascript
waterpipe.pipes.myTemplate = 'The value is {{value}}.';
```

In such sense a template is considered as a parameterless pipe function.
Therefore it is the same to include the template than to invoke a pipe function.

<pre>
{{value}} <kbd>&#x279c;</kbd> foo
{{myTemplate}} <kbd>&#x279c;</kbd> The value is foo.

{{obj.value}} <kbd>&#x279c;</kbd> bar
{{obj myTemplate}} <kbd>&#x279c;</kbd> The value is bar.
</pre>

## Define template in HTML document

When using waterpipe in HTML document, any `<script>` tag with type `text/x-waterpipe`
will be automatically setup on `waterpipe.pipes`.

```html
<script type="text/x-waterpipe" id="myTemplate">
The value is {{value}}.
</script>
```

## Single-valued template <kbd>v2.1</lbd>

A template is considered single-valued if there is
- only one evaluated output throughout execution; and
- only consist of whitespace characters in non-evaluated output.

If such case, including these templates as pipe functions, 
the evaluated value can be used for conditional testing, iteration, or 
chained to the next pipe function without being stringified.

```javascript
waterpipe.pipes.positive = '{{value > 0}}';
waterpipe.pipes.addOneEach = '{{map [ + 1 ]}}';
```

<pre>
{{value}} <kbd>&#x279c;</kbd> -1
{{if value positive}}
    positive
{{else}}
    negative <kbd>&#x279c;</kbd> negative
{{/if}}

{{arr}} <kbd>&#x279c;</kbd> [1,2,3]
{{foreach arr addOneEach}}
    {{.}} <kbd>&#x279c;</kbd> 2 <kbd>&#x279c;</kbd> 3 <kbd>&#x279c;</kbd> 4
{{/foreach}}
</pre>

Prior to version 2.1, the first example outputs "positive" instead because `{{value positive}}` returns stringified `"false"` instead of boolean `false`; while in the second sample the loop would not print anything because `{{foreach}}` construct does not iterate on string values.

## Evaluate template in data

Since version 2.8, it is possible to evaluate template stored in data object using the `eval` pipe function.

For example given the following data:

```javascript
{ value: 1, template: "The value is {{.}}." }
```

<pre>
{{value |> template}} <kbd>&#x279c;</kbd> The value is 1.
</pre>
