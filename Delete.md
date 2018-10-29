For deleting one or more records, you can pass them to ```MysqlEntityManagerDao.delete()``` function. This method accepts a single object and a list of objects. 

```java
List<Student> studentList = dao.read(query);
dao.delete(studentList);
```