The root folder of the repo contains all docker-compose files (docker-compose*.yml). Here is a list of all of them and what's their purpose, for different deployment needs.

## Run Locally (Default Linux Containers)

* docker-compose.yml: This file contains the definition of all images needed for running the App.
* docker-compose.override.yml: This file contains the base configuration for all images of the previous file.

Usually these two files are used together. The standard way to start the services from CLI is:

`docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d`

This will start the containers running locally, and it is the default development environment.