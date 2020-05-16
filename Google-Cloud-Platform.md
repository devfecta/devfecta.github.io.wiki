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
## Connecting to MySQL with Remote Access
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