# SEC440 Cleanup for VCenter VMs
NOTE: For the lab itself, it is both a reflection and a way to show what I have done for this assignment. 
* Powering down, according to the graphic for the assignment, all existing U(n) boxes, HA1 + HA2, vyos2, and both web boxes.
## Taking down vyos1/vyos2 redundancy 
- Note: Taking down vyos2 only requires vyos1 changes
   - If you haven't already done so, change eth1 to 10.0.5.1, and eth2 to 10.0.6.1 on your vyos1 firewall
   - Check to make sure, on behalf of OPT and LAN, that you have DNS forwarding listening to 10.0.5.1 and x.x.6.1 respectively.
``` 
set service dns forwarding listen-address 10.0.5.1 (and/or 10.0.6.1)
```
* To get rid of VRRP, you want to run:
```
delete high-availability 
```
* This will speed up the process immensely-- you don't have to spend forever changing rules. 
### Setting up rocky1
* While initially set to an IP of 10.0.5.40/24 for a previous lab, and the LAN network due to the OPT connection not working for a particular lab...
* Continue by adding rocky1 to the OPT network in VCenter, and use nmtui (or otherwise) to add/change these details:
  - IP Address ==> 10.0.6.100/24
  - Default Gateway ==> 10.0.6.1
  - DNS Server: 10.0.6.1
* Make sure to install and configure a few things on Nginx (mainly dealing with the nginx default page), while starting and enabling nginx by using systemctl **(systemctl start (OR) enable nginx)**. 
* Use firewall-cmd to allow port 80 (permanently unless otherwise) for your convenience. 

