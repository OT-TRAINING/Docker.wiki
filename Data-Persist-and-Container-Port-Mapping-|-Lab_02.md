# Data Persist and Container Port Mapping | Lab_02

<p> Before starting and exploring the concept of Docker Volume, we will get through docker file system. Docker images are stored as series of read-only layers. When we start a container, Docker takes the read-only image and adds a read-write layer on top. If the running container modifies an existing file, the file is copied out of the underlying read-only layer and into the top-most read-write layer where the changes are applied. The version in the read-write layer hides the underlying file, but does not destroy it -- it still exists in the underlying layer. When a Docker container is deleted, relaunching the image will start a fresh container without any of the changes made in the previously running container -- those changes are lost. </p>

**Within the Union File System, Docker came up with the concept called volumes, which enabled us to persist data and share between containers.**

## What is Docker Volume?

Docker volumes are a widely used and useful tool for ensuring data persistence while working in containers.

There are three main use cases for Docker data volumes: 
* To keep data around when a container is removed
* To share data between the host filesystem and the Docker container
* To share data with other Docker containers

## Let's begin

There are several ways to initialise volumes, with some subtle differences that are important to understand. The most direct way is declare a volume at run-time with the -v flag:

```bash
$ docker run -it --name doc-vol -v /data opstree/empms-db:1.0 bash
$ ls /data
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/new2.1.PNG"> </p>
<p> This will make the directory /data inside the container live outside the Union File System and directly accessible on the host. Any files that the image held inside the /data directory will be copied into the volume. We can find out where the volume lives on the host by using the docker inspect command on the host (open a new terminal and leave the previous container running if you're following along): </p>

```bash
$ docker inspect -f "" doc-vol | jq .  # jq need to be installed

And would see something like:
 {
        "Type": "volume",
        "Name": "5b81e8d05339cdc59294b9a643a7ce01475038ab72a11a08bca123a9c713fee6",
        "Source": "/var/lib/docker/volumes/5b81e8d05339cdc59294b9a643a7ce01475038ab72a11a08bca123a9c713fee6/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "",
        "RW": true,
        "Propagation": ""
      },
```
Output tells us that Docker has mounted ``/data`` inside the container as a directory somewhere under ``/var/lib/docker``. Let's add a file to the directory from the host:

```
$ touch /var/lib/docker/volumes/5b81e8d05339cdc59294b9a643a7ce01475038ab72a11a08bca123a9c713fee6/_data/dee.txt
```
Then switch back to our container and have a look:

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.2.PNG"> </p>
Changes are reflected immediately as the directory on the container is simply a mount of the directory on the host.

## OR 

We can also create volumes using the docker volume create command:

```bash
$ docker volume create --name backup-volume
$ docker volume list
$ docker inspect volume backup-volume
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.3.PNG"> </p>
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.4.PNG"> </p>

Which we can then attach to a container at run-time e.g:

```bash
$ docker run -itd --name vol-mount -v backup-volume:/data opstree/empms-db:1.0
$ docker inspect -f "" vol-mount | jq .
 Output:
{
        "Type": "volume",
        "Name": "backup-volume",
        "Source": "/var/lib/docker/volumes/backup-volume/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "z",
        "RW": true,
        "Propagation": ""
      }
```
This example will mount the ``backup-volume`` volume at ``/data`` inside the container.

## Sharing Data

To give another container access to a container's volumes, we can provide the ``--volumes-from`` argument to docker run. For example:

```bash
First, create a test.txt file in backup-volume volume created above at it's mount point from the host machine
$  touch /var/lib/docker/volumes/backup-volume/_data/test.txt

Now, check the container /data directory changes would have been reflected.

$ docker exec -it vol-mount bash
$  ls data/
Output: test.txt
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.5.PNG"> </p>

Now, to give another container access to a container's volumes, we run another container name ``vol-mount1`` sourcing volume from previous cretaed container shown below:

```bash
$ docker run -it --name vol-mount1 --volumes-from vol-mount opstree/empms-db:1.0 bash
$ ls data/
Output: test.txt
```
<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/2.6.PNG"> </p>

<p> This works whether vol-mount is running or not. A volume will never be deleted as long as a container is linked to it. </p>

---
There is another major use case for volumes that can only be accomplished through the -v flag -- mounting a specific directory from the host into a container. For example:
```bash
$ docker run -itd --name vol-mount2 -v /home/backup_data:/data opstree/empms-db:1.0 
```
Will mount the directory ``/home/backup_data`` on the host as ``/data`` inside the container. Any files already existing in the ``/home/backup_data`` directory will be available inside the container. This is very useful for sharing files between the host and the container, for example mounting source code to be compiled.


