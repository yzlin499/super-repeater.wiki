groupID这个就非常简单了，就是当前监控群的号码  
一般是摩点程序群

```
//当群里有人发送hello bang的时候，往监控群（即摩点群）发送hello bang!!!
var praiseBang = {
    check: "hello bang",
    operate: function(){
        praiseBang.robot.sendGroupMsg(praiseBang.groupID,"hello bang!!!");
    }
};
```