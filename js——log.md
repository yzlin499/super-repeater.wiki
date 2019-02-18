log方法是用于日志输出，并且看看自己的日志，但是好像有点bug，请尽量输出英文，中文好像会变成gbk

```
//群里有人发送一句hello bang的时候，输出日志内容改为hello bang！！！
var praiseBang = {
    check: "hello bang",
    operate: function(){
        praiseBang.log("hello bang!!!");
    }
};
```

那么，日志输出之后去哪里看呢  
/log/{name}  
这里的那么是没有.js的，或者说，与你上交文件的时候，如果你上交文件的时候，文件名填写了.js，那么此处就应有.js