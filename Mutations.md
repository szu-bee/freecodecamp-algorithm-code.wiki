比较字符串

（蛤蟆可以吃队友，也可以吃对手）

如果数组第一个字符串元素包含了第二个字符串元素的所有字符，函数返回true。

举例，["hello", "Hello"]应该返回true，因为在忽略大小写的情况下，第二个字符串的所有字符都可以在第一个字符串找到。

["hello", "hey"]应该返回false，因为字符串"hello"并不包含字符"y"。

["Alien", "line"]应该返回true，因为"line"中所有字符都可以在"Alien"找到。

```javascript
function mutation(arr) {
  // 去重后的数组
  const dedupArr = arr.map(e =>
    Array.from(new Set(e.toLowerCase().split(''))));
  
  const first = dedupArr[0];
  const second = dedupArr[1];
  
  if (first.length < second.length) return false;
  
  for (var i = 0; i < second.length; i++) {
    if (first.indexOf(second[i]) === -1) {
      return false;
    }
  }
  return true;
}
```