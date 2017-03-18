

| Expression | Description
| - | - |
| **Accessing value**  ||
| `{{prop}}` | Property |
| `{{obj.prop}}`<br>`{{obj.prop.val}}` | Property of descendent object |
| `{{arr.0}}` | Array element |
| `{{obj.$(name)}}` | Evaluated property name |
| **Special variable** ||
| `{{@0}}`, `{{.}}` | Current object |
| `{{@1}}`, `{{@2}}`, ... ||
| `{{_}}`, `{{@root}}`||
| `{{#}}`, `{{#key}}` | Current key |
| `{{##}}`, `{{#index}}` | Current zero-based index |
| `{{#count}}` ||
| **Flow control** ||
| `{{if test1}} {{/if}}` ||
| `{{if not test1}} {{/if}}` ||
| `{{foreach arr}}  {{/foreach}}` ||
| `{{foreach}}  {{/foreach}}` ||
| `{{!comment}}` ||
| **Output control** ||
| `{{&html}}` ||
| **Pipe** ||
| `{{a + 1}}` ||
| `{{+ 1}}` ||
| `{{a 1 b 2 c 3}}` ||
| **Pipe argument** ||
| `{{value + arg}}` ||
| `{{value + $arg}}` ||
| `{{value + "arg"}}` ||
| `{{arr map [ prop ]}}` ||
| **Argument resolution** ||
| `{{primitive + primitive}}`<br>`{{object + primitive}}`<br>`{{object + object}}` ||
| `{{primitive + object}}` ||
| **Special pipe** ||
| <code>{{arr1 &#124; arr2}}</code> ||
| `{{a == 1 && a == 2}}`||
| <code>{{a == 1 &amp;&amp; [ a == 2 &#124;&#124; a == 3 ]}}</code> ||
| **Variables** ||
| `{{let}}` ||
| `{{as}}` ||
| **Comparison** ||
| `{{==}}` ||
| `{{!=}}` ||
| `{{>}}` ||
| `{{<}}` ||
| `{{>=}}` ||
| `{{<=}}` ||
| `{{between}}` ||
| **Condition** ||
| `{{or}}` ||
| `{{choose}}` ||
| `{{?}}` ||
| **String** ||
| `{{concat}}` ||
| `{{replace}}` ||
| `{{substr}}` ||
| `{{trim}}`<br>`{{trimstart}}`<br>`{{trimend}}` ||
| `{{padstart}}`<br>`{{padend}}`<br>`{{removestart}}`<br>`{{removeend}}` ||
| `{{cutbefore}}`<br>`{{cutbeforelast}}`<br>`{{cutafter}}`<br>`{{cutafterlast}}` ||
| `{{split}}` ||
| `{{repeat}}` ||
| `{{upper}}`<br>`{{lower}}`<br>`{{ucfirst}}` ||
| **Math** ||
| `{{max}}`<br>`{{min}}` ||
| `{{round}}`<br>`{{floor}}`<br>`{{ceil}}` ||
| `{{plus(+)}}`<br>`{{minus(-)}}`<br>`{{multiply(*)}}`<br>`{{divide(/)}}`<br>`{{mod(%)}}` ||
| **Iterable** ||
| `{{join}}` ||
| `{{keys}}` ||
| `{{map}}` ||
| `{{sort, sortby}}` ||
| `{{reverse}}` ||
| `{{where}}`<br>`{{first}}`<br>`{{any}}`<br>`{{all}}` ||
| `{{sum}}` ||
| `{{slice}}` ||
| `{{unique}}` ||
| **Formatting** ||
| `{{:printf}}` ||
| `{{:query}}` ||
| `{{:date}}` ||

