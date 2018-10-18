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

### Type Mapping