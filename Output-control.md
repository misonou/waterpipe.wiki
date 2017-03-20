By default all outputs are HTML-encoded. To avoid encoded outputs, prepend an ampersand character (`&`) before the object path.

```javascript
// input object
{ string: "<b>This is HTML.</b>" }
```

`{{string}}` <kbd>&#x279c;</kbd> `&lt;b&gt;This is HTML.&lt;/b&gt;`<br>
`{{&string}}` <kbd>&#x279c;</kbd> `<b>This is HTML.</b>`