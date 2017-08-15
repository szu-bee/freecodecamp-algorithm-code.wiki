过滤数组假值

（真假美猴王）

删除数组中的所有假值。

在JavaScript中，假值有false、null、0、""、undefined 和 NaN。

```javascript
function bouncer(arr) {
  return arr.filter(e => !!e);
}
```