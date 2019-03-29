首先你要创建一个java文件，文件格式为**utf-8**，不然对中文的支持总是要爆炸

先写一个最简单的demo，不过我们要写的不是hello world，而是hello bang

```
public class HelloBang{
    
    public String check(){
        return "hello bang";
    }
    
    public String operate(){
        return "hello bang！！！";
    }
    
}
//当你在群里发hello bang的时候，机器人会回复你一句hello bang！！！
```

这里面呢，类名不一定要为HelloBang，但是类名与文件名必须相同，毕竟这个是java的特性，类权限为public

然后这个必须有两个public方法，一个是**check**，一个是**operate**
