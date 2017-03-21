
A pipe function is simply a normal function declared on `waterpipe.pipes`. The first argument is the piped value; while the remaining arguments are taken from the pipe.

```javascript
waterpipe.pipes.bark = function (name, pet) {
	return name + '\'s ' + pet + ' barks!';
};
```
<pre>
{{name}} <kbd>&#x279c;</kbd> John
{{pet}} <kbd>&#x279c;</kbd> dog
{{name bark pet}} <kbd>&#x279c;</kbd> John's dog barks!
</pre>