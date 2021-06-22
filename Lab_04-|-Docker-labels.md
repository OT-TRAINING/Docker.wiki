# Lab_04 | Docker labels 

# What are the Labels?

Labels are metadata, meaning they don’t affect the functionality or configuration of the image or container, but you can inspect them. You can put them on images, containers, networks, volumes, etc.

# Labeling Containers

Now We’ll show how to use different labels for specific containers. We’ll create three containers from our image with different labels: one with the type=primary label, and two with type=secondary label:

                               `docker run -it --label <key=value> -d <imagename>`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/57c701c4ec561abf476a739617be9c7a272a3cc1/image/labels.png)

We can now inspect the labels on these containers in the same way as with image labels:

                              `docker inspect --format='{{.Config.Labels.type}}' <container ID>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/8e96e86d102ab9c7ab766a7f7a9afa8127782ad6/image/inspectlabels.png)


## Docker container labels filters


Inspecting the labels is not the only thing We can do with them — We can also use labels for filtering. For example, We can list all containers with secondary label like this:

                                   `docker ps --all --filter label=<key>=<value>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/f5ca07db23391e94896b41e66067f2e691878a30/image/filerts.png)


# Docker Container Run with User

When we run a new container on docker its run as a root, root (id = 0) is the default user within a container. The image developer can create additional users. Those users are accessible by name. When passing a numeric ID, the user does not have to exist in the container.

The developer can set a default user to run the first process with the Dockerfile USER instruction. When starting a container, the operator can override the USER instruction by passing the -u option.

                                       `docker run -it -u <username> -d <imagename>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/5017fb9c9288057eb0a3c6c5498dfd208bf8b99f/image/runuser.png)

