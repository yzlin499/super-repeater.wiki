robot节点是一个让机器人发送各类东西的节点

一共有三个方法

sendPersonMsg(String qqID, String msg);//发送信息到个人  
sendGroupMsg(String groupID, String msg);//发送信息到群  
sendDiscussMsg(String discussID, String msg);//发送信息到讨论组

具体的使用方法如下
```
//当群里有人发送hello bang的时候，发送hello bang!!!给这个qq号为0123456的人
var praiseBang = {
    check: "hello bang",
    operate: function(){
        praiseBang.robot.sendPersonMsg("0123456","hello bang!!!");
    }
};
```