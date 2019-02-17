operate这个是具体的操作，支持**数字**，**字符串**，**函数**两种类型

```
//字符串或数字
//当你在群里发hello bang的时候，机器人会回复你一句hello bang！！！或者相应的数字
var praiseBang = {
    check: "hello ban",
    operate: "praiseBang！！！"
};

//函数
//当你在群里发hello bang的时候，机器人会回复你一句hello bang！！！
var praiseBang = {
    check: "hello ban",
    operate: function(msg){
        return "hello bang！！！";
    }
};
```
函数有一个参数，该参数是httpapi的原生数据

文档参考[httpapi文档](https://cqhttp.cc/docs/4.7/#/)

字段参考[httpapi群事件字段](https://cqhttp.cc/docs/4.7/#/Post?id=%E4%B8%8A%E6%8A%A5%E6%95%B0%E6%8D%AE1)

如果没有任何返回，则不做处理，如果返回数字或者字符串，则将该串发送到群里，其他类型不做任何处理