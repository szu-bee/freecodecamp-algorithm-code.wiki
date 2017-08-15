截断数组

返回一个数组被截断n个元素后还剩余的元素，截断从索引0开始。

```javascript
function slasher(arr, howMany) {
  return arr.splice(howMany, arr.length).slice(0);
}
```