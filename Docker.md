## Installation (Linux)
### Convenience Script
Installs edge and testing versions of the Docker Engine.
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
## Running Images
```
sudo docker run <image>
```
## Stopping Container
```
sudo docker stop <container name>
```
### View Docker Processes
```
// Running Processes
sudo docker ps 
// All Processes
sudo docker ps -a
```
### Remove Stopped Containers from the Processes List
```
NAME = Container Name
sudo docker rm <container name>
```
### View Docker Images
```
sudo docker images
```