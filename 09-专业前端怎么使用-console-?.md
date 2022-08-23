# 专业前端怎么使用 console ?

[mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzA5NjUxMTM2MQ==&mid=2247490766&idx=1&sn=7186887d48aac46a115586b55c97f49d&chksm=90afa820a7d821367f61800014753275237b28df12294328331cbfdfae5fa24af6358ad35094&mpshare=1&scene=1&srcid=03237ByXHqVwMhZGTjMujQsA&sharer_sharetime=1648012407920&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)大前端技术之路

学习前端开发时，几乎最先学习的就是`console.log()`。-

毕竟多数人的第一行代码都是：`console.log('Hello World');`

`console`对象提供了对于浏览器调试控制台的访问，可以从任何全局对象中访问到console对象。

灵活运用`console`对象所提供的方法，可以让开发变得更简单。

## 最常见的控制台方法：

    console.log()– 打印内容的通用方法。console.info()– 打印资讯类说明信息。console.debug()– 在控制台打印一条 "debug" 级别的消息。console.warn()– 打印一个警告信息。console.error()– 打印一条错误信息。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfSJbzAiaUDjwGDyohkgkMgxGFPFCElaMhusTH0HmPicULjro1Hnc68jIw%2F640%3Fwx_fmt%3Djpeg)

## console.log()写css

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfkic9O55jSiaY5Jh7OGxUU1Ivp4IYudAmoA7u8OEq3NTa88ecaMpXpic0Q%2F640%3Fwx_fmt%3Djpeg)

## console.log() 使用参数

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfd8X7Oibxjt6ryQ6Gg6QnElSGtVafibmJgRfM7XU9nZ3OkY05ee4hrjwg%2F640%3Fwx_fmt%3Djpeg)

## console.clear();

用于清除控制台信息。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfXKpFl3snyIGTkqibg6WiaTefY7JpJ0RS8fHeBrGLkb8YTTbIibBGozjnQ%2F640%3Fwx_fmt%3Djpeg)

## console.count(label);

输出`count()`被调用的次数，可以使用一个参数`label`。演示如下：

    var user = "";function greet() {  console.count(user);  return "hi " + user;}user = "bob";greet();user = "alice";greet();greet();console.count("alice");

输出

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfHxoVkOoVGUfJWwOiaaZEf6bXVTawqic75hsJVqJ50LOkHyOu7h4icTxCQ%2F640%3Fwx_fmt%3Djpeg)

## console.dir()

使用`console.dir()`可以打印对象的属性，在控制台中逐级查看对象的详细信息。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfVHfahYkQJkCRJjZwb2ln7NSD1mA8tZxLQqzYbfAlfoJzFZqdUp4VeQ%2F640%3Fwx_fmt%3Djpeg)

## console.memory

`console.memory`是一个属性，而不是方法，使用memory属性用来检查内存信息。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfum4aDibMs5GP7uwT67fU8n5AiaicPFC4ssMlbeybt9wJnic00gNe5fq0RA%2F640%3Fwx_fmt%3Djpeg)

## console.time() 和 console.timeEnd()

*   `console.time()`– 使用输入参数的名称启动计时器。在给定页面上最多可以同时运行 10,000 个计时器。
    
*   `console.timeEnd()`– 停止指定的计时器并记录自启动以来经过的时间（以毫秒为单位）。
    

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfefrdR7BlALH4via17mWxYkApHocEKe0eMKHdDARCkVuyjLdseSYxlxw%2F640%3Fwx_fmt%3Djpeg)

## console.assert()

如果断言为假，将错误信息写入控制台，如果为真，无显示。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfbWv06Jh5GZBSFRMXMCia0Et7VVSQgiawjMZShdB5v2Xt5Nia1NiaGD1ynA%2F640%3Fwx_fmt%3Djpeg)

## console.trace();

`console.trace()`方法将堆栈跟踪输出到控制台。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfnrpKxPibFibfg790fIZCaWnsVSF146vO3empkA05WPCIwZUJuS4WxFXA%2F640%3Fwx_fmt%3Djpeg)

## console.table();

在`console`中还可以打印表格

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAftQzkaMdwZ47yW3cRsEdkxrnDjDy58xUBaLWnKp081YuERSWdCUEzew%2F640%3Fwx_fmt%3Djpeg)

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfzIzl2dYKvJjA0qunf40hqWUiaoA9yaiceUUIribb86MjD9N3ibrhdHnxfQ%2F640%3Fwx_fmt%3Djpeg)

## 打印Html元素

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfp6MUrQEJS4UlXpfL3LF7f9XbPPS2xicSNhibAcOJDr8HXNU3QKfmuVWw%2F640%3Fwx_fmt%3Djpeg)

## console.group() 和 console.groupEnd()

在控制台上创建一个新的分组，随后输出到控制台上的内容都会被添加到一个锁进，表示该内容属于当前分组，知道调用`console.groupEnd()`之后，当前分组结束。

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz%2FpfCCZhlbMQRibmHRETfcejVUwHRxqyaAfZNano99AYHnWVoia1dw1ylVpHEwmbticmJjn385iaqL8EgJvmOJpH7DibA%2F640%3Fwx_fmt%3Djpeg)

> 作者：正经程序员
> 
> https://juejin.cn/post/7065856171436933156

\- EOF -

推荐阅读 点击标题可跳转

1、[这样配置，让你的 VS Code 好用到飞起！](http://mp.weixin.qq.com/s?__biz=MzA5NjUxMTM2MQ==&mid=2247490722&idx=1&sn=f2d67f7f0fef743971ae04d7eafdca2b&chksm=90afa84ca7d8215a180fd0be2cb3d862739e54147323e3eca1a809675ac15ed3350334befa3f&scene=21#wechat_redirect)

2、[2022 前端行业的趋势总结，押宝 Vue3 ？](http://mp.weixin.qq.com/s?__biz=MzA5NjUxMTM2MQ==&mid=2247490580&idx=1&sn=646bd8fe0e414594075f1c707f096f09&chksm=90afa8faa7d821ecfa59fecdda4f1960d7d8682bb9830bbbe847e78b086e55491ea4f43d87b8&scene=21#wechat_redirect)

3、[关于前端大管家 package.json，你知道多少？](http://mp.weixin.qq.com/s?__biz=MzA5NjUxMTM2MQ==&mid=2247488767&idx=1&sn=8493913ebd0fcb7dbd96f6caf87fcd60&chksm=90afa011a7d8290730a6f7bcaa9e0d270b14c618d2f4b903e221a6443102701499573c961640&scene=21#wechat_redirect)

觉得本文对你有帮助？请分享给更多人

关注「大前端技术之路」加星标，提升前端技能

点赞和在看就是最大的支持❤️

[查看原网页: mp.weixin.qq.com](http://mp.weixin.qq.com/s?__biz=MzA5NjUxMTM2MQ==&mid=2247490766&idx=1&sn=7186887d48aac46a115586b55c97f49d&chksm=90afa820a7d821367f61800014753275237b28df12294328331cbfdfae5fa24af6358ad35094&mpshare=1&scene=1&srcid=03237ByXHqVwMhZGTjMujQsA&sharer_sharetime=1648012407920&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)