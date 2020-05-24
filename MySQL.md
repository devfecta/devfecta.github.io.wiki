## Create User
```
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```

## SELECT
Compare 1 value to a combination of 2 columns.
```
SELECT * FROM table WHERE (SELECT CONCAT(column1, ' ', column2)) LIKE "%value%";
```
Get records in *completeTable* that are not in *incompleteTable*.
```
SELECT c.* FROM completeTable c WHERE NOT EXISTS (SELECT i.id FROM incompleteTable i WHERE
i.id=c.userId);
```