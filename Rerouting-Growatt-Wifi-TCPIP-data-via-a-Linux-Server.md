# Rerouting the network

The Grott growatt monitor is based on rerouting the network connection from the inverter to the growatt server via an other linux server (in my case a raspberry pi) where the grott monitor progam is running. 

The network diagram: 
![Network ](https://github.com/johanmeijer/grott/blob/master/network.png)
The inverter normally sends it messages to port 5279 on the growatt server on the internet. During the installation of the Shine wifi module or afterwards via the growatt dialogue on the internet the inverter is configured to send it's data to the linux server. Via port forwading the linux server will sent the data to the Growatt server. 
### The port forwarding commands on the linux server (Raspberry PI): 
* sudo iptables -t nat -A PREROUTING -p tcp --dport 5279 -j DNAT --to-destination 47.91.67.66:5279
* sudo iptables -t nat -A POSTROUTING -j MASQUERADE
##### Always check if the Growatt Server ip is still: 47.91.67.66:5279
#### Display results
* sudo iptables -t nat -L
* sudo iptables -nvxL
#### Set server IP via dialogue
Via the menu on the Growatt server the traget IP address can be set: 
![Growatt server menu](https://github.com/johanmeijer/grott/blob/master/growatt_menu.png)

