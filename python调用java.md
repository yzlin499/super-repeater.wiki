这个东西准确来说，是jython，一个被时代抛弃的东西，语法上是不支持py3的

因为是java虚拟机运行的py，所以性能跟不上，库类也全都没有，但是这个东西支持java的所有库，~~包括开发者的类~~

在网络的支持上是非常感人的垃圾，你可以试试看找我看我有没有时间加，或者尝试使用okhttp或者java的原生网络工具

```
# coding=utf-8

from java.util import ArrayList

def check():
   return True

def operate():
   a=ArrayList()
   a.add("praiseBang1")
   a.add("praiseBang2")
   a.add("praiseBang3")
   return a.toString()
```
要是还看不懂就直接联系开发者，直接发布issues好吧