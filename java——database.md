关于数据库怎么用来着，写好很久了但是关于这个文档我咕咕咕好久了

数据库需要两个方法
```
void setConnection(java.sql.Connection connection);

void initDataBase();
```
setConnection方法是用于注入一股数据库连接，数据库连接全程只有一个，所以请谨慎使用，别轻易关闭
initDataBase()方法是在数据库第一次被创建的时候调用，仅调用一次