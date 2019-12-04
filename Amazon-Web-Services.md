## EC2
### SSH to AWS
```
ssh -i "<filename>.pem" ubuntu@<Public DNS (IPv4) or public IP>
```
### Upload Files to AWS
```
scp -ri <filename>.pem ./<directory> ubuntu@<Public DNS (IPv4) or public IP>:~/Uploads
```
### Access AWS MySQL
```
sudo mysql
```
### Create A User
```
CREATE USER '<newuser>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON * . * TO '<newuser>'@'localhost';
FLUSH PRIVILEGES;
```
## Lambda
Create functions that are called my the API Gateway endpoints.
## API Gateway/Endpoint
Create/Build an API, preferably HTTP API
1. Select an Integration Type
   - Lambda
2. Select the name of the Lambda method
3. Give the API a name
4. Select the HTTP Method the Lambda method will use
5. Give the endpoint a path name
6. Select the Lambda method to use for the Integration Target
7. Create a Stage Name ($default, $development, $testing, etc)