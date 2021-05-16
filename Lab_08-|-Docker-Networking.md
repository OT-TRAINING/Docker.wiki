# Lab_08 | Docker Networking


<p> Docker networking is basically used to establish communication between the docker containers and the outside world via host machine or you can say it is a communication passage through which all the isolated containers communicate with each other in various situations to perform the required actions. This lab defines some basic Docker networking concepts and prepares you to design and deploy your applications to take full advantage of these capabilities. </p>

## Let's Begin

To manage network operations, like creating a new network, connecting a container to a network, disconnect a container from the network, listing available networks and removing networks etc., we use the following command:

``$ docker network``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/8.1.PNG"> </p>


Types of docker network drivers : 

To list all your networks, run:

``$ docker network ls``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/8.2.PNG"> </p>


**Here, will bring up our microservice application in total using networking concept and host it on our local system:** 

Let’s have some short introduction on all of them:

- Bridge network : When you start Docker, a default bridge network is created automatically. A newly-started containers will connect automatically to it. You can also create user-defined custom bridge networks. User-defined bridge networks are superior to the default bridge network. A bridge network uses a software bridge which allows containers connected to the same bridge network to communicate, while providing isolation from containers which are not connected to that bridge network.

Creating our very own bridge network : 

``$ docker network create ot-micro -d bridge``

<p> <img src="https://github.com/OT-TRAINING/Docker/blob/main/Images/8.3.PNG"> </p>


Now, will bring our DB up of mysql using multiple concepts which we have performed before like exposing ports, environment variable and including the network concept which will help our container to run on user created network.

``$ docker run -itd --name empms-db -p 3306:3306 -e MYSQL_DATABASE="attendancedb" --net ot-micro opstree/empms-db:1.0``

#### Attendance Setup

So MySQL service is up and running, so now we can build and deploy the attendance service. To read more about this component please check [Application Introduction | OT-Microservice](https://github.com/OT-TRAINING/Docker/wiki/Application-Introduction-%7C-OT-Microservices)

``$ docker run -itd --name empms-attendance -p 8081:8081 --net ot-micro opstree/empms-attendance:1.0``


#### Gateway Setup

The frontend uses the gateway to communicate with all services, so we need to set up the gateway service before we can hop to frontend service. 

```shell
docker run -itd --name empms-gateway -p 8080:8080 --net ot-micro opstree/empms-gateway:1.0
```

#### Frontend Setup

So gateway application is up, now we can deploy the frontend application. 

```shell
docker run -itd --name empms-frontend -p 5000:5000 --net ot-micro opstree/empms-frontend:1.0
```

#### Webserver Setup

For accessing the frontend application and manage its routes, we have to set up or web server as well. 

```shell
docker run -itd --name empms-webserver -p 80:80 --net ot-micro opstree/empms-webserver:1.0
```

Once the webserver is up, we can validate the attendance functionality from the frontend.

The application UI will look like this:-


<div align="center">
  <img src="https://github.com/opstree/OT-Microservices-Training/raw/master/static/frontend.png">
</div>

## Bonus Lab

So in the above steps, we enabled the attendance functionality of the application, but other functionalities are still not active because we haven't deployed the other microservice/components.

For deploying the other microservice first thing we need to deploy is elasticsearch as database.


