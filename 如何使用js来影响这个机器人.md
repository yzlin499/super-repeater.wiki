首先你要创建一个js文件，文件格式为utf-8，不然对中文的支持总是要爆炸

先写一个最简单的demo，不过我们要写的不是hello world，而是hello bang

```
var praiseBang = {
    check: "hello bang",
    operate: "hello bang！！！"
};
//当你在群里发hello bang的时候，机器人会回复你一句hello bang！！！
```

这里面呢，必须有的就是**praiseBang**，赞美棒哥了，如果没有这一个变量，程序就无法运行

然后这个变量绑定的对象必须拥有两个属性，一个是**check**，一个是**operate**
