## Create a Database
```
CREATE DATABASE <Database Name> OWNER <Username>;
```
## Create a Schema for a Database
```
CREATE SCHEMA <Schema Name> AUTHORIZATION <Username>;
```
## Create a Table
```
CREATE TABLE <Schema Name>.<Table Name> (column1, column2, ...);
ALTER TABLE <Schema Name>.<Table Name> OWNER to <Username>;
```
## Tablespaces
This is where the files that contain the data are stored.