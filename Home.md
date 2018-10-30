## Overview
This is a JPA (Java Persistence API) module based on the Hibernate ORM framework. The entity and column mapping is based on annotations rather than a standalone mapping XML file. For example, there is a student table in the database:
```sql
CREATE TABLE `student` (
  `id`                 bigint(20)   NOT NULL AUTO_INCREMENT,
  `first_name`         varchar(255) DEFAULT NULL,
  `last_name`          varchar(255) DEFAULT NULL,
  `dob`                datetime     DEFAULT NULL,
  `gpa`                double       DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;
```

So the persistence entity class which maps to this student table will look like this:
```java
@Entity
@Table(name="student")
public class Student extends AbstractEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name="id")           private Long      id;
    @Column(name="first_name")   private String    firstName;
    @Column(name="last_name")    private String    lastName;
    @Column(name="dob")          private Date      dob;
    @Column(name="gpa")          private double    gpa;
}
```

Also, this module avoid writing the persistence file (XML) so that you will not be trapped by too detailed database configurations, you can use database-specific configuration class for passing your basic database connection parameters to this module. For example:
```java
MysqlDbConfig dbConfig = new MysqlDbConfig("config/MysqlDb.properties").initialize();
MysqlEntityManagerDao dao = = new MysqlEntityManagerDao(dbConfig);
```

Another highlight of this project is it simplify the query, you don’t have to construct a long JPQL statement. It comes up the idea of Expression which has chain methods for you build up a complex query.
```java
EntityQuery<Student> query = new EntityQuery<Student>(Student.class);
query.setCriteria(new Expression("firstName", Expression.EQUAL, "John"));
List<Student> studentList = dao.read(query);
```
## Table of Contents
- [Overview](https://github.com/wuyichen24/jibernate/wiki)
- [Getting Started](https://github.com/wuyichen24/jibernate/wiki/Getting-Started)
- [Build Connection](https://github.com/wuyichen24/jibernate/wiki/Build-Connection)
- [Mapping](https://github.com/wuyichen24/jibernate/wiki/Mapping)
- [CRUD Operations](https://github.com/wuyichen24/jibernate/wiki/CRUD-Operations)
   - [Create (Insert)](https://github.com/wuyichen24/jibernate/wiki/Create-(Insert))
      - [Insert One Object](https://github.com/wuyichen24/jibernate/wiki/Create-(Insert)#insert-one-object)
      - [Insert a List of Objects](https://github.com/wuyichen24/jibernate/wiki/Create-(Insert)#insert-a-list-of-objects)
   - [Read (Query)](https://github.com/wuyichen24/jibernate/wiki/Read-(Query))
      - [Specify the Entity](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#specify-the-entity)
      - [Add the Criteria](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#add-the-criteria)
      - [Execute the Query](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#execute-the-query)
      - [More options](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#more-options-for-query)
         - [Sort Results](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#sort-results)
         - [Limit Results](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#limit-results)
         - [Ignore Results at the Beginning](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#ignore-results-at-the-beginning)
         - [Case-sensitive Matching](https://github.com/wuyichen24/jibernate/wiki/Read-(Query)#case-sensitive-matching)
   - [Update](https://github.com/wuyichen24/jibernate/wiki/Update)
   - [Delete](https://github.com/wuyichen24/jibernate/wiki/Delete)
- [Expression](https://github.com/wuyichen24/jibernate/wiki/Expression)
   - [Simple Expression](https://github.com/wuyichen24/jibernate/wiki/Expression#simple-expression)
   - [Compound Expression](https://github.com/wuyichen24/jibernate/wiki/Expression#compound-expression)
   - [Available Operators](https://github.com/wuyichen24/jibernate/wiki/Available-Operators)
   - [Complement](https://github.com/wuyichen24/jibernate/wiki/Complement-and-Priority#complement)
   - [Priority](https://github.com/wuyichen24/jibernate/wiki/Complement-and-Priority#priority)