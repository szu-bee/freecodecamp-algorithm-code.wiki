求小于等于给定数值的质数之和。

只有 1 和它本身两个约数的数叫质数。例如，2 是质数，因为它只能被 1 和 2 整除。1 不是质数，因为它只能被自身整除。

给定的数不一定是质数。

```js
function sumPrimes(num) {
  function isPrime(n) {
    for (let i = 2; i <= Math.sqrt(n); i++) {
      if (n % i === 0) {
        return false;
      }
    }
    return true;
  }
  
  let arr = [];
  for (let i = 2; i <= num; i++) {
    if (isPrime(i)) {
      arr.push(i);
    }
  }
  
  return arr.reduce((acc, val) => acc + val);
}
```