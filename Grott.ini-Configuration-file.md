## grott.ini  
The configuration file is defined in 4 sections. A general section, one for specifing the growatt server details,  one for specifing the MQTT broker information and one for the PVOutput.org settings. 

With version 2.1.1 automatic protocol detection is introduced and the known inverters are recognized automatically. Thee .ini settings can be very limited. 

### Default
The default grott.ini (nothing specified) can be used if only MQTT needs to be enabled (without security) and MQTT is running at the same machine as Grott

### Minimal configuration for MQTT running at another machine:  
Add in MQTT section:  
IP = x.x.x.x   

### Minimal configruation for with PVOutput enabled: 
add in MQTT section   
nomqtt = True 
Add in PVOutput section 
pvoutput = True   
apikey = yourapikey   
systemid = yoursystemid   

#### Remark1  
Since March 2020 offset has been changed for some inverters.   
Add compat = True, valueoffset = 26 to support this change (see also remark2!!!)
#### Remark2
Since version 2.1.1 Automatic prototcol detection can be used  
Specify compat = False (default) specifing other parms like valueoffset or decrypt is not needed anymore (this solves also remark 1)  
#### Remark3
ADD/ Change Growatt server section only as the server has changed (to be annouced by Growatt) 
Not defining the MQTT section will sent messages the local MQTT server implementation. 

### Settings explained in detail:

<dl>
<dt>[Generic]</dt>
<dt>inverterid = ABC1234567</dt>
<dd>Specify inverter id to be monitored</dd>
<dt>mode = sniff</dt>
<dd>specify network mode of Grott (sniff or proxy), default = sniff (to be compatble with Version 1.x</dd>
<dt>ip = 0.0.0.0</dt>
<dd>specify ip address is listening in proxy mode and server has multiple IP addresses, default = 0.0.0.0. (Standard grott server ip address)
<dt>port = 5279</dt>
<dd>Port Grott is listening in proxy mode, default = 5279</dd>
<dt>decrypt = True</dt>
<dd>decrypt = True if Growatt IP messages are encrypted (default for new WIFI modules), specifing decrypt is not necessary with outomatic proctocol detection (default or spec: compat = False) </dd>
<dt>minrecl = 100</dt>
<dd>Internal setting (do not change). Grott will not try to decrypt smaller ip packets</dd>
<dt>compat = True</dt>
<dd>compat =  True to support older Wifi modules inverter types or after record change by Growatt. If not used and use automatic protocol detection specify compat = False (default) </dd> 
<dt>valueoffset = 26</dt>
<dd>Additional setting to support older wifi modules and protocols inverter types or after record change by Growatt </dd>
<dt>[Growatt]</dt>
<dt>ip = 47.91.67.66</dt>
<dd>Growatt server Ip address. server.growatt.com</dd>
<dt>port = 5279</dt>
<dd>Growatt server default port</dd>                              
<dt>[MQTT]</dt>
<dt>nomqtt = False</dt>
<dd>Specify if MQTT logging is used or not. Default is false meaning MQTT is used </dd>
<dt>ip = 192.168.0.100</dt>
<dd>MQTT server IP address. Use localhost or do not specify if MQTT server runs local</dd>
<dt>port = 1883</dt>
<dd>MQTT server poort</dd>
<dt>topic= energy/growatt</dt>
<dd>MQTT message topic used to publish, (default energy/growatt)</dd>
<dt>auth = False</dt>
<dd>False or True, disable / enable MQTT authentication (default disabled)</dd>
<dt>user = grott<dt>
<dd>MQTT user (default grott)</dd>
<dt>password = growatt2020</dt>
<dd>MQTT password (default growatt2020) 
<dt>[PVOutput]</dt>
<dt>pvoutput = False</dt>
<dd>Specify if logging pvoutput is enabled (True), default is no pvoutput logging (false)</dd>
<dt>apikey = yourapikey </dt>
<dd>Specify your PVOutput.org API Key</dd>
<dt>systemid = yoursystemid </dt>
<dd>Specify your PVOutput.org system id</dd>
</dl>

Please use grott.ini (without comments) as basis config file. 

