## In 2.1.2 output direct to PVOutput.org is introduced 

### To enable this functionality in .ini define in [pvoutput] section:
* pvoutput=True 
* apikey=yourapikey 
* systemid=yoursystemid 

## > 2.2.6 multiple inverter (sytem id) support in PVOutput.org
### To enable this functionality in .ini define in [pvoutput] section:
* pvoutput=True 
* apikey=yourapikey 
* pvinverters = Y <br>
(Y = total #inverters)
* systemidX=yoursystemidX <br> 
(X = 1,2,3 etc)  
* inverteridX=inverteridX <br> 
(X = 1,2,3 etc)   
* systemidX+1=yoursystemidX+1 <br> 
(X+1 = 2,3,4 etc)   
* inverteridX+1=inverteridX+1 <br> 
(X+1 = 2,3,4 etc)

**multiple shinewifi/shinelan inverters and multiple inverters via 1 shinelink are supported**
#### Remarks
For all above parameters an environmental variable can be defined starting with gpv...... (e.g. gpvoutput=True, gpvapikey=yourapikey,  gpvsystemid=yoursystemid) <br>
**Environmental variables can be used to enable PVOutput.org support with Grott docker container**

For installation with 1 inverter both above described methods can be used
<br> 

To enable multiple inverters in PVOutput.org you need to define multiple system id's (Donation required). Each inverter will have its own system id. Data Aggregation is possible with defining parent and child system id's. By example you can define an extra system id and make this the parent for all other system id's. The parent system id will then show the aggregated data of all other system id's (inverters).      


### _How to send to PVOutput.org using nodered is described in:_ 
https://github.com/johanmeijer/grott/wiki/Node-Red,-PVOUTPUT.org,-Influxdb-and-grafana-examples