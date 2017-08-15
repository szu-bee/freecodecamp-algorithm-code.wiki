把指定的字符串翻译成 pig latin。

Pig Latin 把一个英文单词的第一个辅音或辅音丛（consonant cluster）移到词尾，然后加上后缀 "ay"。

如果单词以元音开始，你只需要在词尾添加 "way" 就可以了。

```javascript
function translate(str) {
  if (/^[aeiou]/i.test(str)) {
    return str + 'way';
  }
  
  let arr = str.split('');
  let subIndex = 0;
  let tempArr = [];

  for (let i = 0; i < arr.length; i++) {
    if (/[aeiou]/i.test(arr[i])) {
      subIndex = i;
      break;
    }
    tempArr.push(arr[i]);
  }

  return str.substr(subIndex) + tempArr.join('') + 'ay';
}
```