# This Page lays out deployment/run steps

## Pre Requisite 
This Solution requires docker software available on system for local run.  Steps to download docker [Docker Installation Step](https://docs.docker.com/get-docker/)

Docker Image for required component open source ( Kafka , zookeeper) developed code ( wiki-coordinator, wiki-reader, wiki-sink ) already pushed to docker repo.

### Deployment Step

Step 1:

Download docker compose file that combines required component to overall solution to run.  docker compose file is available within wiki-solution-package . Link for same is here : https://github.com/pratik1788/wiki-solution-package/blob/main/docker-compose.yml & ensure that docker engine is running.

Step 2: Using Terminal/Command Prompt Navigate to folder where above docker-compose file has been downloaded.

Step 3: Run docker-compose up -d 

Step 4: Validate that docker-coordinator app is fully up and connected with kafka ( as docker initialize image together , there will be few seconds till kafka is available and till that time app will retry to connect kafka.

Step 5 :  Open browser nad enter url : http://localhost:8080/swagger-ui.html#/

If swagger page is loaded then app is running.

### Steps to import file

Step 1: go to http://localhost:8080/swagger-ui.html#/

Step 2: click on  /import-request Post link. & enter payload as below to load file for 2012 year 01 month 01 day and 0th hour data

{
  "filenameToExtract": "pagecounts-20120101-000000.gz"
}

Expected Response body should show message as "Request to Load file has been successfully made. Please check import-status to get latest update"

Step 3: Track Import Status using /import-status/{fileName}. & enter same file name as parameter "pagecounts-20120101-000000.gz"

Response will lay down steps that are completed, look for "dataSinkSuccessful" as event name to ensure that file load is complete. It is observed that file load of 5 M record is taking around 20 minute.

### Steps to Analyze Data

Step 4 : find Top 10 Page by Language   go to data-analyzer-controller & click on /getTop10byLanguage/{yearMonthDay}/{hour}}

enter yearMonthDay as 20120101

hour as 0

Response will contain desired records.



# Steps to Build solution and push image to docker ( Not Needed unless we want to make code change and re build )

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



