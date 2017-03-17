
#### `max`, `min`

```javascript
Input:
    { value: 100 }

{{value max 10}} -> "10"
{{value max 1000}} -> "100"
{{value min 10}} -> "100"
{{value min 1000}} -> "1000"
```

#### `round`, `floor`, `ceil`

```javascript
Input:
    { value: 10.4 }

{{value round}} -> "10"
{{value floor}} -> "10"
{{value ceil}} -> "11"
```

#### `plus`(`+`), `minus`(`-`), `multiply`(`*`), `divide`(`/`), `mod`(`%`)

```javascript
Input:
    { value: 1 }

{{value + 1}} -> "2"
{{value - 1}} -> "0"
{{value * 2}} -> "2"
{{value / 2}} -> "0.5"
{{value % 1}} -> "1"
```