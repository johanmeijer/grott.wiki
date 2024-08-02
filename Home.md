## Welcome to the Grott wiki!

### Grott: The Growatt inverter monitor
#### Before using grott please read: (see: [https://github.com/johanmeijer/grott/wiki/@disclaimer,-statement-of-use-and-limitations}](https://github.com/johanmeijer/grott/wiki/@disclaimer,-statement-of-use-and-limitations%7D)

The growatt inverter sends log data to the growatt website at the internet. At this website (or with the mobile app) you can see detailed information on how the inverter is performing. 

**Grott** will monitor and process this data (containing information about performance and status of the inverter) and send this to: 

* MQTT (default) \
https://github.com/johanmeijer/grott/wiki/MQTT
* PVOutput.org \
https://github.com/johanmeijer/grott/wiki/PVOutput.org-support
* InfluxDB (V1 and V2) \
https://github.com/johanmeijer/grott/wiki/InfluxDB-Support
* Using the extension functionality you can add your own processing and output functionality \
https://github.com/johanmeijer/grott/wiki/Extensions
 
MQTT can be used to distribute the data to other applications like: NodeRed, Grafana (using InfluxDB), Home Assistant, OpenHab and Domoticz. Descriptions and examples are available in the Wiki 

The program is written in python and runs under Linux, Windows and is available in a docker container on Docker Hub. \
For more information see: https://github.com/johanmeijer/grott/wiki/Docker-support) \
Containers are available at: https://hub.docker.com/u/ledidobe).  

Grott can be started from the command line or as a service. \
For linux: https://github.com/johanmeijer/grott/wiki/Grott-as-a-service-(Linux) \
For windows: https://github.com/johanmeijer/grott/wiki/Grott-as-a-service-(Windows)

To monitor the growatt data, the network traffic needs to be routed via the system Grott is running \
(see: https://github.com/johanmeijer/grott/wiki/Rerouting-Growatt-Wifi-TCPIP-data-via-your-Grott-Server).  

Command Blocking / Filtering protects the inverter from being controlled (hacked) from outside while data exchange with server.growatt.com for reporting is still active.  /
For more information see: https://github.com/johanmeijer/grott/wiki/Command-blocking-(Protect-your-inverter)

Please see this wiki for more information and installation details. A short first time installation description is available at: https://github.com/johanmeijer/grott/wiki/@-First-time-installation 

#### Grott is a "hobby" project you can use it privately as it is (with the potential errors and imperfections). Remarks and requests for improvement are welcome. 

# Version History 
## New in Version 2.5.x  
Improved dynamic data processing  and dynamic generation of output allowing: 
* add new output (values) without changing code (using external layout definitions)
* rename keywords in MQTT JSON message and influxDB to own naming convention 
* format the verbose output values

see: https://github.com/johanmeijer/grott/wiki/Grott-advanced-(customize-behaviour)   
<br> 
Added new outout values to mqtt and influxDB to support 3 phase grid connection (actual information on voltage, current and power delivered), total active worktime (in 0.5 S) and energy generation per PV string (day and total)
## New in Version 2.4.0  
Introduce possibility to add extensions for additional (personalized) processing. 
<br> 
see: https://github.com/johanmeijer/grott/wiki/Extensions

## New in Version 2.3.1  
Direct output to inlfuxdb (v1 and v2)   
<br> 
see: https://github.com/johanmeijer/grott/wiki/InfluxDB-Support
## New in Version 2.2.6  
Mulitiple inverter (multiple system id's) support in PVOutput.org 
<br> 
see: https://github.com/johanmeijer/grott/wiki/PVOutput.org-support 

#### Be aware: Wiith this release the default grott.ini moved to examples directory 
This file is deleted from the grott default directory to simply github installation (not overwrite your settings). 
It is advised to copy this file into the Grott default directory (and customise it) during first time installation 

## New in Version 2.2.1  
#### Automatic protocol detection and processing
Limited .ini configuration needed (inverterid, encryption, offset and record layout is automaticially detected)
#### Direct output to PVOutput.org (no mqtt processing needed). 
Specify pvoutput = True and apikey and systemid in .ini file to enable it. 
#### Docker support 
2 docker containers are created ledidobe/grottrpi (specific old RPI with ARM32) and ledidobe/grott (generic one, tested on synology NAS and Ubuntu). See https://hub.docker.com/search?q=ledidobe&type=image. 
#### Command Blocking / Filtering
with blockcmd = True specified in .ini (configure/reboot) commands from outside to the inverter are blocked. This protects the inverter from beeing controlled from the outside while data exchange with server.growatt.com for reporting is still active.  
#### Use date/time from data record
If date/time is available in the data (inserted by the inverter) this will be used. In this way buffered records will be sent with the original  creation time (in the past). 
If date/time is not available in the data record the server time will be used (as it was originally). 
In the mqtt message the  key buffered is added (yes/no) which indicates that the message is from the buffer (past) or actual. 

## Version 2: Introduction of 2 modes support: sniff and proxy. 

In sniff mode (default and compatable with older Grott versions) IP sniffering technology is used (based on: https://github.com/buckyroberts/Python-Packet-Sniffer). In this mode the data needs to be "re-routed" using linux IP forwarding on the device Grott is running. In this mode Grott "sees" every IP package and when a Growatt TCP packages passes it will be processed and a MQTT will be sent if inverter status information is detected. 

With the proxy mode Grott is listening on a IP port (default 5279), processes the data (sent MQTT message) and routes the original packet to the growatt website. 

The proxy mode functionality can be enabled by: 

- mode = proxy in the conf.ini file 
- m proxy parameter during startup

Pro / Cons: 

    sniff mode
    + Data will also be routed to the growatt server if Grott is not active
    - All TCP packages (also not growatt) need to be processed by Grott. 
      This is more resource (processor) intesive and can have a negative impact on the device performance.
    - Configure IP forwarding can be complex if a lot of other network routing is configured (e.g. by Docker). 
    - Sudo rights necessary to allow network sniffering
    
    proxy mode: 
    + Simple configuration 
    + Only Growatt IP records are being analysed and processed by Grott 
    + Less resource intensive 
    + No sudo rights needed
    + Blocking / Filtering of commands from the outside is possible
    - If Grott is not running no data will be sent to the Growatt server

The advise is to use the proxy mode. This mode is strategic and will be used for enhanced features like automatic protocol detection and command blocking filtering.  
<br>
Sniff mode is not supported under Windows
<br>
In sniff mode it is necessary to run Grott with SUDO rights. 

#### For more Version History: see Version_history.txt file.  
*** 

## Minimal installation 
The following modules are needed the use Grott:
- grott.py
- grott.ini (available in examples direcory) 
- grottconf.py
- grottdata.py
- grottproxy.py
- grottsniffer.py

### The Grott monitor is tested on Raspian (Raspberry PI),Ubuntu and windows 10 (proxy only), with
+ 1500-S (ShineWiFi)
+ 3000-S  (Shinelan)
+ 2500-MTL-S (ShineWiFi)
+ 4200-MTL-S (Shinelan)
+ 5000TL-X   (ShineWifi-X)
+ 3600TL-XE (ShineLink-X)
+ 3600TL-XE (ShineLan)

## The Docker images are tested RPI(arm32), Ubuntu and Synology NAS

