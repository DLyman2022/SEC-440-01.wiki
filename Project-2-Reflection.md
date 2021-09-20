## Issues
1) Didn't necessarily run into too many issues, but in my case adding **mode http** to haproxy.cfg fixed a long-standing issue where my proxy server wasn't being redundant (first two tests worked, last one didn't until that addition). A lot of trial and error later and I was able to get things running correctly. 
2) Occasionally forgot to restart services.