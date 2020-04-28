## Getting Started

7Facette uses the standard database connectivity API (JDBC) to provide easy database access with a db script reader for reading and parsing sql files. The DbStatements class acts as a glue model between.

### DConfig
Holds the basic Database configuration parameter


```JVM
implementation 'de.p7s1.qa.sevenfacette:core-jvm:0.1.0'
```

### DbStatements

The DbStatements class encapsulates any type of SQL statements. The related single objects are respectively treated as a block of statements. This means that if a DbStatements object contains more than one single statement, that these statements have to be executed directly one after the other. If detached statements are needed, use also multiple DbStatements objects.

### ScriptReader

The sql ScriptReader and ScriptParser are used to generate DbStatements objects out of sql files. To generate a DbStatements object, initialize ScriptReader with the respective path of the SQL script and generate the DbStatement object by executing the getStatements(sqlScript: String) method. Pass the full name of the script here as a parameter. 
