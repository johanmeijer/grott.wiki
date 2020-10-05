## This is an example of the MQTT message JSON payload: 

{"device": "QMB2823261", "time": "2020-10-05T18:48:19", "buffered": "no","values": {"pvstatus": 1, "pv1watt": 1, "pv2watt": 0, "pvpowerin": 1,
"pvpowerout": 1, "pvfrequentie": 4994, "pvgridvoltage": 2344,"pvenergytoday": 14, "pvenergytotal": 40471, "pv1voltage": 1806,                    "pv2voltage": 0, "pv1current": 0, "pv2current": 0, "pvtemperature": 241,"pvipmtemperature": 0}}

### Time:
* Time message data is created (from data record) or if not available when MQTT message is sent (Server GMT time).
### Device
* Growatt inverter id 
### Buffered
* shows if value is from buffer (shine device will buffer data if no connection with growatt server) or actual 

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