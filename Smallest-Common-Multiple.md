找出能被两个给定参数和它们之间的连续数字整除的最小公倍数。

范围是两个数字构成的数组，两个数字不一定按数字顺序排序。

例如对 1 和 3 —— 找出能被 1 和 3 和它们之间所有数字整除的最小公倍数。

```js
function smallestCommons(arr) {
  const min = Math.min(arr[0], arr[1]);
  const max = Math.max(arr[0], arr[1]);
  
  let newArr = [];
  for (let i = min; i <= max; i++) {
    newArr.push(i);
  }
  
  // 求两数的最小公倍数
  function scm(a, b) {
    const bigger = Math.max(a, b);
    for (let i = bigger; i <= a * b; i++) {
      if (i % a === 0 && i % b === 0) {
        return i;
      }
    }
  }
  
  return newArr.reduce((a, b) => scm(a, b));
}
```

或用两数之积除以最大公约数得出最小公倍数：

```js
// 求两数的最大公约数
  function gcd(a, b) {
    return a === 0 ? b : gcd(b % a, a);
  }

  return newArr.reduce((a, b) => a * b / gcd(a, b));
}
```