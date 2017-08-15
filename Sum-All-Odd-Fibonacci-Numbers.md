给一个正整数num，返回小于或等于num的斐波纳契奇数之和。

斐波纳契数列中的前几个数字是 1、1、2、3、5 和 8，随后的每一个数字都是前两个数字之和。

例如，sumFibs(4)应该返回 5，因为斐波纳契数列中所有小于4的奇数是 1、1、3。

提示：此题不能用递归来实现斐波纳契数列。因为当num较大时，内存会溢出，推荐用数组来实现。

> - fibonacci函数可以用动态规划的思想实现，数据量大的时候可以减少大量运算步骤，具体实现见[我的博客](http://szubee.cn/2017/08/01/%E6%96%90%E6%B3%A2%E9%82%A3%E5%A5%91%E6%95%B0%E5%88%97%E5%8F%8A%E5%85%B6%E4%BC%98%E5%8C%96/)。
> - 根据函数式编程的思想，fibonacci函数另外实现，我们不必关心fibonacci函数的具体实现，只要调用它就好了。
> - 本题有个关键点容易忽略：小于或等于num。题目的测试数据大小达到了百万，如果在从１到num的遍历中没有任何终止条件，只是简单将`fibVal <= num`作为将该fibVal加入数组的一个条件，那么，当`fibVal > num`时，后面可能多了很多次无意义的循环，而这些循环耗时太长会导致数据太大时运行时间过长（放到浏览器上跑会使浏览器崩溃~）。
因此，我将`if (fibVal > num) break;`作为循环的终止条件，解决了这个问题。

```javascript
function sumFibs(num) {
  function fib(n) {
    let [a, b] = [1, 0];
    while (n--) {
      [a, b] = [a + b, a];
    }
    return b;
  }

  let temp = [];
  for (let i = 1; i <= num; i++) {
    let fibVal = fib(i);

    if (fibVal > num) {
      break;
    }

    if ((fibVal % 2 !== 0)) {
      temp.push(fibVal);
    }
  }

  return temp.reduce((acc, val) => acc + val, 0);
}
```