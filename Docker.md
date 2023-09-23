# Installation (Linux)
## Convenience Script
Installs edge and testing versions of the Docker Engine.
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
# Docker Images
## Create Image
### Create an Image from a Container
Stop a container and find the container name/ID with *docker ps -a*.
```
docker commit <current container name or ID> <new container name>:<tag name>
```
## Create a Dockerfile
```
FROM <Image Name from DockerHub>:<Image Version>
ENV <Variable Name>=<Variable Value>
RUN <Command(s) Ran Inside Container>
RUN <Command(s) Ran Inside Container>
COPY <Host Location> <Container Location>
CMD ["node", "<Copied location>/server.js"] // Command to Start the App

// docker build -t <New Image Name>:<New Image Version> .

//// OLD VERSION
FROM ubuntu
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
## Build Dockerfile
```
sudo docker build -t <image tag name> <location of files for the build>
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
## Remove an Image
Make sure all containers are stopped.
```
sudo docker rmi <image name>
```
## Remove All Images
```
sudo docker rmi $(sudo docker images -q)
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
sudo docker run <image> <command>
```
Add -it to the command for an interactive terminal.
### Run Container in the Background/Detached Mode
```
sudo docker run -d <image>
```
### Bring Container to the Foreground
```
sudo docker attach <container name or ID>
```
### Detach and Keep Container Running
Enter this sequence to detach a container and leaving it running: *ctrl + p then ctrl + q*
### Run Container then on Exit Remove the Container Process
```
sudo docker run --rm <image>
```
### Run an Image Command
Used to run a command in a detached container, and if the container is being ran in the foreground in another terminal window.
```
sudo docker exec <container name> <command>
```
## Resource Contraints
```
sudo docker run --memory="4g" <image name> <command> // b, k, m, or g. Minimum is 4M.

sudo docker run --cpu-shares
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
## Remove Stopped Container from the Processes List
NAMES = Container Name
```
sudo docker rm <container name>
```
## Remove All Stopped Containers from the Processes List
```
sudo docker rm $(sudo docker ps -a -q)
```
# Networking
### List Networks
```
sudo docker network ls
```
### View Network Settings
The variables will be in the JSON under NetworkSettings -> Networks
```
sudo docker inspect <image name>
```
## Default Networks
To access the default networks.
```
sudo docker run <image name> --network=<driver name>

sudo docker run <image name> // Bridge Network
sudo docker run <image name> --network=none // No Network
sudo docker run <image name> --network=host // Host Network
```
## User-Defined Networks
### Create a Named Network
```
sudo docker network create <network name>
```
### Run a Container in a Network
```
docker run --rm -it --net <network name> --name <server name> <image name> <command>
```
```
sudo docker network create --driver <driver name> --subnet 182.18.0.0/16 custom-isolated-network
```
## Port Mapping
```
sudo docker run -p <host port>:<container external port> <container name>
```
External port refers to the port in which the browser or application will access the containers host. *Example: Port 80*
## Volume Mapping
Used to persist data.
```
docker run -v <map to host location>:<map to container location> <container name>
OR
docker run -v <map to container location> <container name>
docker run --volumes-from <container name>    // To use a volume on a currently running container
```
Example: sudo docker run -v /opt/datadir:/var/lib/mysql mysql
## Container Environments Variables
### Set Variable
```
sudo docker run -e <variable name>=<value> <image name>
```
### View Variables
The variables will be in the JSON under Config -> Env
```
sudo docker inspect <container name>
```
## Embedded DNS
Connecting one container to the another.
```
mysql.connect(<container name>) // MySQL connection
```
# Image Commands

# Storage
## File System
By default files are stored under */var/lib/docker*
```
/var/lib/docker
-> /aufs
-> /containers // stores docker containers
-> /image // stores docker images
-> /volumes // stores volumes created by the docker containers
```
## Persistent Volumes
Create a place to store persistent data.
### Create Volume in the Volumes Directory
```
sudo docker volume create data_volume
```
### Volume Mount
Mounts a volume in the *volumes* directory on the image.
```
sudo docker run -v data_volume:/var/lib/mysql mysql
```
### Bind Mount
Automatically mounts a volume in the specified location on the image.
```
sudo docker run -v /data/mysql:/var/lib/mysql mysql
```
### --mount Option (Recommended)
*source* is the location on the host and *target* is the location on the container.
```
sudo docker run --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql
```
## Storage Drivers
AUFS (Ubuntu default), ZFS, BTRFS, Device Mapper, Overlay, and Overlay2

# Docker Compose
Used to run multiple images in a stack with a YML file.
```
// docker-compose.yml
version: 1.0
services:
  <Name of Service 1>:
    image: <Image Name to Pull>
    ports:
      - <Container External Port>:<Container Internal Port>
    volumes:
      - <Volume Name>:<Volume Location Path on Host>
    environment:
      - <Variable Name>=<Variable Value>
  <Name of Service 2>:
    image: <Image Name to Pull>
    ports:
      - <Container External Port>:<Container Internal Port>
    environment:
      - <Variable Name>=<Variable Value>
volumes: 
  <Volume Name>:
    driver: local

//// OLD VERSION
version: <version number>
services:
    <key value>: // docker run -d --name=<key value> -p <host port>:<external port> --link <linked --name> <image name>
        image: <DockerHub image name> OR build: <name of local image>
        ports:
            - <host port>:<external port>
        links:
            - <link name>
        depends_on:
            - <key value> // Makes user the dependent container is started before this container.
        networks:
            - <network name> // The network(s) the container resides in and has access to.

    main-container:
        ...
    web: // docker run -d --name=web -p 5000:80 --link database web-app
        image: web-app OR build: ./web-app
        ports:
            - 5000:80
        links:
            - database
        depends_on:
            - main-container
        networks:
            - front-end
networks:
    <network name>:
    front-end:
    back-end:
```
## Running a Docker Compose File
```
sudo docker-compose up
```

# Miscellaneous
## Archive Docker Images
Used to backup images.
### Saving Image(s)
```
docker save -o <archive-name>.tar.gz <image-name>:<tag> <image2-name>:<tag>
```
### Loading Archived Image(s)
```
docker load -i <archive-name>.tar.gz
```
## MySQL
### Create a Volume for MySQL
```
docker volume create <volume name>
```
### Starting a MySQL Container with a Persistent Database
```
docker run -d -p 3306:3306 -v <local volume>:/var/lib/mysql --name <container name> -e MYSQL_ROOT_PASSWORD=<root password> <image name>
```
### Accessing a Running MySQL Container
```
docker exec -it <container name> bash
```
## Installing Utilities in an Ubuntu Container
### Installing Nano
```
apt install vim nano
```
# Examples
```
sudo docker run -it -p 5000:80 php:apache-buster bash
```
```
docker cp containerName:/location/in/container /copy/to/location
```