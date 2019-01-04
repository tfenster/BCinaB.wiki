# Welcome to the Business Central in a Box (BCinaB) wiki!

## Installation and usage instructions
This assumes that you already have installed Docker on Windows 10 (1809 or later) or Windows Server 2019 or later

### Windows 10
1.	Download https://raw.githubusercontent.com/tfenster/BCinaB/master/stuff/docker-compose.yml and put in a folder, say c:\bcinab
2. You should already have Docker Compose as it comes with Docker on Windows. To make sure, open a cmd and run `docker-compose`. This should give you usage instructions for Docker Compose

Continue with the steps below "On both OS"

### Windows Server 2019

1.	Download https://raw.githubusercontent.com/tfenster/BCinaB/master/stuff/docker-compose.server2019.yml, rename it to docker-compose.yml and put in a folder, say c:\bcinab
2.	If you haven’t already, install Docker Compose as described here https://docs.docker.com/compose/install/#install-compose, tab "Windows". The instructions for Windows Server 2016 also work on 2019

Continue with the steps below "On both OS"

### On both OS
3.	Open an admin cmd in the folder created in step 1
4.	Get in contact with me through https://twitter.com/tobiasfenster or tobias.fenster (at) axians-infoma.de to get the login credentials for my private container repo
5.	Run `docker-compose up` and wait until it has finished. It will pull two images and run them, so it might take a bit
6.	Open a browser at http://localhost:8080
7.	You should see the initial BCinaB frontend including at least two running containers. Those are providing BCinaB, if you stop one of them, it will no longer work
8.	To stop and remove BCinaB, run `docker-compose down`

### What happens when the host machine restarts
During restart unfortunately the latest Windows versions lose the Docker networks (see https://github.com/moby/moby/issues/38358). That means that you can’t simple restart the containers. The most failsafe way would be `docker-compose down` (removes everything) and then `docker-compose up` again. That should create everything again and also only take a couple of seconds

### How to update to a new release
1. Repeat step 1 above for your operating system
2. Run `docker-compose up` again. This will pull the new release and update your containers

###  How to get notified if a new release is available
Follow the instructions [here](https://help.github.com/articles/watching-and-unwatching-releases-for-a-repository/) and you will get a notification when a new release is available