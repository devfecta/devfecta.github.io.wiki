## Installation (Linux)
### Convenience Script
Installs edge and testing versions of the Docker Engine.
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
## Docker Images
### Download Images
```
sudo docker pull <image name>
```
### View Images
```
sudo docker images
```
### Remove Images from the Processes List
Make sure all containers are stopped.
```
sudo docker rmi <image name>
```
## Running Images
Downloads the image, if it does not exist locally.
```
sudo docker run <image>
```
### Run an Image Command
```
sudo docker exec <container name> <command>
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