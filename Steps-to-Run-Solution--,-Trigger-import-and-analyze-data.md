# This Page lays out deployment/run steps

## Pre Requisite 
This Solution requires docker software available on system for local run.  Steps to download docker [Docker Installation Step](https://docs.docker.com/get-docker/)

Docker Image for required component open source ( Kafka , zookeeper) developed code ( wiki-coordinator, wiki-reader, wiki-sink ) already pushed to docker repo.

Step 1:

Download docker compose file that combines required component to overall solution to run.  docker compose file is available within wiki-solution-package . Link for same is here : https://github.com/pratik1788/wiki-solution-package/blob/main/docker-compose.yml & ensure that docker engine is running.

Step 2: Using Terminal/Command Prompt Navigate to folder where above docker-compose file has been downloaded.

Step 3: Run 



# Steps to Build solution and push image to docker