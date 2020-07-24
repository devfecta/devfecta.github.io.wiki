# Installation (Linux)
## Convenience Script
Installs edge and testing versions of the Docker Engine.
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
# Docker Images
## Create Image
### Create a Dockerfile
```
FROM Ubuntu
RUN apt -y update
RUN apt install php libapache2-mod-php php-mysql php-gd php-common php-opcache php-mcrypt php-cli php-curl
RUN apt install mysql-server
COPY <local location of files> <docker location for files>
ENTRYPOINT <app name>=/opt/source-code/<file name to run> <name of command to run> run
```
### Dockerfile CMD
```
CMD <command> <command parameter>
```
### Dockerfile ENTRYPOINT
Parameter can be set when the Docker is ran. Example: sudo docker run <image name> <command parameter>
```
ENTRYPOINT ["<command>"]
```
### Dockerfile Default ENTRYPOINT with Parameter
```
ENTRYPOINT ["<command>"]
CMD ["<command parameter>"]
```
### Override Dockerfile Default ENTRYPOINT with Parameter
```
sudo docker run --entrypoint <command> <image name> <command parameter>
```
### Build Dockerfile
```
sudo docker build <docker file> -t <image tag name>
```
### Push Image to Public Repository
```
sudo docker push <account name>/<image tag name>
```
## Download Images
```
sudo docker pull <image tag name>
```
## View Images
```
sudo docker images
```
## Remove Images from the Processes List
Make sure all containers are stopped.
```
sudo docker rmi <image name>
```
# Docker Containers
## Inspect Container Properties
```
sudo docker inspect <container name>
```
## View Container Logs
```
sudo docker logs <container name or ID>
```
# Running Images
Downloads the image, if it does not exist locally.
```
sudo docker run <image>
// Run container in the background/detached mode
sudo docker run -d <image>
// Bring container back to the foreground
sudo docker attach <container name or ID>
```
Add -it to the command for an interactive terminal.
## Run an Image Command
```
sudo docker exec <container name> <command>
```
# Stopping Container
```
sudo docker stop <container name>
```
## View Docker Processes
```
// Running Processes
sudo docker ps 
// All Processes
sudo docker ps -a
```
## Remove Stopped Containers from the Processes List
```
NAME = Container Name
sudo docker rm <container name>
```
# Networking
## Default Networks
To access the default networks.
```
sudo docker run <image name> --network=<driver name>

sudo docker run <image name> // Bridge Network
sudo docker run <image name> --network=none // None Network
sudo docker run <image name> --network=host // Host Network
```
## User-Defined Networks
```
sudo docker network create --driver <driver name> --subnet 182.18.0.0/16 custom-isolated-network
```
## Port Mapping
```
sudo docker run -p 80:<default port> <container name>
```
## Volume Mapping
Used to persist data.
```
sudo docker run -v <map to external location>:<map from internal location> <container name>
```
Example: sudo docker run -v /opt/datadir:/var/lib/mysql mysql
## Container Environments Variables
### Set Variable
```
sudo docker run -e <variable name>=<value> <image name>
### View Variables
The variables will be in the JSON under Config -> Env
```
sudo docker inspect <container name>
```
# Image Commands