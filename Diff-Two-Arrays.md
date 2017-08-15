比较两个数组，然后返回一个新数组，该数组的元素为两个给定数组中所有独有的数组元素。换言之，返回两个数组的差异。

```javascript
function diff(arr1, arr2) {
  arr1 = Array.from(new Set(arr1));
  arr2 = Array.from(new Set(arr2));
  
  let temp = [];
  
  for (let i = 0; i < arr1.length; i++) {
    if (arr2.indexOf(arr1[i]) === -1) {
      temp.push(arr1[i]);
    }
  }
  
  for (let i = 0; i < arr2.length; i++) {
    if (arr1.indexOf(arr2[i]) === -1) {
      temp.push(arr2[i]);
    }
  }
  
  return temp;
}
```