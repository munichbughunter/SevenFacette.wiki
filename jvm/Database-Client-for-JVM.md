# Getting Started

7Facette uses the standard database connectivity API (JDBC) to provide easy database access. You can create use prepared statements, which represents the SqlStatement object or you can read and parse your sql files. 

## DatabaseConfig

Holds the basic Database configuration parameter:

* url - Database url
* driver - Database driver
* use - Database user
* password - Database password
* autoCommit - Auto commit after execution, default value is true 
* stopOnError - Stops execution when error occurs, default value is false

### Configuration via YML

The configuration in the YML file looks like the following for a DB2 example.

```
sevenFacette:
  database:
    db2:
      url: jdbc:h2:mem:demo;DB_CLOSE_DELAY=-1
      driver: org.h2.Driver
      user: username
      password: '[[ Password_as_Environment_Variable ]]'
      autoCommit: false
      stopOnError: true
```


```JVM
DConfig dbConfig = new DConfig();
dbConfig.setDbDriver("DB_DRIVER");
dbConfig.setDbUrl("DB_URL");
dbConfig.setDbUser("DB_USER");
dbConfig.setDbPW("DB_PW");
```

### Execute DbStatements

The DbStatements class encapsulates any type of SQL statements. The related single objects are respectively treated as a block of statements. This means that if a DbStatements object contains more than one single statement, that these statements have to be executed directly one after the other. If detached statements are needed, use also multiple DbStatements objects.

```JVM
DbStatements sqlStatements = new DbStatements();
sqlStatements.add("SQL-Statement 1;");
sqlStatements.add("SQL-Statement 2;");
 
Execute sql queries without getting back a result set. Like Insert, Update and Delete statements

dbConfig.executeQuery(sqlStatements);

or when you expect a result set when you execute a Select statements 

List<Map<String, Object>> dbResultSet = dbConfig.executeQuery(sqlStatements); 
```

### ScriptReader

The sql ScriptReader is used to generate DbStatements objects out of sql files. To generate a DbStatements object, initialize ScriptReader with the respective path of the SQL script and generate the DbStatement object by executing the getStatements(sqlScript: String) method. Pass the full name of the script here as a parameter. 

```JVM
DbStatements sqlStatements = new DbStatements();
sqlStatements = new ScriptReader().getStatements("Path to SQL-File");
```