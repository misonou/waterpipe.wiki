The basic construct consist of an object path in a double-braced expression <code>{{<kbd>path</kbd>}}</code> 
where <kbd>path</kbd> is basically Javascript's dot notation (`.`) except that array indices are also accepted.

Consider the following input object:

```javascript
{ zero: 0, string: "foo", array: [1, 2, 3, 4] }
```

The following object path will be interpolated as:

<pre>
{{string}} <kbd>&#x279c;</kbd> foo
{{array}} <kbd>&#x279c;</kbd> [1,2,3,4]
{{array.0}} <kbd>&#x279c;</kbd> 1
{{array.length}} <kbd>&#x279c;</kbd> 4
</pre>

In addition, any parts of the object path can be itself evaluated by a preceding dollar sign (`$`).

<pre>
{{array.$zero}} <kbd>=</kbd> {{array.0}} <kbd>&#x279c;</kbd> 1
{{array.$(array.0)}} <kbd>=</kbd> {{array.1}} <kbd>&#x279c;</kbd> 2
</pre>

## Nonexistent and invalid path

When interpolating, it is short-circuited if at any step it evaluates to `undefined` or `null`.
It is commonly equivalent to the `?.` operator by other languages or template engines:

<pre>
{{blah}} <kbd>&#x279c;</kbd>
{{array.foo.bar}} <kbd>&#x279c;</kbd> 
</pre>

Invalid path has a stricter sense then nonexistent path that,
the first part of the object path does not exist as a property on all visible objects
in the interpolation context.

Referencing the example in the previous section, `{{array.foo.bar}}` is a *nonexistent path*,
while `{{blah}}` is an *invalid path*.

Special handling is done on invalid path when executing the pipe. See [Pipe](Pipe) for 
more information.

## Global variables

Waterpipe supports declaring global variables. See [Global variables](Global-variables) for more details.

```javascript
// the following returns the string "foobar"
// even though `myGlobal` is not found on the input data object
waterpipe('{{myGlobal}}', { /* no properties */ }, {
    globals: {
        myGlobal: 'foobar'
    }
});
```