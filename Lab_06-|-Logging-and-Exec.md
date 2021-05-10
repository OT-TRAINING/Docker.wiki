# Lab_06 | Logging and Exec

## Logging of Containers

With the ``docker logs`` command you can list the logs for a particular container. Default logging driver is json-file. A logging driver is a mechanism for getting info from your running containers.

## Let's Begin

First of all, to list all running containers, use the ``docker ps`` command.
```bash
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS               NAMES
ee41e9e8440f        opstree/empms-db:1.0   "docker-entrypoint.s…"   2 hours ago         Up 2 hours          3306/tcp            hopeful_hopper
```
Then, with the ``docker logs <cont_id/name`` command you can list the logs for a particular container.

``$ docker logs ee41``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/6.1.PNG"> </p>


Most of the time you’ll end up tailing these logs in real time, or checking the last few logs lines.

Using the ``--follow or -f`` flag will tail -f (follow) the Docker container logs:

`` $ docker logs ee41 -f``

The --tail flag will show the last number of log lines you specify:

``$ docker logs ee41 --tail 10``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/6.2.PNG"> </p>


## Docker Exec

In order to execute commands on running containers, you have to execute “docker exec” and specify the container name (or ID) as well as the command to be executed on this container.

``$ docker exec <options> <container> <command>``

We exec inside our db container :

``$ docker exec -it ee41 bash``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/6.3.PNG"> </p>


### Docker Exec Multiple Commands

In order to execute multiple commands using the “docker exec” command, execute “docker exec” with the “bash” process and use the “-c” option to read the command as a string.

``$ docker exec <container> bash -c "command1 ; command2 ; command3"``
