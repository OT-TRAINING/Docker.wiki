# Lab_09 | DockerFile Concepts

# What is Dockerfile

A Dockerfile is a text document used to indicate to Docker a base image, the Docker settings you need, and a list of commands you would like to have executed to prepare and start your new container.

* It describes step-by-step instructions of all the commands you need to run to assemble a Docker Image.
* The docker build command processes this file generating a Docker Image in your Local Image Cache, which you can then start-up using the docker run command, or push to a permanent Image Repository.

## Create a Dockerfile

Creating a Dockerfile is as easy as creating a new file named “Dockerfile” with your text editor of choice and defining some instructions. The name of the file

# First Dockerfile
I am using this repo https://github.com/opstree/spring3hibernate.git for dockerfile demo

## Dockerfile

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/img1.png)


The first thing you will do when you start creating your Dockerfile is in indicate the base image. Your base image can be any existing Docker image but typically you will start with an operating system image or a specific application framework. Docker image I am using maven.


## Dockerfile Commands

### FROM 

FROM is the Dockerfile instruction to indicate the base image. For this Docker image we are using the officially published maven image on Docker Hub. Also notice the version of the Docker image we are using maven:3.3-jdk-8. From this version name you can see we will be using maven:3.3-jdk-8.

Be sure to always indicate a specific version of the base image you would like to use because you never know when the ‘Latest’ image will be changed.

### Label

LABEL maintainer — Optional field to let you identify yourself as the maintainer of this image. This is just a label (it used to be a dedicated Docker directive).

### WORKDIR

WORKDIR — Define the default working directory. For clarity and reliability, you should always use absolute paths for your WORKDIR. Also, you should use WORKDIR instead of proliferating instructions like RUN cd … && do-something, which are hard to read, troubleshoot, and maintain.



### COPY 

Defines files to copy from the Host file system onto the Container


### RUN 

Specify commands to make changes to your Image and subsequently the Containers started from this Image. This includes updating packages, installing software, adding users, creating an initial database, setting up certificates, etc. These are the commands you would run at the command line to install and configure your application. This is one of the most important dockerfile directives.








