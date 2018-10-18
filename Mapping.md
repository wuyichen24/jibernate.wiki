### Create Table
For creating a table in the database, you need to add "id" as the primary key and its type should be ```bigint(20)```, like
```sql
CREATE TABLE `table_name` (
  `id`                 bigint(20)   NOT NULL AUTO_INCREMENT,
  (other columns)
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;
```

### Create Java Class
All the mapping is annotation-based. 

#### Class-Table Mapping
The Java class needs to inherit the ```AbstractEntity``` class and be annotated by ```@Entity``` and ```@Table```, like
```java
@Entity
@Table(name="table_name")
public class ClassName extends AbstractEntity {
```
The value of the "name" parameter in the ```@Table``` annotation is the table name that class will map to.

#### Field-Column Mapping
Normal fields will be annotated by ```@Column``` with the "name" parameter, the value of the "name" parameter is the column name that field will map to, like
```java
@Column(name="column_name") private String fieldName;
```
In the Java class, you also need to add a field which maps to the primary key of that table, like
```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
@Column(name="id") private Long id;
```
You can see that field needs to annotated by ```@Id``` and ```@GeneratedValue```, and also the type of that field should be ```Long```.

### Type Mapping
There is the mapping relationship between the field types in Java and the column types in MySQL:
| Java Type  | Column Type |
| ------------- | ------------- |
| String  | varchar(255) |
| int, Integer  | int |
| double, Double | double |
| long, Long | bigint(20) |
| Date | datetime|
| boolean, Boolean | tinyint(1) |