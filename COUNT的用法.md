#### COUNT全部记录条数：
```java
int result = userDAO.select().count();
```
查询结果
```sql
+----------+
| count(*) |
+----------+
|        3 |
+----------+  
```