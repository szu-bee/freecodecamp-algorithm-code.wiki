使用给定的参数对句子执行一次查找和替换，然后返回新句子。

第一个参数是将要对其执行查找和替换的句子。

第二个参数是将被替换掉的单词（替换前的单词）。

第三个参数用于替换第二个参数（替换后的单词）。

注意：替换时保持原单词的大小写。例如，如果你想用单词 "dog" 替换单词 "Book" ，你应该替换成 "Dog"。

```javascript
function myReplace(str, before, after) {
  let temp = '';
  
  if (/^[A-Z]/.test(before)) {
    temp += after.split('')[0].toString().toUpperCase() + 
            after.split('').splice(1).join('');
  } else {
    temp = after;
  }
  
  return str.replace(before, temp);
}
```