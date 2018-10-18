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
This part is similar to define a where clause. In this project, the where clause is represented as one ```Expression``` object. You need to construct and pass it to ```setCriteria()``` function, like:
```java
Expression e = new Expression("firstName", Expression.EQUAL, "John");
query.setCriteria(e)
```
There are more details about Expression.

#### Execute the query
For executing a query, just pass the ```EntityQuery``` object you created and pass it to ```MysqlEntityManagerDao.read()``` function. This function will return a list of objects based on your query, like
```java
EntityQuery<Student> query = new EntityQuery<>(Student.class);
// build the query
List<Student> studentList = dao.read(query);
```
If there is no result matched to your query, this ```read()``` function will return an empty list.

#### More options for query
There are more options you can customize your query
- Sort results.
- Limit the number of results.
- Ignore the number of results at the beginning.
- Turn on/off case-sensitive matching.



### Update
### Delete