# Azure DevOps
[Azure DevOps Login](https://dev.azure.com)
# Azure Portal
[Azure Portal Login](https://portal.azure.com)

# Virtual Machine Setup
## Setup SSH Connect
### Create a SSH Key
Create the private and public keys then use "cat" to get the public key information for Azure
```
ssh-keygen -m PEM -t rsa -b 4096
cat ~/.ssh/<public key file>.pub
```
Change the permissions on the private key / PEM file
```
sudo chmod 400 ~/.ssh/<private key file>
```

## SSH to Virtual Machine
```
ssh -i ~/.ssh/<private key file> <user>@<IP Address or domain>
```

## Upload Files to Azure
```
scp -ri <filename>.pem ./<directory> <VM username>@<Public DNS (IPv4) or public IP>:~/<directory>
```