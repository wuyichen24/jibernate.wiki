After building up the database connection, you can process CRUD operations.

### Create (Insert)
For inserting, you just need to pass one object or a list of objects you created into ```MysqlEntityManagerDao.write()``` function. This function will automatically judge each object is new for the database, or there is an existing record in the database maps to that object.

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
### Read (Query)
For querying, you need to build a ```EntityQuery``` object and pass it to ```MysqlEntityManagerDao.write()``` function.

#### Specify the entity
When you constructing an ```EntityQuery``` object, you need to specify which type of records you want to retrieve, like
```java
EntityQuery<Student> q2 = new EntityQuery<>(Student.class);
```
Based on the ```Class``` object you passed to the constructor of ```EntityQuery```, the program will know which type of entity you want to retrieve.

#### Add the criteria
This part is more like to define the where clause. In this project, the where clause is represented as one ```Expression``` object and you need construct and pass it 

#### Execute the query

#### More options for query




### Update
### Delete