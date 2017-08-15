句中单词首字母大写

确保字符串的每个单词首字母都大写，其余部分小写。

像'the'和'of'这样的连接符同理。

```javascript
function titleCase(str) {
  const temp = str.split(' ').map(e => {
    const cap = e.split('')[0].toUpperCase();
    let tail = '';
    
    for (let i = 1; i < e.length; i++) {
      tail += e.split('')[i].toLowerCase();
    }
    return cap + tail;
  });
  
  return temp.join(' ');
}
```