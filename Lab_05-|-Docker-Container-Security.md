# Lab_05 | Docker Container Security 

Docker is the most popular containerization technology. Upon proper use, it can increase the level of security (in comparison to running applications directly on the host). On the other hand, some misconfigurations can lead to downgrade the level of security or even introduce new vulnerabilities.

* Docker Run non root user

  > Configuring the container to use an unprivileged user is the best way to prevent privilege escalation attacks. This can be accomplished in three different ways as follows:


                                 `docker run -it -u <username> -d <image name>`


![](https://github.com/00rahulguptadevops/Test-Lab/blob/5017fb9c9288057eb0a3c6c5498dfd208bf8b99f/image/runuser.png)



* Limit capabilities (Grant only specific capabilities, needed by a co> ntainer)

>    > set of privileges that can be used by privileged. Docker, by default, runs with only a subset of capabilities. You can change it and drop some capabilities (using --cap-drop) to harden your docker containers, or add some capabilities (using --cap-add) if needed. Remember not to run containers with the --privileged flag - this will add ALL Linux kernel capabilities to the container.

>                     `docker run --cap-drop all --cap-add  <command > -u <user>  -it  -d <image name>`


> ![](https://github.com/00rahulguptadevops/Test-Lab/blob/f3e09233a5b9915cfc5cf11afdec672071994d69/image/cap.png)

> Now access docker container with exec command and try to install some software on running container



![](https://github.com/00rahulguptadevops/Test-Lab/blob/a3277585bae08af14baf0394acd15a34ef2ca64d/permission.png) 


## Use Trusted Images

When pulling an image from online registries, make sure it is from a secure, trusted source. The safest option is sticking to the official Docker hub. Avoid public third-party registries which lack control policies.


## Don't Expose the Docker Daemon Socket

Docker communicates with a UNIX domain socket called /var/run/docker.sock. This is the main entry point for the Docker API. Anyone who has access to the Docker daemon socket also has unrestricted root access.

Allowing a user to write to /var/run/docker.sock or exposing the socket to a container is a great security risk to the rest of the system. Doing so essentially gives it root privileges.

Mounting the Docker socket inside a container does not restrict it to privileged access within the container. It allows the container full control of the host and all other containers. Therefore, it is not a recommended practice.
