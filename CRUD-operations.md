After building up the database connection, you can process CRUD operations.

### Create (Insert)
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
---
### Read (Query)
For querying, you need to build a ```EntityQuery``` object and pass it to ```MysqlEntityManagerDao.read()``` function.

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

#### Sort Results
You can sort the results based on one or more columns.
If you want to sort on one column, you can call ```sort()``` function, like
```java
query.sort(new Sort("field_name"));
```
For the above function, if you don't specify ascending or not, it will use the default order which is ascending. 

You can also specify the sorting order explicitly, like
```java
query.sort(new Sort("field_name", true));  // ascending
query.sort(new Sort("field_name", false)); // descending
```
For the above functions, the boolean parameter is to specify the sorting order is ascending or not.

You can also sort the results by the certain format, like
```java
query.sort("field_name+");  // ascending
query.sort("field_name-");  // descending
```
The format is the field name combining with "+" or "-", "+" means ascending order and "-" means descending order.

In this way, you can sort the results on multiple columns, like
```java
query.sort("field_name+", "field_name2-", "field_name3+", "field_name4-");
```
For sorting on multiple columns, the sorting priority is based on the order of fields.

#### Limit Results
You can limit the number of records in your result list, like
```java
query.setLimit(20);    // only return 20 records
```
The value for the limit should be greater than 0, otherwise this method will throw an exception.

#### Ignore Results at the Beginning
If you want to ignore the first N records from the matched results, you can call
```java
query.setOffset(N);
```
N should be an integer number greater than or equal to 0.

#### Case-sensitive Matching
If you want to use non case-sensitive matching for your query, you can call
```java
query.setCaseSensitive(false);
```
By default, string matching is case-sensitive.

### Update
### Delete