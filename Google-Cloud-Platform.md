# Compute Engine
## VM Instance Setup
```
sudo fallocate -l 1G /swapfile
sudo dd if=/dev/zero of=/swapfile bs=1024 count=1048576 
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo nano /etc/fstab
  // Append to the fstab file
  // /swapfile swap swap defaults 0 0
```
## Deploy to Compute Engine Instance with Cloud SDK
```
gcloud components update OR sudo apt update
```
### Initialize the Project Locally
```
gcloud init
```
### Connect to Instance
*NOTE: If having trouble connecting, use the quote marks.*
```
gcloud compute ssh --project "<project-id>" --zone "<zone>" "<instance-name>"
```
### Copy Files to Instance
```
gcloud compute scp --recurse "<local-file-path>" "<instance-name>":~
```
### Copy Files from Instance
```
gcloud compute scp --recurse "<instance-name>":<remote-directory> <local-directory>
```
### Switching Accounts
```
gcloud config configuration list
gcloud config configuration activate <name>
```
## Connecting to MySQL with Remote Access
### Modify MySQL Config File
1. Locate the config file.
    - MySQL 8.x = /etc/mysql/mysql.conf.d/mysqld.cnf
2. Comment out "bind-address = 127.0.0.1" using #.
3. Restart MySQL
### Create a User for Remote Access
```
CREATE USER '<newuser>'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'%';
FLUSH PRIVILEGES;
```
### Connection Command
```
mysql -u <username> -h <instance-name> -p
```