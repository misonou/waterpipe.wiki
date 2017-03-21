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
