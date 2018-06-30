Connecting to a MySQL or PostgreSQL database in UDB is simple!

At the moment, there are two predefined database adapters, those being [MySQLDatabaseAdapter](https://github.com/TermerMC/UniversalDB/blob/master/net/termer/udb/sql/mysql/MySQLDatabaseAdapter.java) and [PostgreSQLDatabaseAdapter](https://github.com/TermerMC/UniversalDB/blob/master/net/termer/udb/sql/postgresql/PostgreSQLDatabaseAdapter.java). They both implement [SQLDatabaseAdapter](https://github.com/TermerMC/UniversalDB/blob/master/net/termer/udb/sql/SQLDatabaseAdapter.java), which extends [DatabaseAdapter](https://github.com/TermerMC/UniversalDB/blob/master/net/termer/udb/DatabaseAdapter.java).

Connecting to a MySQL database is the same as connecting to a PostgreSQL database, except you must use MySQLDatabaseAdapter instead of PostgreSQLDatabaseAdapter.

```java
SQLDatabaseAdapter db = new MySQLDatabaseAdapter("address", "database", "user", "password");
```
and
```java
SQLDatabaseAdapter db = new PostgreSQLDatabaseAdapter("address", "database", "user", "password");
```

No matter what type it is, the adapter can be used the same, so the following will work the same with either of the above code snippets:

```java
db.executeQuery("some sql");
```