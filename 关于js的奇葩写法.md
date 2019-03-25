```
var praiseBang = {
    check: "hello bang",
    operate: function () {
        this.check;
        praiseBang.check;
    }
};
```
也许很多人会觉得，按照js的语法，**this.check**是可行的，**praiseBang.check**也是可行的，都可以获取"hello bang"的值，但是不好意思，在这个系统里面，**~~this.check~~**是不可行的，因为这个系统要求强制使用praiseBang语法，并且这个语法我决定以棒哥的名字命名叫做BangScript，简称BS

~~绝对不是因为我当初系统的bug后来懒得改~~