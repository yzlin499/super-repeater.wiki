调用java的话那就是为所欲为啊
因为用的是java8的js模块，然后就是

```
var System=Java.type("java.lang.System");
var praiseBang = {
    check: "hello bang",
    operate: function(){
        System.out.println("hello bang");
    }
};
```

看到这里你大概就懂了，基本上很多想法都可以了

```
var ArrayList=Java.type("java.util.ArrayList");
var praiseBang = {
    check: "hello bang",
    operate: function(){
        var list=new ArrayList();
        list.add("hello bang");
        list.add("super bang");
        list.add("奈斯 bang");
        return list.get(0);
    }
};
```