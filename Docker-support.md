### Grott 2.2.1. supports docker containers

#### Grott images are available at docker hub: 
* ledidobe/grott (or ledidobe:grott:latest) for the standard build 
* ledidobe/grottrpi (or ledidobe:grottrpi:latest) for the armv32 build (to support older Raspberry PI boards). 

#### Environmentals are important!!!!
The docker images created using the default values. This will be sufficient to run grott only the MQTT ip address needs to be  specified at container startup
<br> MQTT I{ and other settings of Grott can be set at docker container run time by specifying environmentals (see configuration page which environmentals are available). 

#### Simple docker startup with MQTT:
##### docker run -d --network=host --restart on-failure -e gmqttip="192.168.0.206" ledidobe/grott. 
* --network host will force grott container to use IP address of the server
* --restart on-failure means allow the restart of the grott container after a failure

#### Simple docker startup with PVOuput.org send and command blocking enabled:
##### docker run -d --network=host --restart on-failure -e gnomqtt="True" -e gblockcmd="True" -e gpvoutput="True" -e gpvapikey="apikey" -e gpvsystemid="systemid" ledidobe/grott

#### Docker documentation in /docker directory on github 
* dockerfile: file used for creating the standard docker container 
* dockerrpi: file used for creating the RPI ARMV32 docker container 
* docker-compose.yml: example yaml file to be used with docker-compose (most important environment variables are defined)
 

