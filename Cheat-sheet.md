### Accessing value
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{prop}}</kbd></td><td>Property</td></tr>
<tr><td><kbd>{{obj.prop}}</kbd><br><kbd>{{obj.prop.val}}</kbd></td><td>Property of descendent object</td></tr>
<tr><td><kbd>{{arr.0}}</kbd></td><td>Array element</td></tr>
<tr><td><kbd>{{obj.$(name)}}</kbd></td><td>Evaluated property name</td></tr>
</table>


### Special variable
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{@0}}</kbd><br><kbd>{{.}}</kbd></td><td>Current object</td></tr>
<tr><td><kbd>{{@1}}</kbd><br><kbd>{{@2}}</kbd></td><td></td></tr>
<tr><td><kbd>{{_}}</kbd><br><kbd>{{@root}}</kbd></td><td></td></tr>
<tr><td><kbd>{{#}}</kbd><br><kbd>{{#key}}</kbd></td><td>Current key</td></tr>
<tr><td><kbd>{{##}}</kbd><br><kbd>{{#index}}</kbd></td><td>Current zero-based index</td></tr>
<tr><td><kbd>{{#count}}</kbd></td><td></td></tr>
<table>


### Flow control
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{if test1}} {{/if}}</kbd></td><td></td></tr>
<tr><td><kbd>{{if not test1}} {{/if}}</kbd></td><td></td></tr>
<tr><td><kbd>{{foreach arr}}  {{/foreach}}</kbd></td><td></td></tr>
<tr><td><kbd>{{foreach}}  {{/foreach}}</kbd></td><td></td></tr>
<tr><td><kbd>{{!comment}}</kbd></td><td></td></tr>
</table>


### Output control
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{&html}}</kbd></td><td></td></tr>
</table>


### Pipe
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{a + 1}}</kbd></td><td></td></tr>
<tr><td><kbd>{{+ 1}}</kbd></td><td></td></tr>
<tr><td><kbd>{{a 1 b 2 c 3}}</kbd></td><td></td></tr>
</table>


### Pipe argument
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{value + arg}}</kbd></td><td></td></tr>
<tr><td><kbd>{{value + $arg}}</kbd></td><td></td></tr>
<tr><td><kbd>{{value + "arg"}}</kbd></td><td></td></tr>
<tr><td><kbd>{{arr map [ prop ]}}</kbd></td><td></td></tr>
</table>


### Argument resolution
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{primitive + primitive}}</kbd><br><kbd>{{object + primitive}}</kbd><br><kbd>{{object + object}}</kbd></td><td></td></tr>
<tr><td><kbd>{{primitive + object}}</kbd></td><td></td></tr>
</table>


### Special pipe
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{arr1 &#124; arr2}}</kbd></td><td></td></tr>
<tr><td><kbd>{{a == 1 && a == 2}}</kbd></td><td></td></tr>
<tr><td><kbd>{{a == 1 &amp;&amp; [ a == 2 &#124;&#124; a == 3 ]}}</kbd></td><td></td></tr>
</table>


### Variables
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{let}}</kbd></td><td></td></tr>
<tr><td><kbd>{{as}}</kbd></td><td></td></tr>
</table>


### Comparison
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{==}}</kbd></td><td></td></tr>
<tr><td><kbd>{{!=}}</kbd></td><td></td></tr>
<tr><td><kbd>{{>}}</kbd></td><td></td></tr>
<tr><td><kbd>{{&lt;}}</kbd></td><td></td></tr>
<tr><td><kbd>{{>=}}</kbd></td><td></td></tr>
<tr><td><kbd>{{&lt;=}}</kbd></td><td></td></tr>
<tr><td><kbd>{{between}}</kbd></td><td></td></tr>
</table>


### Condition
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{or}}</kbd></td><td></td></tr>
<tr><td><kbd>{{choose}}</kbd></td><td></td></tr>
<tr><td><kbd>{{?}}</kbd></td><td></td></tr>
</table>


### String
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{concat}}</kbd></td><td></td></tr>
<tr><td><kbd>{{replace}}</kbd></td><td></td></tr>
<tr><td><kbd>{{substr}}</kbd></td><td></td></tr>
<tr><td><kbd>{{trim}}</kbd><br><kbd>{{trimstart}}</kbd><br><kbd>{{trimend}}</kbd></td><td></td></tr>
<tr><td><kbd>{{padstart}}</kbd><br><kbd>{{padend}}</kbd><br><kbd>{{removestart}}</kbd><br><kbd>{{removeend}}</kbd></td><td></td></tr>
<tr><td><kbd>{{cutbefore}}</kbd><br><kbd>{{cutbeforelast}}</kbd><br><kbd>{{cutafter}}</kbd><br><kbd>{{cutafterlast}}</kbd></td><td></td></tr>
<tr><td><kbd>{{split}}</kbd></td><td></td></tr>
<tr><td><kbd>{{repeat}}</kbd></td><td></td></tr>
<tr><td><kbd>{{upper}}</kbd><br><kbd>{{lower}}</kbd><br><kbd>{{ucfirst}}</kbd></td><td></td></tr>
</table>


### Math
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{max}}</kbd><br><kbd>{{min}}</kbd></td><td></td></tr>
<tr><td><kbd>{{round}}</kbd><br><kbd>{{floor}}</kbd><br><kbd>{{ceil}}</kbd></td><td></td></tr>
<tr><td><kbd>{{plus(+)}}</kbd><br><kbd>{{minus(-)}}</kbd><br><kbd>{{multiply(*)}}</kbd><br><kbd>{{divide(/)}}</kbd><br><kbd>{{mod(%)}}</kbd></td><td></td></tr>
</table>


### Iterable
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{join}}</kbd></td><td></td></tr>
<tr><td><kbd>{{keys}}</kbd></td><td></td></tr>
<tr><td><kbd>{{map}}</kbd></td><td></td></tr>
<tr><td><kbd>{{sort, sortby}}</kbd></td><td></td></tr>
<tr><td><kbd>{{reverse}}</kbd></td><td></td></tr>
<tr><td><kbd>{{where}}</kbd><br><kbd>{{first}}</kbd><br><kbd>{{any}}</kbd><br><kbd>{{all}}</kbd></td><td></td></tr>
<tr><td><kbd>{{sum}}</kbd></td><td></td></tr>
<tr><td><kbd>{{slice}}</kbd></td><td></td></tr>
<tr><td><kbd>{{unique}}</kbd></td><td></td></tr>
</table>


### Formatting
<table>
<tr><th width="250px">Expression</th><th width="800px">Description</th></tr>
<tr><td><kbd>{{:printf}}</kbd></td><td></td></tr>
<tr><td><kbd>{{:query}}</kbd></td><td></td></tr>
<tr><td><kbd>{{:date}}</kbd></td><td></td></tr>
</table>

