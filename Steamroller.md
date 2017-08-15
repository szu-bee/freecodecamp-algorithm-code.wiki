对嵌套的数组进行扁平化处理。你必须考虑到不同层级的嵌套。

```js
function steamroller(arr) {
  return arr.reduce((acc, cur) => 
                    acc.concat(Array.isArray(cur) ? 
                               steamroller(cur) : cur),
                    []);
}
```