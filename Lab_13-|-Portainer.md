# Lab_13 | Portainer

## What is Portainer?

<p> Portainer is an open source tool for managing containerized applications.Portainer removes the complexity associated with orchestrators so anyone can manage containers. It can be used to deploy and manage applications, observe the behavior of containers and provide the security and governance necessary to deploy containers widely.</p>

## Features of Portainer
```
* Application Management
* Observability and Monitoring
* Governance & Security
* Platform Management
```
## Why Portainer?
```
* Simplify your app management
* Reduce your IT costs
* Secure your container platform
* Future proof your IT strategy
```
# Let's Begin

Here we will running portainer using Docker Image itself :

1. Portainer Pull Command
To install Portainer using Docker, you will first need to grab the latest version of Portainer container from the Portainer Docker Hub. This is the official Docker image for Portainer.

```shell
docker pull portainer/portainer
```
2. Set Portainer Configuration Parameters in Docker
After pulling the container with the latest version of Portainer, we need to configure the usage parameters such as download folders, port number, etc. for the service. Copy all lines in the code block below (it is one single command) and paste it into docker prompt.

```shell
sudo docker run -itd --name=portainer \
--restart=always \
-v /home/docker/portainer/data:/data \
-v /var/run/docker.sock:/var/run/docker.sock \
-e PGID=1001 -e PUID=1001 \
-p 9000:9000 \
portainer/portainer
```

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/15.1.PNG"> </p>


* ``sudo docker create --name=portainer \`` - Creates a new docker container with the name "portainer"
* ``--restart=always \`` - Starts the Portainer container automatically during boot.  If you don't want the container to be started automatically, you can skip this command.
* ``-v /home/docker/portainer/data:/data \`` - Specifies the location of the portainer config files. In this case, the config folder is located in /home/docker/portainer/ directory.
* ``-v /var/run/docker.sock:/var/run/docker.sock \`` - Specifies the location of the Docker connection. In this case, the config folder is located in /var/run/docker.sock.
* ``-e PGID=1001 -e PUID=1001 \`` - Specifies the user id in order to minimize permission issues that can arise between the host OS (Ubuntu) and the container.
* ``-p 9000:9000 \`` - Specifies the ports used by portainer . In this case, the port is 9000:9000.

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/15.2.PNG"> </p>


