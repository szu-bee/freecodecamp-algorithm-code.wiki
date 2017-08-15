将字符串中的字符 &、<、>、" （双引号）, 以及 ' （单引号）转换为它们对应的 HTML 实体。

参考资料：https://dev.w3.org/html5/html-author/charref

```js
function convert(str) {
  const entityMap = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&apos;'
  };

  return [].map.call(str, char => entityMap[char] || char).join('');
}
```