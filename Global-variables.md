For an object path if the first segment is not a property name on the current object or any visible objects in the stack, it will be evaluated against the visible global objects.

You can define global variables when calling `waterpipe()` or on the super global `waterpipe.globals`:

```javascript
// define global variables when calling `waterpipe()`
waterpipe(template, data, {
    globals: {
        myGlobal: 'foobar'
    }
});

// define variables on the super global `waterpipe.globals`
waterpipe.globals.myGlobal = 'foobar';
```

> **Note:** Variables defined on `waterpipe.globals` will be shared across all template interpolation.