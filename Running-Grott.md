To use the grott monitor it is necessary to reroute the data from the Growatt inverter to the Growatt internet server via a local Linux server (e.g. Raspberry PI) were grott is running. So the monitor can "sniffer" the IP packets that are sent to growatt. A description how to reroute data can be found at an other page in the wiki.  

Grott is written in python (Python3) and use MQTT for sending out (json) messages. 
To use MQTT python paho-mqtt (https://www.eclipse.org/paho/clients/python/docs/) is needed. Install this first: 
- sudo pip3 install paho-mqtt

MQTT message are sent to a mqtt broker. I use mosquitto (https://mosquitto.org/) that is installed at the same Raspberry PI were Grott is running.  

In my (raspberry pi) environment Grott is installed in the /home/pi/growatt directory. 
Copy grott.py and grott.ini to this directory. 

Grott.ini needs to be modified to use it for your inverter. At least the inverterid needs to be specified. 
For more detailed information on the parameters to be used in grott.ini see other page in the wiki: 

Grott is using socket to sniffer the data. Root / sudo rights are needed to run Grott.py

The most simple way of starting grott in the foreground is: 

cd /home/pi/growatt
- sudo python3 grott.py 

If more information is needed on how grott is performing use the verbose commandline option (-v --verbose)
- sudo python3 grott.py -v 

Help on is available via the -h --help command line option. 
- sudo python3 grott.py -h 

Help output: 
------------
usage: grott [-h] [-v] [--version] [-c [config file]] [-o [output file]] [-nm]
             [-t]

optional arguments:
<br>
    -h,--help,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;show this help message and exit
<br>
    -v,--verbose,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;set verbose
<br>
    --version,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;show program's version number and exit
<br>
    -c [config file], &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;set config file if not specified config file is grott.ini
<br>
    -o [output file],&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;set output file, if not specified output is stdout
<br>
    -nm, --nomqtt,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;disable mqtt send
<br>
    -t, --trace,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;enable trace, use in addition to verbose option

  -t, --trace option (always use together with -v option) gives full tcpip trace information
<br>
  -c [config file] enables running with an other config file (default grott.ini)
<br>
  -o [output file] will write the grott messages to an output file. 
<br>
  -nm, --nomqtt disable sending of MQTT messages 


