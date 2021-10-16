### Availability and Redundancy Security Reflection:
* Here are 3 problems in the architecture that I have noted:

1a) Problem 1: HTTP traffic is not encrypted, and is not secure as a result. I feel this is a common issue across all machines _unless_ someone has secured the traffic on their machine(s).

1b) Solution 1: Create (or rather, implement) a self-signed certificate so that you can protect the traffic on your box. This allows you to use HTTPS with your communication for your internal web page(s) and future/current deployments. You may choose not to implement this, but you will always allow the traffic to be 'up for grabs' and insecure. 

2a)

2b)

3a)

3b) 