```java
List<Users> result = userDAO.select().execAsList(); //查询全部数据，以pojo的列表返回
List<Map<String, Object>> result = userDAO.select().execAsRows(); //查询全部数据，以map的列表返回
```
```sql
+----+-----------+-----+  
| id | name      | age |  
+----+-----------+-----+  
|  1 | jialechan |   8 |  
|  2 | KKL       |  18 |  
|  3 | Ken       |  28 |  
+----+-----------+-----+    
```