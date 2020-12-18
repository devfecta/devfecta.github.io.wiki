# User Management
## Create User
```
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```
## Reset Password
Create a file named *mysql-init.txt*, and add the follow to it.
```
ALTER USER 'root'@'localhost' IDENTIFIED BY '<new-password>';
```
Stop the MySQL Server
```
sudo service mysql stop
sudo service mysql status // Make sure it has stopped.
```
Run the *mysqld* command.
```
mysqld --init-file=./mysql-init.txt
```
Start the MySQL Server
```
sudo service mysql start
sudo service mysql status // Make sure it is running again.
```
# SELECT
Compare 1 value to a combination of 2 columns.
```
SELECT * FROM table WHERE (SELECT CONCAT(column1, ' ', column2)) LIKE "%value%";
```
Get records in *completeTable* that are not in *incompleteTable*.
```
SELECT ct.* FROM completeTable ct WHERE NOT EXISTS (SELECT it.incompleteId FROM incompleteTable it WHERE
it.incompleteId=ct.completeId);
```
Select specific data from a JSON column.
```
SELECT column->>'$[*].id' FROM table;
SELECT column->>'$[0].id' FROM table;
```

# Export Data
## Standard Export
```
mysqldump -u <username> -p <database-name> > <filename>.sql
```
## Export Data with SELECT Command
```
mysql -u <username> -p <database> -e "SELECT <column> FROM <table>" > ~/<file>.txt
```
## Export Data to CSV with INTO OUTFILE Permission
```
SELECT * FROM <table-name> INTO OUTFILE '\tmp\export.csv' FIELDS ENCLOSED BY '"' TERMINATED BY ';' ESCAPED BY '"' LINES TERMINATED BY '\r\n';
```
# Import Data
## Import Data using SQL File
```
mysql -u <username> -p <database> < <file>.sql
```
# Database Information
## Get the Size of Databases
```
SELECT table_schema AS "Database", ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" FROM information_schema.TABLES GROUP BY table_schema; 
```
# JOIN(s)
Select all of the rows in TableA and matched rows in TableB.
```
SELECT * FROM TableA LEFT JOIN TableB ON TableA.ID=TableB.ID;
```

Select only rows from TableA that are matched in TableB. 
```
SELECT * FROM TableA LEFT JOIN TableB ON TableA.ID=TableB.ID WHERE TableB.ID IS NULL;
```

Select all of the rows in TableB and matched rows in TableA.
```
SELECT * FROM TableA RIGHT JOIN TableB ON TableA.ID=TableB.ID;
```

Select only rows from TableB that are matched in TableA.
```
SELECT * FROM TableA RIGHT JOIN TableB ON TableA.ID=TableB.ID WHERE TableA.ID IS NULL;
```

Select only rows that exist in both TableA and TableB.
```
SELECT * FROM TableA INNER JOIN TableB ON TableA.ID=TableB.ID;
```