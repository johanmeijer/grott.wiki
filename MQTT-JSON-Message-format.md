## This is an example of the MQTT message JSON payload: 

{"time": "2020-04-06T13:42:18", "device": "QMB#######", "values": {"pvenergytoday": 100, "pv2voltage": 0, "pvtemperature": 367, "pvpowerout": 11420, "pvipmtemperature": 0, "pvpowerin": 12021, "pvfrequentie": 4999, "pv1current": 59, "pvgridvoltage": 2382, "pv2current": 0, "pvstatus": 1, "pvenergytotal": 25278, "pv1watt": 12021, "pv2watt": 0, "pv1voltage": 2001}}
### Time:
* Time jso message sent (GMT)
### Device
* Growatt inverter id 

### Values: 
#### device
* Serial number growatt device 
#### time 
* Time (yyyy-mm-ddThh.mm.ss)
#### pvstatus
* Inverter run state:  
0:waiting,
1:normal,
2:fault
#### pv1watt
* PV1 input watt (0.1W)
#### pv1voltage
* PV1 voltage (0.1V)
#### pv1current
* PV1 input current (0.1A)
#### pv2watt
* PV2 input watt (0.1W)
#### pv2current
* PV2 input current (0.1A)
#### pv2voltage
* PV2 voltage (0.1V)
#### pvpowerin
* Actual input power (0.1W)
#### pvpowerout
* Actual output power (0.1W)
#### pvfrequentie
* Grid frequency (0.01Hz)
#### pvgridvoltage
* Three/single phase grid voltage (0.1V)                            
#### pvenergytoday
* Today generated energy (0.1KWH) 
#### pvenergytotal
* Total generated energy (0.1KWH) 
#### pvtemperature
* Inverter temperature (0.1C)
#### pvipmtemperature
* The inside IPM in inverter temperature (0.1C), be aware not available in all inverters!