## Argument evaluation and constant argument

Previously arguments for pipe functions are by default constant values.
To supply arguments from input data a dollar sign (`$`) has to be at the start
to denote evaluation.

In this version, notation of constant value is introduced with double quotes.

<pre>
{{one + one}} <kbd>&#x279c;</kbd> 2
{{one + $one}} <kbd>&#x279c;</kbd> 2
{{one + "one"}} <kbd>&#x279c;</kbd> 1one
</pre>

See more at [Pipe](Pipe).

## Pipe and constant as input

In previous version the first argument in a pipe (or the input) must be an object path,
or function name when object path fails to resolve.

This is changed in current version that a constant which is double-quoted,
or a pipe which is surround by square brackets are also accepted for input.

Thus the following are now valid:

<pre>
{{"constant" length}} <kbd>&#x279c;</kbd> 8
{{[ 1 + 1 ] even}} <kbd>&#x279c;</kbd> true
{{foreach "foo" | "bar"}}{{.}}{{/foreach}} <kbd>&#x279c;</kbd> foobar
</pre>

See more at [Pipe](Pipe).

## Number take precedence to object path

In previous version object path that looks like a number (e.g. `{{1}}`) at the start is evaluated as object path.
However it is changed that it must be forced to evaluate (e.g. `{{$1}}`).

## Reset input after special pipe function

Pipe after special pipe function `|`, `&&`, `||` and `[` are now reset.

This means that the next argument from the pipe will be evaluated as if
they were that very first argument from the pipe,
i.e. object path with fallback as pipe function.

See more at [Pipe](Pipe).

## Name visibility

In previous version the first segment of an object path is tested against
current object and globals only. 
Now it is tested first the current object, than way up to the root input object before
being tested on globals.

In short for most obvious benefits you can get values of object outside iteration context.

<pre>
{{flag}} <kbd>&#x279c;</kbd> true
{{foreach items}}
     {{if flag}} <kbd>&#x279c;</kbd> true
          {{.}}
     {{/if}}
{{/foreach}}
</pre>

See more at [Scope and name visibility](Scope-and-name-visibility).

## Scope

Values outside iteration or function argument are also visible now through
newly introduced special variables prefixed with `@`.

Something that would previously need:

<pre>
{{let _tmp $.}}
{{a any [ $. == $_tmp ]}}
</pre>

can be simplified to:

<pre>
{{a any [ == @1 ]}}
</pre>

See more at [Scope and name visibility](Scope-and-name-visibility).

