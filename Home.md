# Welcome to the MicroServiceApp wiki!

## Getting Started
Sample application to demonstrate Microservices. It has 2 flavors:

### Basic
The basic scenario can be run locally using docker-compose, and also deployed to a local Kubernetes cluster.
**[More information will be added]**

* [Docker Compose Local](https://github.com/halderp/MicroServiceApp/wiki/Docker-compose-deployment)
* [Kubenetes Cluster Local](https://github.com/halderp/MicroServiceApp/wiki/Kubernetes-Cluster-Local)

### Advanced
The Advanced scenario can be run only in a Kubernetes cluster in Azure/AWS cloud
**[More information will be added]**
- Developer Workflows : 
   1) Pull only the microservice(s) which they are interested in and run the other services in cloud.
   2) Debug from Azure directly.

## Architecture overview
The architecture proposes a microservice oriented architecture implementation with multiple autonomous microservices (each one owning its own data/db).
![](https://github.com/halderp/MicroServiceApp/blob/main/pngs/Architecture.png)

## All applications and microservices

Each one below runs on a container to simulate a container based application. Real world application will have some container based services and some non-container based services
| Microservice (Container)| Url:Port |Description |Swagger Page|
| --- | --- |--- |--- |
| Userservice | http://localhost:8000| User Service |http://localhost:8000/swagger/index.html |
| Alerrtservice | http://localhost:8001 | Alert Service |http://localhost:8001/swagger/index.html |

| Infrastructure (Container)| Url:Port |Description |
| --- | --- |--- |
| mongodb| http://localhost:27017| mongodb |
| redis cache| http://localhost:6379| redis cache |