# Vyos2
## Networking
* eth0 (WAN) is 10.0.17.74/24
* eth1 (LAN) is 10.0.5.3/24
* eth2 (OPT) is 10.0.6.2/24
## Initial Configuration
* Make sure to set interface addresses and descriptions 
```
set interfaces ethernet eth0 address '10.0.17.74/24'
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'LAN'
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
```
* Set the hostname/name server
```
set system host-name 'vyos2-damion'
set system name-server '10.0.17.2' 
```
* Make sure you create nat source rules for masquerading:
```
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
```
* Set static route to get to gateway
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```
* Set dns forwarding rules (the DNS service) from WAN and LAN subnets
```
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding allow-from '10.0.17.0/24'
set service dns forwarding listen-address '10.0.5.2'
set service dns forwarding listen-address '10.0.5.3'
set service dns forwarding listen-address '10.0.17.2'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding listen-address '10.0.17.104'
```
### Creating VRRP groups for redundancy
* LAN
```
set high-availability vrrp group langroup4 interface 'eth1'
set high-availability vrrp group langroup4 preempt-delay '20'
set high-availability vrrp group langroup4 priority '100'
set high-availability vrrp group langroup4 virtual-address '10.0.5.1/24'
set high-availability vrrp group langroup4 vrid '10'
```
* WAN 
```
set high-availability vrrp group wangroup4 interface 'eth0'
set high-availability vrrp group wangroup4 preempt-delay '20'
set high-availability vrrp group wangroup4 priority '100'
set high-availability vrrp group wangroup4 virtual-address '10.0.17.104/24'
set high-availability vrrp group wangroup4 vrid '154'
```
# Rules for Port Forwarding
* NAT Destination rule(s) for HTTP
```
set nat destination rule 10 description 'Port Forwarding HTTP from WAN to Web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
```
* NAT Destination rule(s) for SSH 
```
set nat destination rule 20 description 'Port Forwarding SSH from WAN to Web01'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.5.100'
```
* Setting SSH listener to the WAN virtual IP
```
set service ssh listen-address '10.0.5.1'
```