## Table of Contents 
* [[Project 2 Reflection]]
* [[Project 2 Testing]]
     - Just the tests that had to be run to verify redundancy 
* [[Project 2 Configuration]]

***

## Project 2 Progressions 
### September 13th, 2021 
1. Networked/Configured web02-damion
-> Includes firewall rules (firewall-cmd) and installation/enable (start) of httpd.
2. Networked/Configured ha1/ha2-damion 
3. Configured web02 /var/www/html/index.html to distinguish web02 from web01.
4. Made sure web01's /var/www/html/index.html was distinguishable.
### September 15th, 2021
1. Added vyos1/vyos2 configurations (to support ha1/ha2)
-> This includes setting up OPT VRRP (optgroup4).
2. Started with haproxy config files and keepalived config files for both ha1 and ha2. 
### September 17-18th, 2021
1. (Correcting/Finishing) Setting up HAproxy (service) in ha1 and ha2
2. (Correcting/Finishing) Setting up keepalived (service) in ha1 and ha2.

## VyOS to setup HA from the OPT Network/Interface
* Add interface for opt (in vSphere add another network adapter, set to SEC-440-OPT)
  - Refer to [[Project 2 Configuration]] for how to do so
* Check to make sure hw-id is set for new OPT interface (likely reset the box for it to appear)
* Set VRRP OPT Interface to interface **eth2**, VRRP group to group optgroup4 (VRID 20)
* Set VRRP OPT Virtual IP Address (VIP) to 10.0.6.3/24
* Set VRRP OPT priority to 200 on vyos1 (100 for vyos2)
* Set NAT Translation for OPT to WAN
```
set nat source rule 20 description "OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source-address 10.0.6.0/24
set nat source rule 20 translation address masquerade
```
* Set up the DNS Forwarding required to the OPT Network
```
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.3
set service dns forwarding listen-address 10.0.6.10
```
## Setting up HAProxy 
(You can refer to this [article](https://upcloud.com/community/tutorials/haproxy-load-balancer-ubuntu/), it helped me to start)
* Installing HAProxy on ha1-damion/ha2-damion
  - sudo apt install haproxy -y 
* Navigate to **/etc/haproxy/haproxy.cfg**
  - Add the following code to the file (towards the bottom):
```
frontend http
	bind *:80
  	mode http
	default_backend http_back
  
backend http_back
	balance roundrobin
	server web01-damion 10.0.5.100:80 check
	server web02-damion 10.0.5.101:80 check
```
* Wise words to follow when configuring HAproxy **USE TABS** -- do not use spaces, or else the configuration won't work (much like netplan) 
* Don't forget to run **sudo systemctl enable haproxy.service** and **sudo systemctl restart haproxy.service** after configuration.
* Set up the UFW, as well: 
``` 
sudo ufw allow http 
```
## Setting up Keepalived
* Recommend checking the [article](https://www.redhat.com/sysadmin/keepalived-basics) when setting up
* Install keepalived (sudo apt install keepalived)
* Set up the config file, which can be found at /etc/keepalived/keepalived.conf
```
vrrp_instance ha_vrrp {
        state MASTER
        interface ens160
        virtual_router_id 50
        priority 101
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <password, such as 1111>
        }
        virtual_ipaddress {
              10.0.6.10/24
        }
}
```
* You will change the config for ha2, the above code is strictly for ha1. 
  - ha2 will have a lower priority (say 100) and a state of BACKUP
* Restart and enable the keepalived service on both machines once configured (same as haproxy, just with keepalived)

## Setting up NAT (Changing VyOS1/2)
* Keepalived helps us have a 'shared' or 'floating' IP, that way we have a single IP for our web servers.
* For initial rule (nat destination rule 10), change your 10.0.5.100 to 10.0.6.10 (or whatever your 10.0.6.x is)
```
set nat destination rule 10 translation address 10.0.6.10
```