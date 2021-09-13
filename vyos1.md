# Vyos1
## Networking
* eth0 (WAN) is 
* eth1 (LAN) is 
* eth2 (OPT) is 
## Initial Configuration
* Make sure to set interface addresses and descriptions 
```
set interfaces ethernet eth0 address '10.0.17.14/24'
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 address '10.0.6.1/24'
set interfaces ethernet eth2 description 'OPT'
```
* Set the hostname/name server

*