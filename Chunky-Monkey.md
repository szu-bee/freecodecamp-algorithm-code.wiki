猴子吃香蕉, 分割数组

（猴子吃香蕉可是掰成好几段来吃哦）

把一个数组arr按照指定的数组大小size分割成若干个数组块。

例如:chunk([1,2,3,4],2)=[[1,2],[3,4]];

chunk([1,2,3,4,5],2)=[[1,2],[3,4],[5]];

```javascript
function chunk(arr, size) {
  let tempArr = [];
  
  for (let i = 0; i < arr.length; i += size) {
    tempArr.push(arr.slice(i, i + size));
  }
  
  return tempArr;
}
```