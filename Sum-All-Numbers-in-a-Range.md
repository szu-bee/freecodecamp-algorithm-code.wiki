我们会传递给你一个包含两个数字的数组。返回这两个数字和它们之间所有数字的和。

最小的数字并非总在最前面。

```javascript
function sumAll(arr) {
  const min = Math.min(...arr);
  const max = Math.max(...arr);
  /* 直接公式法 
   * return (min + max) * (max - min + 1) / 2;
   */
  let temp = [];
  for (let i = min; i <= max; i++) {
    temp.push(i);
  }
  
  return temp.reduce((pre, cur) => pre + cur);
}
```