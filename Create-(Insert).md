For inserting, you just need to pass one object or a list of objects you created into ```MysqlEntityManagerDao.write()``` function. This function will automatically judge each object is new for the database, or there is an existing record for the database.

#### Insert one object
```java
Student student = new Student();

// build the object

dao.write(student);
```

#### Insert a list of objects
```java
List<Student> studentList = new ArrayList<>();

// add multiple objects into list

dao.write(studentList);
```