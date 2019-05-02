super-repeate提供的库\
良心开发者\

直接上语法别多说

```
# coding=utf-8

praiseBang=None

def check():
    return True

def operate(message):
    //获取当前群号码
    groupID=praiseBang.groupID
    //获取当前群号码
    groupID=praiseBang.getGroupID()
    //打印日志，记住，日志的使用必须使用此方法，不要去print，你看不到还要炸我日志
    praiseBang.log(message)
    //发送一个信息到指定QQ号
    praiseBang.sendPersonMsg("123456",message)
    //发送一个消息话到指定群号
    praiseBang.sendGroupMsg("123456,message)
    //发送一个消息到指定讨论组
    praiseBang.sendDiscussMsg("123456,message)
    return ""
```
praiseBang必备好吧

praiseBang绑定了[PythonTools](https://github.com/yzlin499/super-repeater/blob/master/src/main/java/top/yzlin/superrepeater/pythonparse/PythonTools.java)这个类，这个类具有的方法与属性，praiseBang都拥有

数据库还没开始做相对应的适配

```
//获取当前群号码
praiseBang.groupID
//获取当前群号码
praiseBang.getGroupID()
//打印日志，记住，日志的使用必须使用此方法，不要去print，你看不到还要炸我日志
praiseBang.log(message)
//发送一个信息到指定QQ号
praiseBang.sendPersonMsg("123456",message)
//发送一个消息话到指定群号
praiseBang.sendGroupMsg("123456,message)
//发送一个消息到指定讨论组
praiseBang.sendDiscussMsg("123456,message)
```


