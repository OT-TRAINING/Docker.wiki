# Docker Networking

This topic defines some basic Docker networking concepts and prepares you to design and deploy your applications to take full advantage of these capabilities.

# Network drivers

* Bridge: 
    The default network driver. If you don’t specify a driver, this is the type of network you are creating. Bridge networks are usually 
    used when your applications run in standalone containers that need to communicate

* Host:
    For standalone containers, remove network isolation between the container and the Docker host, and use the host’s networking directly

* Overlay: 
    Overlay networks connect multiple Docker daemons together and enable swarm services to communicate with each other. You can also use 
    overlay networks to facilitate communication between a swarm service and a standalone container, or between two standalone containers on 
    different Docker daemons. This strategy removes the need to do OS-level routing between these containers

# Create and Manage Bridge Network

## Create docker network

                                       docker network create --driver bridge <network-name>




![](https://github.com/00rahulguptadevops/Test-Lab/blob/d13707265d6ec0288db826bce8de4af9892d3fa3/image/createvolume.png)


## List docker network



                                          docker network ls



![](https://github.com/00rahulguptadevops/Test-Lab/blob/3a38c49643a409897ae1f61612f0c801861fa2c5/image/dockernetworkls.png)


## Inspect docker network

                                     docker network inspect <network-name>


![](https://github.com/00rahulguptadevops/Test-Lab/blob/3a38c49643a409897ae1f61612f0c801861fa2c5/image/instspectnetwork.png)


## Run docker with custom network

                              docker run -itd --network <network-name> nginx:latest


![](https://github.com/00rahulguptadevops/Test-Lab/blob/3a38c49643a409897ae1f61612f0c801861fa2c5/image/runwithnetwork.png)
