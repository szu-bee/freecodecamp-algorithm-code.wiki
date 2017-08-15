数组排序并找出元素索引

我身在何处？

先给数组排序，然后找到指定的值在数组的位置，最后返回位置对应的索引。

举例：where([1,2,3,4], 1.5) 应该返回 1。因为1.5插入到数组[1,2,3,4]后变成[1,1.5,2,3,4]，而1.5对应的索引值就是1。

同理，where([20,3,5], 19) 应该返回 2。因为数组会先排序为 [3,5,20]，19插入到数组[3,5,20]后变成[3,5,19,20]，而19对应的索引值就是2。

```javascript
function where(arr, num) {
  arr = arr.sort((a, b) => a - b);
  const len = arr.length;
  
  if (num > arr[len - 1]) return len;
  
  for (let i = 0; i < len; i++) {
    if (num === arr[i]) return i;
    if (num > arr[i] && num <= arr[i + 1]) return i + 1;
  }
}
```