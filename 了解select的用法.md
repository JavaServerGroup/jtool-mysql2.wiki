#### SELECT全部字段，全部数据。
```java
//查询全部数据，以pojo的列表返回
List<Users> result = userDAO.select().execAsList(); 
//查询全部数据，以map的列表返回
List<Map<String, Object>> result = userDAO.select().execAsRows(); 
```
查询结果
```sql
+----+-----------+-----+  
| id | name      | age |  
+----+-----------+-----+  
|  1 | jialechan |   8 |  
|  2 | KKL       |  18 |  
|  3 | Ken       |  28 |  
+----+-----------+-----+    
```
#### SELECT特定字段
```java
List<Users> result = userDAO.select("id, name").execAsList();
List<Map<String, Object>> result = userDAO.select("id, name").execAsRows();
```
查询结果
```sql
+----+-----------+  
| id | name      |  
+----+-----------+  
|  1 | jialechan | 
|  2 | KKL       | 
|  3 | Ken       | 
+----+-----------+    
```
#### SELECT特定用户
```java
Optional<Users> userFromDB = userDAO.select().where("id = ?", 1).execAsPojoOpt();
```
查询结果：
```sql
+----+-----------+-----+
| id | name      | age |
+----+-----------+-----+
|  1 | jialechan |   8 |
+----+-----------+-----+
```