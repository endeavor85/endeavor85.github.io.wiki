### MySQL Query Logging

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

### Disable Foreign Key Constraints

Use the `FOREIGN_KEY_CHECKS` session variable to enable/disable foreign key constraints for the current session.

```mysql
# disable
SET FOREIGN_KEY_CHECKS = 0;

# enable
SET FOREIGN_KEY_CHECKS = 1;

# see current value
SELECT @@FOREIGN_KEY_CHECKS;
```


### Change Date Field Values

Use the `DATE_ADD(...)` function to modify a datetime value.

```mysql
# add 7 days to `SHOWTIME`.`STARTTIME`
UPDATE `SHOWTIME` s SET s.`STARTTIME` = DATE_ADD(s.`STARTTIME`, INTERVAL 7 DAY);
```