For updating, it is very similar to creating. After querying records from database and modify them, you can still call the ```MysqlEntityManagerDao.write()``` function for updating them back to database like

```java
List<Student> studentList = dao.read(query);
// Modify objects in studentList
dao.write(studentList);
```
You can also update one record by passing one object to that function.