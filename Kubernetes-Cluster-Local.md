# Creating Docker Images and Pushing to DockerHub

From the command line go the the directory where docker compose and docker compose override file are present.

* Run this command: `docker-compose build`
This will use the docker compose and docker override files to create 2 images.
> 1. phalder/userapi
> 1. phalder/alertsapi

* Once the image creation is successful, use docker push to push these images. 
Run these commands: 
1. `docker push phalder/userapi`
1. `docker push phalder/alertsapi`

If the images are successfully pushed ,it will be visible in the Docker hub web portal.