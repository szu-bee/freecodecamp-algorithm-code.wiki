找出最长单词

在句子中找出最长的单词，并返回它的长度。

函数的返回值应该是一个数字。

```javascript
function findLongestWord(str) {
  const sortedStrLens = str.split(' ')
                           .map(e => e.length)
                           .sort((a, b) => b - a);
  return sortedStrLens[0];
}
```