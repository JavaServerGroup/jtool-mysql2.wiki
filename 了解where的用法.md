#### WHERE查找制定条件：(比如查找年龄小于20的)
```java
List<Users> result = userDAO.select().where("age < ?", 20).execAsList();
List<Map<String, Object>> result = userDAO.select().where("age < ?", 20).execAsRows();
```
查询结果：
```shell
+----+-----------+-----+
| id | name      | age |
+----+-----------+-----+
|  1 | jialechan |   8 |
|  2 | KKL       |  18 |
+----+-----------+-----+
```
#### WHERE查找多个条件：
```java
List<Users> result = userDAO.select().where("age < ? and name = ?", 20, "KKL").execAsList();
List<Map<String, Object>> result = userDAO.select().where("age < ? and name = ?", 20, "KKL").execAsRows();
```
查询结果：
```shell
+----+-----------+-----+
| id | name      | age |
+----+-----------+-----+
|  2 | KKL       |  18 |
+----+-----------+-----+
```
##### 注意：where()方法里面的条件应该始终包含?占位符，如果用字符串拼接可能会有sql注入危险