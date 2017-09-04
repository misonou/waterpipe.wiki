By default all evaluated outputs are HTML-encoded. To avoid encoded outputs, prepend an ampersand character (`&`) before the object path.

<pre>
{{html}} <kbd>&#x279c;</kbd> &amp;lt;b&amp;gt;This is HTML.&amp;lt;/b&amp;gt;
{{&amp;html}} <kbd>&#x279c;</kbd> &lt;b>This is HTML.&lt;/b>
</pre>