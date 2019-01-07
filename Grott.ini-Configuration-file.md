The configuration file is defined in 3 sections. A general section, one for specifing the growatt server details and one for specifing the MQTT broker information. 

The default grott.ini:
=====================

[Generic]

inverterid = ABC1234567                *Specify inverter id to be monitored

decrypt = True                         *Decrypt = true if Growatt IP messages are encrypted (default for new WIFI modules)

minrecl = 100                          *Internal setting (do not change) do not try to decrypt smaller ip packets

compat = False                         *compat = yes to support older Wifi modules (not tested yet)

valueoffset = 4                        *Additional setting to support older wifi modules and protocols (not tested yet)

[Growatt]

ip = 47.91.67.66                       *Growatt server Ip address. server.growatt.com

port = 5279                            *Growatt server default port                              

[MQTT]

ip = 192.168.0.100                     *MQTT server IP address. Use local or do not specify if MQTT server runs local

port = 1883                            *MQTT server poort

topic= energy/growatt                  *MQTT message topic used to publish

====================================

Use grott.ini (without comments) as basis config file. 

In principal the grott.ini only needs the generic section with an invertid specified. 
ADD/ Change Growatt server section only as the server has changed (to be annouced by Growatt) 
Not defining the MQTT section will sent messages the local MQTT server implementation. 

The Grott monitor is tested with a Growatt 1500-s inverter with a ShineWIFI-S wifi device