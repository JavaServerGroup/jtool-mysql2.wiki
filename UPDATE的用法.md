#### UPDATE的用法：（需要自定义update的具体语句）
```java
String sql = "update " + userDAO.getTableName() + " set name = ? where id = ?";
int updated = userDAO.execUpdate(sql, "KKL2", 1);
```