The "behaviour" of Grott can be specified at 3 places: 

1. At startup
1. Via environmental variables (mostly used as Grott runs in a Docker container)
1. In the configuration file (standard: **grott.ini**, example can be found at: https://github.com/johanmeijer/grott/tree/master/examples)
<br>
Startup commands parameters overides, environmentals and configuration file settings
<br>
Environmentals overides configuration file settings

### Minimal settings
With version 2.1.1 automatic protocol detection is introduced and the known inverters are recognized automatically. The .ini settings can be very limited. 

### Default
The default values (nothing specified) can be used if only MQTT needs to be enabled (without security) and MQTT is running at the same machine as Grott

### Minimal configuration for MQTT running at another machine:  
Specify MQTT ip. 

### Minimal configruation for with PVOutput enabled: 
nomqtt=True (If no MQTT msg needs to be sent) 
pvoutput = True   
apikey = yourapikey   
systemid = yoursystemid   

## grott.ini  
The configuration file is defined in 4 sections. A general section, one for specifing the growatt server details,  one for specifing the MQTT broker information and one for the PVOutput.org settings. 


#### Remark1
Since version 2.1.1 Automatic prototcol detection can be used  
Specify compat = False (default) specifing other parms like valueoffset or decrypt is not needed anymore (this solves also remark 1)  
#### Remark2
ADD/ Change Growatt server section only as the server has changed (to be announced by Growatt) 
Not defining the MQTT section will sent messages the local MQTT server implementation. 
#### Remark3  
Since March 2020 offset has been changed for some inverters.   
Add compat = True, valueoffset = 26 to support this change if automatic protocol detection is not used(see also remark1!!!)


### Settings explained in detail:
![Growatt Configuration](https://github.com/johanmeijer/grott/blob/master/wiki/grott_configuration.png)




