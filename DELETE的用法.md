#### DELETE用法：（找到需要的数据直接调用delete(), 方法返回删除的记录条数）
```java
int deleted = userDAO.select().where("age > ?", 20).delete();
```