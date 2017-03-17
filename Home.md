## Topic

1. [Template reference](Template-reference.md)
   - [Object path](Object-path.md)
   - [Global variables](Global-variables.md)
   - [Pipe](Pipe.md)
   - [Flow control](Flow-control.md)
   - [Output control](Output-control.md)
   - [Template inclusion](Template-inclusion.md)
   - [Comment](Comment.md)
1. [Function reference](Function-reference.md)
   - [Control functions](Control-functions.md)
   - [Variable functions](Variable-functions.md)
   - [Comparison functions](Comparison-functions.md)
   - [Conditional functions](Conditional-functions.md)
   - [Iterable functions](Iterable-functions.md)
   - [Math functions](Math-functions.md)
   - [String functions](String-functions.md)
   - [Formatting functions](Formatting-functions.md)
1. [Writing custom function](Writing-custom-function.md)
   - [Variadic function](Variadic-function.md)
   - [Wildcard function](Wildcard-function.md)

## Installation

The library is a UMD-module that support browsers, AMD and Node.js.

For simplest case in HTML, include using `<script>` tags:

```html
<script type="text/javascript" src="waterpipe.js"></script>
<!-- Register additional pipe function --> 
<script type="text/javascript" src="waterpipe.format.js"></script>
```

For Node.js, use `require()` and optionally `with` additional pipe functions:

```javascript
var waterpipe = require('waterpipe');
var waterpipe = require('waterpipe').with('format'); // Register additional pipe function
```

## Usage

```javascript
waterpipe('The value is {{value}}.', { value: 1 }); // The value is 1.
```

### Options

```javascript
{
    // true to output DOM objects instead of a string
    // see the section "Contextified DOM Output"
    html: false,

    // global variables that are available anywhere in the template
    // variables declared here will override those in waterpipe.globals
    globals: {}
}
```
