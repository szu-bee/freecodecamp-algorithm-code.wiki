传入二进制字符串，翻译成英语句子并返回。

二进制字符串是以空格分隔的。

```js
function binaryAgent(str) {
  return str.split(' ')
            .map(item => 
                 String.fromCharCode(parseInt(item, 2)))
            .join('');
}
```