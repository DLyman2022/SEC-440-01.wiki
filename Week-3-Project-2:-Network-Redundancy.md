## Table of Contents 
* [[Project 2 Reflection]]
* [[Project 2 Testing]]
     - Just the tests that had to be run to verify redundancy 
* [[Project 2 Configuration/Changes]]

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
3.