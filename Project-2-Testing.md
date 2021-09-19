# Testing Requirements
* To show redundancy (Web and Proxy Redundancy), go through the following testing requirements:
1) Using ubuntu-wan, curl your vyos virtual IP address (**10.0.17.1xx**). If successful, this should take you to the active web server through a fully redundant link.
   - In this case, you should be able to see a message from web01 and web02 (whatever you set in the index.html files) indicating which is which (web01 first, web02 second).
2) Bring down your active router (vyos1)
3) Repeat the curl test (#1) 
   - You should still be able to do what the first test was asking, providing router redundancy works
4) Bring down your active web server (web01)
   - You should be able to only connect with the web server you didn't bring offline (in this case, should only be able to curl web02 from the vyos virtual IP (VIP).
5) Repeat the curl test (#1) (Read above)
6) Bring down active proxy server (ha1)
7) Repeat curl test (#1)
   - End result here should be that you can still curl to web02 despite all primary boxes being shut down (web02).

