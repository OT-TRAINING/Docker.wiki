# Lab_03 | Resource Utilization, Environment Variables and Health Check

## Resource Utilization

<p> By default, Docker containers have access to the full RAM and CPU resources of the host. Leaving them to run with these default settings may lead to performance bottlenecks.

If you don’t limit Docker’s memory and CPU usage, Docker can use all the systems resources.

**In this lab, we learn how to limit memory and CPU usage of Docker containers**. </p>

### Limit Docker Container Memory Access
There are several RAM limitations you can set for a Docker container. Some of them include:
* Configuring the maximum amount of memory a container can use.
* Setting the soft limit for the amount of memory assigned to a container.

**To limit the maximum amount of memory usage for a container, add the --memory option to the docker run command. Alternatively, you can use the shortcut -m.**

The command should follow the syntax:
```sudo docker run -it --memory=”[memory_limit]” [docker_image]```
The value of memory_limit should be a positive integer followed by the suffix b, k, m, or g (short for bytes, kilobytes, megabytes, or gigabytes).

We run an instance of an DB container and set the memory limit to .75 GB, the command is:

```$ docker run -itd -m="0.75g" opstree/empms-db:1.0```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/3.1.PNG"> </p>

**Alternatively, we can set a soft limit (--memory-reservation) which warns when the container reaches the end of its assigned memory but doesn’t stop any of its services.**
 

```$ docker run -itd -m="0.75g" --memory-reservation 500m opstree/empms-db:1.0```

To validate, use docker inspect command ```$ docker inspect <container_name/id>```

### Limit Docker Container CPU Usage

<p> Just like RAM usage, Docker containers don’t have any default limitations for the host’s CPU. Giving containers unlimited CPU usage can lead to issues. There are several ways to define how much CPU resources from the host machine you want to assign to containers. </p>

We limit the CPU usage to half of 1

```$ docker run -itd --cpus=".5" opstree/empms-db:1.0```

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/3.2.PNG"> </p>

You can also use the ``--cpu-shares`` option to give the container a greater or lesser proportion of CPU cycles. **By default, this is set to 1024.**
To run a container with lesser CPU shares, run:

```$ docker run -it --cpus-shares=”700” opstree/empms-db:1.0```

## Environment Variable

We override ENV entries in images when starting containers, by specifying your own values. When using the Docker commandline, this looks this way:
```$ docker run -e "env_var_name=another_value" alpine env```

We override the sql root password using env variables flag :

```$ docker run -itd -e MYSQL_ROOT_PASSWORD="ethanhunt" opstree/empms-db:1.0```

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/3.3.PNG"> </p>

To validate, exec inside the container and print out the value of the root password using : ```$ echo MYSQL_ROOT_PASSWORD```



