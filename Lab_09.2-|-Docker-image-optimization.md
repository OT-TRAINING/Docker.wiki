# Lab_09.2 | Docker image optimization

# Best practices for writing Dockerfiles

By optimization of Docker images, we mean two general strategies:

* reducing the time of image building to speed up the CI/CD flow;
* reducing the image size to speed up the image pull operations and cut costs of storing build artifacts.

## Docker image size inspection

You can review your Docker image creation history layer by layer and see the size of each layer. This will allow you to focus on the most significant parts to achieve the biggest reduction in size.


                                          `docker image history <image name>`

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/history.png)

## Docker build time inspection

When it comes to measuring timings of Dockerfile steps, the most expensive steps are COPY/ADD and RUN. Duration of COPY and ADD commands cannot be reviewed(unless you are going to manually start and stop timers), but it corresponds to the layer size, so just check the layers size using docker history and try to optimize it.


As for RUN, it is possible to slightly modify a command inside to include a call to `time` command, that would output how long did it take



                                                      `RUN time <COMMAND>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/d694ba775783367b50f265495748f57010271f26/image/time.png)


## Reducing the image size

It is always wise to choose a lightweight alternative for an image. In many cases, they can be found on existing platforms: the Canonical, for example, announced the launch of the Minimal Ubuntu, the smallest Ubuntu base image. It is over 50% smaller than a standard Ubuntu server image, and boots up to 40% faster. The new Ubuntu 18.04 LTS image from DockerHub is now the new Minimal Ubuntu 18.04 image.

There are even more lightweight alternatives for Ubuntu, for example the Alpine Linux

![](https://github.com/00rahulguptadevops/Test-Lab/blob/b5804bca7449f4f5d78b9d058f15e0ad2a6ff717/image/imagesize.png)


## Cleanup commands


Another useful strategy to reduce the size of the image is to add cleanup commands to apt-get install commands. For example, the commands below clean temporary apt files left after the package installation:

![](https://github.com/00rahulguptadevops/Test-Lab/blob/b5804bca7449f4f5d78b9d058f15e0ad2a6ff717/image/remove1.png)

you can use the rm command to manually remove obsolete files.

![](https://github.com/00rahulguptadevops/Test-Lab/blob/b5804bca7449f4f5d78b9d058f15e0ad2a6ff717/image/remove2.png)

Cleanup commands need to appear in the RUN instruction that creates temporary files/garbage. Each RUN command creates a new layer in the filesystem, so subsequent cleanups do not affect previous layers.


## Only necessary dependencies


The system usually comes up with recommended settings and dependencies that can be tempting to accept. However, many dependencies are redundant, making the image unnecessarily heavy. It is a good practice to use the --no-install-recommends flag for the apt-get install command to avoid installing “recommended” but unnecessary dependencies. If you do need some of the recommended dependencies, it’s always possible to install them by hand.


![](https://github.com/00rahulguptadevops/Test-Lab/blob/b5804bca7449f4f5d78b9d058f15e0ad2a6ff717/image/remove3.png)


## Intermediate images cleanup


# Reducing the build time



