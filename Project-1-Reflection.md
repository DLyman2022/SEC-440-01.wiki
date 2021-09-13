## Project 1 Reflection
### Discussion
8/30/2021 
* Networked Xubuntu-wan
* Networked Xubuntu-lan
* Networked vyos1+vyos2
* Networked web01, disabling root SSH, installing httpd, and enabling MFA (All on web01)
9/2/2021
* Created high-availability VRRP groups on both vyos1 and vyos2 (for the LAN and WAN interfaces)
* Set the priority higher than vyos2 on vyos1 (for VRRP)
* Set up port forwarding on SSH and HTTP for both Vyos1 and Vyos2.
### The trials, the tribulations, and lessons learned
There were a few issues that I ran into initially, the first coming during the setup of the MFA. Since I don't have a phone that works with the authenticators, I was unable to make it work under normal circumstances. However, after setting up an authenticator using the Secret Key provides when you run *google-authenticator*, I was able to use it for user *damion*.

Another issue (as a lesson learned) is that you do not need to set your xubuntu-wan's gateway to 10.0.17.1xx (.104 for me), but rather keep it on the default gateway of 10.0.17.2, so that you can install certain tools without issue-- I found this out the hard way after a few days. It doesn't handicap your system but making it hard to use, but it does allow  you to not run a few commands (like **sudo apt update**) and makes it hard to run some of the tests initially. 