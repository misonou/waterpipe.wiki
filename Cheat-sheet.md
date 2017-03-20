### Value access
<table>
<tr><td width="250px"><code>{{prop}}</code></td><td width="450px">Property or global variable</td></tr>
<tr><td width="250px"><code>{{obj.prop}}</code></td><td width="450px">Property of descendent object</td></tr>
<tr><td width="250px"><code>{{arr.0}}</code></td><td width="450px">Array element</td></tr>
<tr><td width="250px"><code>{{obj.$(name)}}</code></td><td width="450px">Evaluated property name</td></tr>
</table>


### Special variable
<table>
<tr><td width="250px"><code>{{@0}}</code><br><code>{{.}}</code></td><td width="450px">Current object or value</td></tr>
<tr><td width="250px"><code>{{@1}}</code> <code>{{@2}}</code>...</td><td width="450px">Object or value in outer scope</td></tr>
<tr><td width="250px"><code>{{@root}}</code><br><code>{{_}}</code></td><td width="450px">Object or value passed to waterpipe</td></tr>
<tr><td width="250px"><code>{{#key}}</code><br><code>{{#}}</code></td><td width="450px">Key of current iteration in <code>{{foreach}}</code></td></tr>
<tr><td width="250px"><code>{{#index}}</code><br><code>{{##}}</code></td><td width="450px">Zero-based index of current iteration in <code>{{foreach}}</code></td></tr>
<tr><td width="250px"><code>{{#count}}</code></td><td width="450px">Total iteration count in <code>{{foreach}}</code></td></tr>
</table>

> **Note:** Shorthand `.`, `_`, `#` and `##` must be in evaluated mode (`$.`, `$_`, `&#` and `&##`) when placing for argument.

### Flow control
<table>
<tr><td width="250px"><code>{{if exp}}{{/if}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{if not exp}}{{/if}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{foreach arr}}{{/foreach}}</code></td><td width="450px">Iterating object or array</td></tr>
<tr><td width="250px"><code>{{foreach}}{{/foreach}}</code></td><td width="450px">Iterating current object or array</td></tr>
</table>


### Output
<table>
<tr><td width="250px"><code>{{&amp;html}}</code></td><td width="450px">Turn off HTML character escaping<br><code>{{html}}</code><kbd>⇒</kbd><code>&amp;lt;p&amp;gt;&amp;lt;/p&amp;gt;</code><br><code>{{&html}}</code><kbd>⇒</kbd><code>&lt;p&gt;&lt;/p&gt;</code></td></tr>
<tr><td width="250px"><code>{{objOrArray}}</code></td><td width="450px">Object is output as JSON<br><code>{{&obj}}</code><kbd>⇒</kbd><code>{"prop":true,"arr":[1,2,3]}</code></td></tr>
<tr><td width="250px"><code>{{!comment}}</code></td><td width="450px">Comment</td></tr>
</table>


### Pipe
<table>
<tr><td width="250px"><code>{{value + 1}}</code></td><td width="450px">Call <code>+</code> with argument <code>1</code> on input <code>value</code></td></tr>
<tr><td width="250px"><code>{{+ 1}}</code></td><td width="450px">Call pipe on current object or value in case has no name collision</td></tr>
<tr><td width="250px"><code>{{value + 1 / 2}}</code></td><td width="450px">Chaining pipes (left-to-right evaluation)</td></tr>
<tr><td width="250px"><code>{{value + [ 1 / 2 ]}}</code></td><td width="450px">Pipe as argument</td></tr>
<tr><td width="250px"><code>{{arr map [ prop ]}}</code></td><td width="450px">Call pipe with function argument</td></tr>
<tr><td width="250px"><code>{{[ arr where even ] length}}</code></td><td width="450px">Pipe as input</td></tr>
</table>


### Argument resolution
<table>
<tr><td width="250px"><code>{{value + 1}}</code><br><code>{{value == true}}</code><br><code>{{value == undefined}}</code><br><code>{{value == null}}</code></td><td width="450px">Numerals, booleans, `undefined` and `null` are always as is</td></tr>
<tr><td width="250px"><code>{{value + arg}}</code></td><td width="450px">Auto mode: if failed to evaluate `arg` treat as string</td></tr>
<tr><td width="250px"><code>{{value + $arg}}</code><br><code>{{value + $1}}</code></td><td width="450px">Forced evaluation on expression `arg`</td></tr>
<tr><td width="250px"><code>{{value + "arg"}}</code></td><td width="450px">Forced constant value</td></tr>
<tr><td width="250px"><code>{{value + value}}</code><br><code>{{object + value}}</code><br><code>{{object + object}}</code></td><td width="450px">`value` and `object` evaluated in auto mode</td></tr>
<tr><td width="250px"><code>{{value + object}}</code></td><td width="450px">`object` treated as string in auto mode</td></tr>
</table>


### Special pipe
<table>
<tr><td width="250px"><code>{{arr1 | arr2}}</code></td><td width="450px">Concatenates arrays or values into new array</td></tr>
<tr><td width="250px"><code>{{e1 &amp;&amp; e2}}</code><br><code>{{e1 || e2}}</code><br><code>{{e1 &amp;&amp; [ e2 || e3 ]}}</code></td><td width="450px">Boolean logic</td></tr>
</table>


### Variables
<table>
<tr><td width="250px"><code>{{let name value}}</code></td><td width="450px">Save <code>value</code> to global variable named <code>name</code></td></tr>
<tr><td width="250px"><code>{{value as name}}</code></td><td width="450px">Save <code>value</code> to global variable named <code>name</code> and output the value</td></tr>
</table>


### Comparison
<table>
<tr><td width="250px"><code>{{a == b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a != b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a > b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a &lt; b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a >= b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a &lt;= b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a between 0 100}}</code></td><td width="450px"></td></tr>
</table>


### Condition
<table>
<tr><td width="250px"><code>{{a or b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a choose yes no}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{? a yes no}}</code></td><td width="450px"></td></tr>
</table>


### String
<table>
<tr><td width="250px"><code>{{a concat b}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{replace}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{a substr 0 2}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{trim}}</code><br><code>{{trimstart}}</code><br><code>{{trimend}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{padstart}}</code><br><code>{{padend}}</code><br><code>{{removestart}}</code><br><code>{{removeend}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{cutbefore}}</code><br><code>{{cutbeforelast}}</code><br><code>{{cutafter}}</code><br><code>{{cutafterlast}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{split}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{repeat}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{upper}}</code><br><code>{{lower}}</code><br><code>{{ucfirst}}</code></td><td width="450px"></td></tr>
</table>


### Math
<table>
<tr><td width="250px"><code>{{max}}</code><br><code>{{min}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{round}}</code><br><code>{{floor}}</code><br><code>{{ceil}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{plus(+)}}</code><br><code>{{minus(-)}}</code><br><code>{{multiply(*)}}</code><br><code>{{divide(/)}}</code><br><code>{{mod(%)}}</code></td><td width="450px"></td></tr>
</table>


### Iterable
<table>
<tr><td width="250px"><code>{{join}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{keys}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{map}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{sort, sortby}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{reverse}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{where}}</code><br><code>{{first}}</code><br><code>{{any}}</code><br><code>{{all}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{sum}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{slice}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{unique}}</code></td><td width="450px"></td></tr>
</table>


### Formatting
<table>
<tr><td width="250px"><code>{{:printf}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{:query}}</code></td><td width="450px"></td></tr>
<tr><td width="250px"><code>{{:date}}</code></td><td width="450px"></td></tr>
</table>

