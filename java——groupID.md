setGroupID方法用于为当前类注入设置一个群号码，就是当前监控群的号码，一般是摩点程序群
```
//当群里有人发送hello bang的时候，玩群里发当前群号
public class HelloBang{
    private String groupID;
    public void setGroupID(String groupID){
        this.groupID=groupID;
    }
    public boolean check(String msg){
        return "hello bang".equals(msg);
    }
    public String operate(){
        return groupID;
    }
}
```
注意，只有当存在一个名为setGroupID切参数类型为String的方法的时候才能够触发