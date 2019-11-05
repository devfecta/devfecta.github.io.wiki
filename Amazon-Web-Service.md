# SSH to AWS
```
ssh -i "<filename>.pem" ubuntu@<Public DNS (IPv4) or public IP>
```
# Upload Files to AWS
```
scp -ri <filename>.pem ./<directory> ubuntu@<Public DNS (IPv4) or public IP>:~/Uploads
```
# Access AWS MySQL
```
sudo mysql
```
### Create A User
```
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```