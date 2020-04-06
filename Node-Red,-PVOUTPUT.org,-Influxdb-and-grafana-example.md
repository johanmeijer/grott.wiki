For external monitoring I publish output to pvoutput.org. I have 2 different solar panels systems (Inverters: Growatt and old Gridfitt, monitored via Sonoff POW with tasmota). The values of both systems are combined before sending it to pvoutput.org. 

I also send energy information (actual voltage and power used) and outside temperature to pvoutput. These values are retrieved from the P1 interface (with ESP8266 connected) of the smart energy meter and alecto weather station.  

For internal monitoring I use Nodered Dashboard and an influx database with Grafana. Grott, Nodered, Influxdb and Grafana all run on the same Rapberry PI (Model 2B). 

Below examples of the nodered flow, dashboard and grafana dashboard.

![Nodered flow](https://github.com/johanmeijer/grott/blob/master/nodered.png) 
![Nodered dashboard](https://github.com/johanmeijer/grott/blob/master/noered-dashboard.png)
![Grafana dashboard](https://github.com/johanmeijer/grott/blob/master/Grafana%20dashboard.png)

