## Creating Users
### Create an Admin User
```
use admin;

db.createUser(
  {
    user: "<Username>",
    pwd: "<Password>",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
);
```
### Create a Normal User with Read/Write
```
use <Database Name>;
db.createUser(
  {
    user: "<Username>",
    pwd: "<Password>",
    roles: [ { role: "readWrite", db: "<Database Name>" } ]
  }
);
```
After adding a user the MongoDb service must be restarted.
```
// Linux
sudo service mongod restart

//Windows
net stop MongoDB
net start MongoDB
```