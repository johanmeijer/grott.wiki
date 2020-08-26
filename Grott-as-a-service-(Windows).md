## How to setup Grott as service within Windows

To enable continous Grott monitoring Grott can be runned as a standard Windows service (deamon). 

I used NSSM (the Non-Sucking Service Manager) to install Grott as a service: https://nssm.cc/usage 

Build used: prelease build 2.2.4-101  
Runs under Windows 10 build 2004

1. Download NSSM 
1. Unpack in the wanted directory (I used c:/nssm
1. Open  cmd (start cmd)  windows and go the the NSSM directory: \nssm\win64 
1. create grott service: nssm install Grott (change with: nssm edit grott)
> path: your python directory + exe

> startup directory: the grott director
 
> arguments: grott.py program with parameter
 
> For windows service I added an outpput file to see Grott debug messages
 
5. start/stop grott service: nssm start / stop Grott (be aware some nssm actions need s de cmd screen to be opened as admin)
1. the Windows services app (start msc or service) can also be used to stop / start / disable the grott service
1. remove grott service (if not wanted anymore) nssm remove Grott

Examples:

![Define Windows Service ](https://github.com/johanmeijer/grott/blob/master/wiki/winservice1.png)
![Control Windows Service ](https://github.com/johanmeijer/grott/blob/master/wiki/winservice2.png)
