# This Page lays out deployment/run steps

## Pre Requisite 
This Solution requires docker software available on system for local run.  Steps to download docker [Docker Installation Step](https://docs.docker.com/get-docker/)

Docker Image for required component open source ( Kafka , zookeeper) developed code ( wiki-coordinator, wiki-reader, wiki-sink ) already pushed to docker repo.

Step 1:

Download docker compose file that combines required component to overall solution to run.  docker compose file is available within wiki-solution-package . Link for same is here : https://github.com/pratik1788/wiki-solution-package/blob/main/docker-compose.yml & ensure that docker engine is running.

Step 2: Using Terminal/Command Prompt Navigate to folder where above docker-compose file has been downloaded.

Step 3: Run 



# Steps to Build solution and push image to docker

Overall Solution consists of 3 Repository listed as below

https://github.com/pratik1788/wiki-coordinator
https://github.com/pratik1788/wiki-reader
https://github.com/pratik1788/wiki-sink

Check out all repository , to build and run test , prerequisite is to have maven installed , to check if maven is installed or not please use command "mvn -v" and validate that it runs successfully and provide version .

Use Terminal/Command Prompt to perform below steps 

Step 1:  navigate to folder where wiki-coordinator is downloaded and run "mvn clean package " command to build , run test and package application.
Step 2: Run command Docker build -t wiki-coordinator .
Step 3: ( Optional in case we want to publish image to repository ) : 
Run "docker images" command & get image id of wiki-coordinator
Run "docker image tag  fab3b82c7e66 pratik1788/wiki-coordinator"
Run "docker image push pratik1788/wiki-coordinator" command

Step 4 & 5 : Repeat same steps for wiki-reader and wiki-sink



