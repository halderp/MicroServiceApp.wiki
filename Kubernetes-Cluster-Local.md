## Generic Workflow
> * Create Images
> * Push the Images 
> * Setup Kubernetes Deployment and Services

## Creating Docker Images 

From the command line go the the directory where docker compose and docker compose override file are present.

* Run this command: `docker-compose build`
This will use the docker compose and docker override files to create 2 images.
> 1. phalder/userapi
> 1. phalder/alertsapi

## Pushing the Images to DockerHub

* Once the image creation is successful, use docker push to push these images. 
Run these commands: 
1. `docker push phalder/userapi`
1. `docker push phalder/alertsapi`

If the images are successfully pushed ,it will be visible in the Docker hub web portal.

## Setup Kubernetes Deployment and Services
Make sure kubernetes is installed and configured in the system. This repo uses Docker for Windows . Enable Kubernetes for Docker for Windows from the Settings