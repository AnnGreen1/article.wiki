# 专业前端怎么使用console?

[mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzA5MTI0ODUzNQ==&mid=2652957058&idx=1&sn=6b27cd1b0b624ca531a5208e7ba23592&chksm=8bab0b7abcdc826c0306ed3dac96ac9eebdd6b92bd9b335b9ca905d706151bf0b1e6f8a073bd&mpshare=1&scene=1&srcid=03150sxXBxwbmSBJimDcOIlU&sharer_sharetime=1647338895498&sharer_shareid=fbdc28974f82d11978fe22937fff8a6a#rd)前端教程

学习前端开发时，几乎最先学习的就是`console.log()`。-

毕竟多数人的第一行代码都是：`console.log('Hello World');`

`console`对象提供了对于浏览器调试控制台的访问，可以从任何全局对象中访问到console对象。

灵活运用`console`对象所提供的方法，可以让开发变得更简单。

## 最常见的控制台方法：

    console.log()– 打印内容的通用方法。console.info()– 打印资讯类说明信息。console.debug()– 在控制台打印一条 "debug" 级别的消息。console.warn()– 打印一个警告信息。console.error()– 打印一条错误信息。复制代码

![](https://image.cubox.pro/article/2022030114075536842/16111.jpg)

## console.log()写css

![](https://image.cubox.pro/article/2022030114075599311/31849.jpg)

## console.log() 使用参数

![](https://image.cubox.pro/article/2022030114075568796/14984.jpg)

## console.clear();

用于清除控制台信息。

![](https://image.cubox.pro/article/2022030114075515150/24741.jpg)

## console.count(label);

输出`count()`被调用的次数，可以使用一个参数`label`。演示如下：

    var user = "";function greet() {  console.count(user);  return "hi " + user;}user = "bob";greet();user = "alice";greet();greet();console.count("alice");复制代码

输出

![](https://image.cubox.pro/article/2022030114075585138/49112.jpg)

## console.dir()

使用`console.dir()`可以打印对象的属性，在控制台中逐级查看对象的详细信息。

![](https://image.cubox.pro/article/2022030114075525663/97866.jpg)

## console.memory

`console.memory`是一个属性，而不是方法，使用memory属性用来检查内存信息。

![](https://image.cubox.pro/article/2022030114075575252/37205.jpg)

## console.time() 和 console.timeEnd()

*   `console.time()`– 使用输入参数的名称启动计时器。在给定页面上最多可以同时运行 10,000 个计时器。
    
*   `console.timeEnd()`– 停止指定的计时器并记录自启动以来经过的时间（以毫秒为单位）。
    

![](https://image.cubox.pro/article/2022030114075567939/86929.jpg)

## console.assert()

如果断言为假，将错误信息写入控制台，如果为真，无显示。

![](https://image.cubox.pro/article/2022030114075531685/91748.jpg)

## console.trace();

`console.trace()`方法将堆栈跟踪输出到控制台。

![](https://image.cubox.pro/article/2022030114075577587/70299.jpg)

## console.table();

在`console`中还可以打印表格

![](https://image.cubox.pro/article/2022030114075524296/41538.jpg)

![](https://image.cubox.pro/article/2022030114075565757/50578.jpg)

## 打印Html元素

![](https://image.cubox.pro/article/2022030114075564085/50676.jpg)

## console.group() 和 console.groupEnd()

在控制台上创建一个新的分组，随后输出到控制台上的内容都会被添加到一个锁进，表示该内容属于当前分组，知道调用`console.groupEnd()`之后，当前分组结束。

![](https://image.cubox.pro/article/2022030114075566620/79657.jpg)

来自：正经程序员

https://juejin.cn/post/7065856171436933156

祝 您:2022 年暴富！万事如意！

点赞和在看就是最大的支持,![](https://image.cubox.pro/article/2021072111500563803/26026.jpg)比心❤️![](https://image.cubox.pro/article/2021072111500563803/26026.jpg)

[查看原网页: mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzA5MTI0ODUzNQ==&mid=2652957058&idx=1&sn=6b27cd1b0b624ca531a5208e7ba23592&chksm=8bab0b7abcdc826c0306ed3dac96ac9eebdd6b92bd9b335b9ca905d706151bf0b1e6f8a073bd&mpshare=1&scene=1&srcid=03150sxXBxwbmSBJimDcOIlU&sharer_sharetime=1647338895498&sharer_shareid=fbdc28974f82d11978fe22937fff8a6a#rd)