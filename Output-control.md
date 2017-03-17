By default all outputs are HTML-encoded. To avoid encoded outputs, prepend an ampersand character (`&`) before the object path.

```javascript
Input:
    { string: "<b>This is HTML.</b>" }

{{string}} -> "&lt;b&gt;This is HTML.&lt;/b&gt;"
{{&string}} -> "<b>This is HTML.</b>"
```