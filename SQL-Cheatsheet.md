### MySQL Query Logging

(run from a MySQL command line client)

```mysql
# To enable logging:
SET GLOBAL general_log = 1;
SET GLOBAL log_output = 'table';

# To view the log:
select * from mysql.general_log;

# To clear the log:
TRUNCATE mysql.general_log;

# To disable logging:
SET GLOBAL general_log = 0;
```