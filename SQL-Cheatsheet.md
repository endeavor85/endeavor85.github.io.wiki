### MySQL Query Logging

To enable logging of all SQL queries, run the following from a MySQL command line client:

```mysql
SET GLOBAL general_log = 1;
SET GLOBAL log_output = 'table';
```

To view the log:

```mysql
select * from mysql.general_log;
```

To clear the log:

```mysql
TRUNCATE mysql.general_log;
```

To disable logging:

```mysql
SET GLOBAL general_log = 0;
```