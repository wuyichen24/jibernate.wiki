This project currently only supports MySQL. More database suites will be added into this project.

### Build Database Configuration
This project is using [jpropertiesorm](https://github.com/wuyichen24/jpropertiesorm) to retrieve the parameters from the external configuration file and populate into the configuration class. For example: 
```java
MysqlDbConfig dbConfig   = new MysqlDbConfig("config/MysqlDb.properties").initialize();
```

### Build Database Connection
After grabbing values from the external configuration file, you can pass the object of the configuration class into the constructor of the database-specific DAO (Data Access Object). This level of DAO is database-specific and you can also create an application DAO in the lower level for handling application-specific business logic.  
```java
MysqlEntityManagerDao dao = new MysqlEntityManagerDao(dbConfig);
```
After initializing this DAO, you can use it to execute CRUD operation.