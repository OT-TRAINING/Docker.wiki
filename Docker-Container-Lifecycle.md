# Welcome to the Docker Lifecycle wiki!

# Docker Container Lifecycle

Containers are very fast and boot up quickly because they don't need the extra load of a hypervisor in comparison to the virtual machines because they run directly within the host machine's kernel. Now first let's understand the Docker Container Lifecycle.

<p align="center"> <img src="https://github.com/tanya-sapra/Demo-Lab/blob/main/images/Lifecycle.png" width="600" height="400"> </p>

## Docker Container Lifecycle Management

When you work with containers, there are different states that you will come across. The states are as follows, and we will discuss all this in this lab:
1. Created: The container is only created but it has not yet started
2. Running: The container is running with all its processes
3. Paused: The process inside the container have been paused
4. Stopped: The process inside the container have been stopped 
5. Deleted: The container is in a dead state


## Let's Begin

For starting any of microservice of an application we need the source code to build the application and when we are saying we will cover this by using Docker so we have already build are docker images of our application and have them published to public repository. To understand the basic concept of Docker Container life Cycle will just use the solely image of frontend of our application which will give you the kickstart to get started with Docker.


## Image Pull 

To start with Docker or to play with containers we need an image first, lets pull the image of our application form the docker hub:

```bash
$ docker pull opstree/empms-frontend:2.0
$ docker images # To check docker images in your system
```

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/1.PNG"> </p>

Once, now we have pulled the Image, let's run the container out of it

```bash
$ docker run -itd opstree/empms-frontend:2.0
$ docker ps # To check running containers 
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.PNG"> </p>


Now, let's check how to stop a running container

```bash
$ docker stop <container ID/Container Name>
$ docker ps -a # To check all the containers of any state running, stopped or exited.
```

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/3.PNG"> </p>

Let's start our container back which has been stopped 
```bash
$ docker start <container ID/Container Name>
$ docker ps
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/4.PNG"> </p>

Till now we saw, the container is running in background/detached mode using ``-d`` option but what if we want directly to enter into the container and execute some commands or get some specific resources,

```bash
$ docker run -it opstree/empms-frontend:2.0
```
Also, if container running in background and still want to access it to perform some actions then

```bash
$ docker exec -it <container ID/container Name> bash
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/5.PNG"> </p>

Now, what if we want to remove the running container completely, then
```bash
$ docker stop <container ID/Container Name>
$ docker rm <container ID/Container Name>
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/6.PNG"> </p>

Till now, we saw how to get started with Docker like pulling image from docker registry, watching out images present in our system, running out containers using the image, stopping, starting and removing them at last. But we haven't seen the UI of our application up and running in front of us. And when we talk about the the application then definitely it would be having some database dependencies etc.

All this how to bring up the database dependencies in picture, from the checking the UI up and running on our local system would be covered in our upcoming Lab. 