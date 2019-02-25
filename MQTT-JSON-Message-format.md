## This is an example of the MQTT message JSON payload: 

{"device": "QMB1234567", "time": "2019-02-19T10:38:55", "values": {"pvstatus": 1, "pv1watt": 2991, "pvpowerout": 2722, "pvgridvoltage": 2382, "pvenergytoday": 11, "pvfrequentie": 5000, "pvenergytotal": 2376, "pv2watt:": 0}}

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
#### pv2watt
* PV2 input watt (0.1W)
#### pvpowerout
* Current Output power (0.1W)
#### pvfrequentie
* Grid frequency (0.01Hz)
#### pvgridvoltage
* Three/single phase grid voltage (0.1V)                            
#### pvenergytoday
* Today generated energy (0.1KWH) 
#### pvenergytotal
* Total generated energy (0.1KWH) 