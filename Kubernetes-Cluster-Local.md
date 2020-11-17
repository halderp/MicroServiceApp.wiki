## Local Cluster Setup

![](https://github.com/halderp/MicroServiceApp/blob/main/pngs/Local-Kubernetes.png)

## Generic Workflow
> * Create Images
> * Push the Images 
> * Setup Kubernetes Deployment and Services

## Creating Docker Images 

From the command line go the the directory where docker compose and docker compose override file are present.

* Run this command: `docker-compose build`
This will use the docker compose and docker override files to create 2 images.
> 1. phalder/userapi
> 2. phalder/alertsapi

## Pushing the Images to DockerHub

* Once the image creation is successful, use docker push to push these images. 
Run these commands: 
1. `docker push phalder/userapi`
1. `docker push phalder/alertsapi`kubectl get pods

If the images are successfully pushed ,it will be visible in the Docker hub web portal.

## Setup Kubernetes Deployment and Services
Make sure kubernetes is installed and configured in the system. This repo uses Docker for Windows . Enable Kubernetes for Docker for Windows from the Settings. From command line navigate to "deploy/k8s/MicroServiceFolder" folder. Kubernetes deployment files are created here.

* Run these commands: 

### User Service
> > * `kubectl apply -f mongo.yaml` or `kubectl rollout restart deployment [depl_name for user]`
> > * `kubectl apply -f mongo-configmap.yaml` or `kubectl rollout restart deployment [depl_name for user]`
> > * `kubectl apply -f mongo-express.yaml` or `kubectl rollout restart deployment [depl_name for user]`
> > * `kubectl apply -f users-depl.yaml` or `kubectl rollout restart deployment [depl_name for user]`

### Alert Service
> > * `kubectl apply -f redis-depl.yaml`
> > * `kubectl apply -f alerts-depl.yaml` or `kubectl rollout restart deployment [depl_name for alerts]`


if there are no errors then the pod should be created.  This can be checked via `kubectl get deployments` command or `kubectl get pods` command

### These commands may be useful for checking more details of the PODs, Deployment and Service
> `kubectl get deployments` 

> `kubectl get pods` 

> `kubectl get services` 

> `kubectl describe deployments`

> `kubectl describe service`

These deployment can be validated by opening the swagger pages for these services (Note: the APIs will not work as the backend db services are not set up yet)

| Microservice (POD)| Url:Port |Description |Swagger Page|
| --- | --- |--- |--- |
| Userservice | http://localhost:30007| User Service |http://localhost:30007/swagger/index.html |
| Alerrtservice | http://localhost:30008| Alert Service |http://localhost:30008/swagger/index.html |

