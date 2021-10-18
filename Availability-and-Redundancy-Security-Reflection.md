### Availability and Redundancy Security Reflection:
* Here are 3 problems in the architecture that I have noted:

1a) Problem 1: (Almost) All traffic is allowed through the VyOS firewalls on our/my systems. Without a filter, there is no way to tell that information being transmitted across the network is safe. (This could refer to traffic going in or out, in this case)

1b) Solution 1: Lock down the firewall. What I mean, of course, is that a firewall scheme should be used by utilizing zones and rules so that the traffic can be filtered. As we have done in classes (such as SEC350), we would want to set a rule to drop traffic before filtering through the different zones of our firewall. Pulling back the shade from SEC350, this would include LAN-TO-WAN and WAN-TO-LAN, alongside other firewall zones. There is also the benefit of being able to set firewall rules to limit what can be done on the system, and who can access who.

***

2a) Problem 2: Default ports for most services, which they are using to perform their intended functions. 

2b) Solution 2: Since every service (that we have used, at least) has been using default ports to peform their intended function, which is (typically) easy to setup or change, the system is often times left wide open to attacks from malicious actors who may discover/use these ports (say, through NMAP or other services). Something that can be done is to _actually_ change those ports in the configurations for the services, to at least hide them from external sources. If they can't see it, they can't do anything to the systems (at least not at this time). 

***

3a) Problem 3: MySQL replication is not secure/encrypted. To an extent, any information that is posted to the web application is able to be seen by anyone (malicious) who might be looking through the traffic based on what users would be posting to Wordpress. There are plenty of things that could be snooped by a malicious actor, therefore it is increasingly important that there is some level of mitigation. 

3b) Solution 3: To fix this/mitigate this, it would be increasingly wise to research methods to encrypt the traffic between the MySQL instances to limit damage to our systems. Additionally, we can implement the changes once the solution is known-- it will be required to enable whatever encryption we are using if we are to mitigate this threat without risking our redundancy.  