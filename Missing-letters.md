从传递进来的字母序列中找到缺失的字母并返回它。

如果所有字母都在序列中，返回 undefined。

```javascript
function fearNotLetter(str) {
  const len = str.length;
  const first = str.charCodeAt(0);
  const last = str.charCodeAt(len - 1);
  
  if (last - first + 1 === len) {
    return undefined;
  }
  
  let completeSum = 0;
  for (let i = first; i <= last; i++) {
    completeSum += i;
  }
  
  const currentSum = Array.prototype.reduce.call(str, (pre, cur) => 
                       pre + str.charCodeAt(str.indexOf(cur)), 0);
  
  return String.fromCharCode(completeSum - currentSum);
}
```