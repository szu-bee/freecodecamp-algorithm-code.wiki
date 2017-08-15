摧毁数组

金克斯的迫击炮！

实现一个摧毁(destroyer)函数，第一个参数是待摧毁的数组，其余的参数是待摧毁的值。

```javascript
function destroyer(arr) {
  const del = Array.from(arguments).slice(1);
  return arr.filter(e => del.indexOf(e) === -1);
}
```