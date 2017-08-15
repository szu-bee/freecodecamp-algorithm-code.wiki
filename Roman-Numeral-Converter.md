将给定的数字转换成罗马数字。

所有返回的 罗马数字 都应该是大写形式。

参考资料：http://www.mathsisfun.com/roman-numerals.html

```javascript
function convert(num) {
  const roman = {
    'M': 1000,
    'CM': 900,
    'D': 500,
    'CD': 400,
    'C': 100,
    'XC': 90,
    'L': 50,
    'XL': 40,
    'X': 10,
    'IX': 9,
    'V': 5,
    'IV': 4,
    'I': 1
  };
  
  let result = '';
  for (let key of Object.keys(roman)) {
    const freq = Math.floor(num / roman[key]);
    num -= freq * roman[key];
    result += key.repeat(freq);
  }

  return result;
}
```