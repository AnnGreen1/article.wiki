# 你应该知道的 7 种 JavaScript 错误类型

[mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247498226&idx=2&sn=20e1f3259f4794b6c3b6c3aca44bb4a0&chksm=fc7eb7a9cb093ebf85ef0aa93a9bffb6eafe6319945a03c180bf28fbbbd068cc9eee19e2f0a7&mpshare=1&scene=1&srcid=05186ZiIsPV7PUJgtjAZIfrI&sharer_sharetime=1652877238763&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)CUGGZ 前端充电宝

在使用 JavaScript 时，我们可能会遇到各种各样的错误，那你知道 JavaScript 常见的错误类型有哪些吗？下面就来看看 JavaScript 中常见的错误类型。

## 1\. SyntaxError

SyntaxError 表示语法错误。当错误的使用已经预定义的语法时会抛出此错误。

![](https://image.cubox.pro/article/2022051809423855100/91210.jpg)

## 2\. TypeError

TypeError 表示类型错误。当值不是预期数据类型、调用无效方法时都会抛出此错误。

![](https://image.cubox.pro/article/2022051809423815940/98176.jpg)

## 3\. ReferenceError

ReferenceError 表示引用错误。当找不到变量的引用、在变量作用域范围之外使用变量、使用未声明的变量时、在暂时性死区期间使用变量时都会抛出此错误。

![](https://image.cubox.pro/article/2022051809423850632/51915.jpg)

## 4\. RangeError

RangeError 表示范围错误。将变量设置在其限定的范围之外、将值传递给超出范围的方法、调用一个不会结束的递归函数时就会抛出此错误。

![](https://image.cubox.pro/article/2022051809423861379/62722.jpg)

## 5\. URIError

URIError 表示 URI 错误。当 URI 的编码和解码出现问题时，会抛出 URIError。JavaScript 中的 URI 操作函数包括：`decodeURI`、`decodeURIComponent` 等。如果使用了错误的参数（无效字符），就会抛出 URIError。

![](https://image.cubox.pro/article/2022051809423829712/94042.jpg)

## 6\. EvalError

EvalError 表示 Eval 错误。当 `eval()` 函数调用发生错误时，会抛出 EvalError。不过，当前的 JavaScript 引擎或 ECMAScript 规范不再抛出此错误。但是，为了向后兼容，它仍然是存在的。

## 7\. InternalError

InternalError 表示内部错误。当 JavaScript 引擎上的工作负载突然激增时，会抛出此错误。当有太多数据需要处理时，工作量就会激增，比如函数调用包含过多的递归或者过多的switch case时。

**注意：** 现代 JavaScript 中不会抛出 EvalError 和 InternalError 错误。

[查看原网页: mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247498226&idx=2&sn=20e1f3259f4794b6c3b6c3aca44bb4a0&chksm=fc7eb7a9cb093ebf85ef0aa93a9bffb6eafe6319945a03c180bf28fbbbd068cc9eee19e2f0a7&mpshare=1&scene=1&srcid=05186ZiIsPV7PUJgtjAZIfrI&sharer_sharetime=1652877238763&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)