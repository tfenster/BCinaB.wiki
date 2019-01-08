# Welcome to the Business Central in a Box (BCinaB) wiki!

## Installation and usage instructions
This assumes that you already have installed Docker on Windows 10 (1809 or later) or Windows Server 2019 or later

### Installation
1.	Download https://raw.githubusercontent.com/tfenster/BCinaB/master/stuff/BCinaB.psm1 and put in a folder
2. If you are on **Windows Server** and didn't already install Docker compose, install it as described here https://docs.docker.com/compose/install/#install-compose, tab "Windows". The instructions for Windows Server 2016 also work on 2019. 
3. If you are on **Windows 10**, you should already have Docker Compose as it comes with Docker on Windows. To make sure, open a cmd and run docker-compose. This should give you usage instructions for Docker Compose 
4. Get in contact with me through https://twitter.com/tobiasfenster or tobias.fenster (at) axians-infoma.de to get the login credentials for my private container repo

### Start, stop and update
For all of the following tasks, open a PowerShell and run `Import-Module c:\full-path\BCinaB.psm1` where "full-path" needs to be replaced with the folder where you downloaded it
* Start: 
  * To start on Windows 10, run `Start-BCinaB`. 
  * To start on Windows Server, run `Start-BCinaB -DockerEnterpriseEdition`
  * If you want to use [NavContainerHelper](https://github.com/Microsoft/navcontainerhelper) integration, add `-NavContainerHelper`
  * After the command has finished, open a browser at http://localhost:8080. You should see the initial BCinaB frontend including at least two running containers. Those are providing BCinaB, if you stop one of them, it will no longer work
* Stop
  * Run `Stop-BCinaB`
* Update
  * Run `Update-BCinaB` (this will stop BCinaB, download the current version of the BCinaB compose files and start BCinaB again)

### What happens when the host machine restarts
During restart unfortunately the latest Windows versions lose the Docker networks (see https://github.com/moby/moby/issues/38358). That means that you can’t simple restart the containers. The most failsafe way would be `docker-compose down` (removes everything) and then `docker-compose up` again. That should create everything again and also only take a couple of seconds

###  How to get notified if a new release is available
Follow the instructions [here](https://help.github.com/articles/watching-and-unwatching-releases-for-a-repository/) and you will get a notification when a new release is available