# Windows 滚动条如何美化成 macOS 那样？

[mp.weixin.qq.com](https://mp.weixin.qq.com/s?__biz=MzIyMDc1NTYxNg==&mid=2247485839&idx=1&sn=fcc8f4aa8596a8e342e120a9c8aeb744&chksm=97c66a40a0b1e3561fbc6843e368948838353ce1d3b061976a578c82c9b024d34027e1335b61&mpshare=1&scene=1&srcid=0816a50ET9FSTyFLABziKB8O&sharer_sharetime=1661253104711&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)XboxYan 前端侦探

众所周知，`Windows`和`macOS`的滚动条在默认情况是不一致的，最显著的区别就是 `macOS`滚动条是**不占据屏幕尺寸**的，如下

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaJ2r3ZxVxcRaC9fK1kSDjJrCL3GIgGOjBT3yN5dP7HrGSXLvqdRAkOw%2F640%3Fwx_fmt%3Djpeg)

macOS滚动条

而`Windows`下是这样的

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGa933rjlyRPhcSbFZsZ82rbCjQwo2KYqVyv139bGrnxUAiaTRAf1EbiamA%2F640%3Fwx_fmt%3Djpeg)

windows滚动条

很多设计师会吐槽`Windows`滚动条不太美观，能不能自定义成`macOS`那样呢？

当然也是可以的！一起看看吧

## 一、自定义滚动条外观

考虑到桌面端现在已经是`-webkit-`的天下了，以下自定义均以`chrome`为例

自定义滚动条需要用到两个关键的伪元素`::-webkit-scrollbar`和`::-webkit-scrollbar-thumb`

1.  `::-webkit-scrollbar`滚动容器样式
    
2.  `::-webkit-scrollbar-thumb`滑块样式
    

> https://developer.mozilla.org/zh-CN/docs/Web/CSS/::-webkit-scrollbar\[1\]

下面是`windows`下的滚动条

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaGvzUgP8RH6mst3dlTYlhick9qkoamnj3FbvJtZVXRNn5ia96xORBupBg%2F640%3Fwx_fmt%3Djpeg)

滚动条相关伪元素

有了这两个伪元素，自定义样式就很方便了。现在我们需要将滚动条的背景去除，滑块修改成半透明的圆角矩形

`::-webkit-scrollbar{-
background-color:transparent;-
}-
::-webkit-scrollbar-thumb{-
background-color:transparent;-
border-radius:8px;-
}-
`

效果如下

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGajujM7ohkQxK1bK1UibMhzbdA7aftfmsGKv9SKxdM42rae2j6P4lw25w%2F640%3Fwx_fmt%3Djpeg)

自定义滚动条

是不是和`macOS`的差异有点大？没关系，下面继续优化

## 二、滑块与滚动容器之间的间距

`macOS`的滚动滑块并不是紧贴边缘的，它与滚动容器直接还有间隙

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaia6YlKoekMiaEG8buUTbWic89QwluE9BXhhSky6l9kG1yRVLelpy2eXzw%2F640%3Fwx_fmt%3Djpeg)

macOS滚动条的间隙

那么，如何留出一点点间隙呢？

尝试了一些方法，比如给滚动容器添加内边距，或者给滑块添加外边距

`::-webkit-scrollbar{-
padding:2px;-
}-
::-webkit-scrollbar-thumb{-
margin:2px;-
}-
`

由于滚动条的特殊性，这些方式都不起作用。

后来发现，边框是生效的，比如给滑块添加一个`border`

`::-webkit-scrollbar-thumb{-
border:2pxsolidred;-
}-
`

效果如下

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGafsicwic1pzqDoAcw6NmibAz7ia9z8ObGG9ibtuCp6iaPtexXHicHg0cJdwttg%2F640%3Fwx_fmt%3Djpeg)

添加border的效果

既然这样就好办了，把边框设置成透明不就行了吗，**由于是透明，默认情况下背景会覆盖到边框**，所以还需要设置背景作用区域（`background-clip`）

`::-webkit-scrollbar-thumb{-
border:2pxsolidtransparent;-
background-clip:content-box;-
}-
`

效果如下

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGahfFkE0cRzFdfJQRdWx1eURRCHDT2PAeFC6mNKnme9uI2BTHdQrYNSQ%2F640%3Fwx_fmt%3Djpeg)

透明边框配合background-clip的效果

## 三、将滚动条悬浮在内容之上

还有一个比较重要的特性没有实现，那就是滚动条的位置。`macOS`的滚动类似于悬浮在内容之上，不占据任何页面空间，那么，`Windows`可以做到吗？当然也是可以的，而且非常容易，只需要一个属性

`body{-
overflow:overlay;/*滚动条会覆盖在页面之上*/-
}-
`

下面看对比效果

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaBqhibADDycVfn1DHOHYrsJq0O3NPBQbicWAjxcrSgNicUOU6eoG60J80g%2F640%3Fwx_fmt%3Dgif)

overlay效果对比

是不是看着非常像`MacOS`了？

## 四、滚动时才出现

`macOS`滚动条还有一个特性，就默认情况下是不可见的，只有滚动时才可见，一旦停止就又消失了，如下

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaaMlTytxft2bg2VeqIHGzibQjEkSdrZoWc6qIsJ4wUslFaeYWQ2wMPWw%2F640%3Fwx_fmt%3Dgif)

滚动才出现

是否正在滚动就没法用`CSS`进行判断了，需要借助点`js`的力量，原理很简单，滚动的时候给`body`添加一个属性`scroll`属性，然后延迟`500ms`后移除，如果继续滚动就取消计时器，代码如下

`window.addEventListener('scroll',function(){-
document.body.toggleAttribute('scroll',true)-
this.timer&&clearTimeout(this.timer)-
this.timer=setTimeout(()=>{-
document.body.toggleAttribute('scroll')-
},500)-
})-
`

然后配合一点`CSS`

`::-webkit-scrollbar-thumb{-
/*其他样式*/-
background-color:transparent;-
}-
`

`body[scroll]::-webkit-scrollbar-thumb-
background-color:rgba(0,0,0,.5);-
}-
`

现在再看看效果

![](https://cubox.pro/c/filters:no_upscale()?imageUrl=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FxvBbEKrVNtJgoyiaMNXDpsmkJ08QTJSGaUB7fZRK0UM4CMZb79sib86Nqm8qp3ZpxcrhaLtzOyWYXdocWTI9q6oA%2F640%3Fwx_fmt%3Dgif)

windows下的滚动效果

是不是非常接近`macOS`的效果了？

不过还有个小遗憾，滚动条上不支持过渡和动画，如下

`::-webkit-scrollbar-thumb{-
transition:.3s;/*并不生效*/-
}-
`

也就是想达到`macOS`下那种“淡出”的效果，仅凭 `CSS`是做不到的，当然这也并不是大问题，可以忽略

下面是完整代码：

`body{-
margin:0;-
overflow:overlay;-
}-
::-webkit-scrollbar{-
background-color:transparent;-
width:12px;-
}-
::-webkit-scrollbar-thumb{-
background-color:transparent;-
border-radius:8px;-
background-clip:content-box;-
border:2pxsolidtransparent;-
}-
body[scroll]::-webkit-scrollbar-thumb,-
::-webkit-scrollbar-thumb:hover{-
background-color:rgba(0,0,0,.5);-
}-
`

`window.addEventListener('scroll',function(ev){-
document.body.toggleAttribute('scroll',true)-
this.timer&&clearTimeout(this.timer)-
this.timer=setTimeout(()=>{-
document.body.toggleAttribute('scroll')-
},500)-
})-
`

你也可以访问在线 demo：macOS scrollbar (codepen.io)\[2\]或者 macOS scrollbar(juejin.cn)\[3\] 或者macOS scrollbar (gitee.io)\[4\]

## 五、总结和说明

以上就是自定义滚动全部小技巧了，你学会了吗？下面总结一下

1.  `Windows`和`macOS`默认滚动条不一致，很多设计师觉得`Windows`不太美观，有必要自定义
    
2.  自定义滚动条主要借助两个关键的伪元素`::-webkit-scrollbar`和`::-webkit-scrollbar-thumb`
    
3.  滚动滑块和滚动容器之间的间隙可以通过`border`和`backgrpound-clip`实现
    
4.  给滚动容器设置`overflow: overlay`，可以将滚动条悬浮于内容之上
    
5.  滚动时出现需要借助`js`定时器，延迟控制状态
    

另外，有同学问`Firefox`怎么办呢？没关系，不用管它，桌面端早已是`Chrome`的天下了，占比超过`70%`，还有一点，这是个视觉体验的优化，即使`firefox`不支持也不影响滚动条功能，有什么理由不去使用呢？最后，如果觉得还不错，对你有帮助的话，欢迎点赞、收藏、转发❤❤❤

### 参考资料

\[1\]

**https://developer.mozilla.org/zh-CN/docs/Web/CSS/::-webkit-scrollbar:**_https://developer.mozilla.org/zh-CN/docs/Web/CSS/::-webkit-scrollbar_

\[2\]

**macOS scrollbar (codepen.io):**_https://codepen.io/xboxyan/pen/MWVPBGW_

\[3\]

**macOS scrollbar(juejin.cn):**_https://code.juejin.cn/pen/7131586932529692710_

\[4\]

**macOS scrollbar (gitee.io):**_https://xboxyan.gitee.io/demo/macOS%20scrollbar.html_

[查看原网页: mp.weixin.qq.com](https://mp.weixin.qq.com/s?__biz=MzIyMDc1NTYxNg==&mid=2247485839&idx=1&sn=fcc8f4aa8596a8e342e120a9c8aeb744&chksm=97c66a40a0b1e3561fbc6843e368948838353ce1d3b061976a578c82c9b024d34027e1335b61&mpshare=1&scene=1&srcid=0816a50ET9FSTyFLABziKB8O&sharer_sharetime=1661253104711&sharer_shareid=b8d5da03cbe546fb54510ac993e581cf#rd)