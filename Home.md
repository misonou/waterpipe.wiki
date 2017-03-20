## Topics

1. **[Template reference](Template-reference)**
   - [Object path](Object-path)
   - [Global variables](Global-variables)
   - [Pipe](Pipe)
   - [Flow control](Flow-control)
   - [Output control](Output-control)
   - [Template inclusion](Template-inclusion)
   - [Comment](Comment)

1. **[Pipe reference](Pipe-reference)**
   - [Control functions](Control-functions)
   - [Variable functions](Variable-functions)
   - [Comparison functions](Comparison-functions)
   - [Conditional functions](Conditional-functions)
   - [Iterable functions](Iterable-functions)
   - [Math functions](Math-functions)
   - [String functions](String-functions)
   - [Formatting functions](Formatting-functions)

1. **[Writing custom function](Writing-custom-function)**
   - [Static function](Static-function)
   - [Variadic function](Variadic-function)
   - [Wildcard function](Wildcard-function)

1. **[Cheat sheet](Cheat-sheet)**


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
