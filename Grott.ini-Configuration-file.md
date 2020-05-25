The configuration file is defined in 3 sections. A general section, one for specifing the growatt server details and one for specifing the MQTT broker information. 

The default grott.ini:

<dl>
<dt>[Generic]</dt>
<dt>inverterid = ABC1234567</dt>
<dd>Specify inverter id to be monitored</dd>
<dt>mode = sniff</dt>
<dd>specify network mode of Grott (sniff or proxy), default = sniff (to be compatble with Version 1.x</dd>
<dt>port = 5279</dt>
<dd>Port Grott is listening in proxy mode, default = 5279</dd>
<dt>decrypt = True</dt>
<dd>Decrypt = true if Growatt IP messages are encrypted (default for new WIFI modules)</dd>
<dt>minrecl = 100</dt>
<dd>Internal setting (do not change). Grott will not try to decrypt smaller ip packets</dd>
<dt>compat = True</dt>
<dd>compat =  True to support older Wifi modules inverter types or after record change by Growatt. If not used specify compat = False</dd>
<dt>valueoffset = 26</dt>
<dd>Additional setting to support older wifi modules and protocols inverter types or after record change by Growatt </dd>
<dt>[Growatt]</dt>
<dt>ip = 47.91.67.66</dt>
<dd>Growatt server Ip address. server.growatt.com</dd>
<dt>port = 5279</dt>
<dd>Growatt server default port</dd>                              
<dt>[MQTT]</dt>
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
</dl>

Please use grott.ini (without comments) as basis config file. 

In principal the grott.ini only needs the generic section with an invertid specified. 

***
**Be aware:** since March 2020 offset has been changed for some inverters. 
<br>
Add compat = True, offset = 26 to support this change!
***

ADD/ Change Growatt server section only as the server has changed (to be annouced by Growatt) 
Not defining the MQTT section will sent messages the local MQTT server implementation. 