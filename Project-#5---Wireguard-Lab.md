* This is the landing page for the SEC440 Wireguard Lab
## Setting up AWS
* For this, you will have to use the AWS Vocarium Console, which once accessed, can allow you to use the AWS Console. 
  - Once there, you can select 'Launch' to launch an EC2 Instance (Ubuntu Server 20.04 LTS OS), followed by the t2.micro tier instance.
* I think that I had left mine as a default, but you can add a Name tag and name it as 'aws01'
* Before reviewing/launching, you should also have the option to add some custom rules to the security group that allows access for 80/TCP and 51900/UDP
* Towards the end, while on your ubuntu-lan box or otherwise, create your custom key pair and send it over to xUbuntu-lan.
* Once done, chmod 400 the place where you have the file, so if it's **Desktop/aws1-sec440.pem**, chmod that file. 
  - Follow this up with **ssh -i <where the .pem file is> ubuntu@amazon ipv4 DNS hostname** (For example, it should start with ec2-)
### Installing Wireguard 
* To install wireguard for both ubuntu-peer and xubuntu-lan, run the following:
```
sudo apt-get update
sudo apt-get install wireguard (you may also run this with -y to skip the Y/N Portion)
```
### Installing Keypair 
* On both systems, run the following commands to create keypairs for both systems.
```
sudo -i (elevates to root)
cd /etc/wireguard (where you will put the keypairs/deal with wg0.conf)
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
```
## Configurations


### AWS
* From this point forward, any configurations for AWS will be here.
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
* Next portion is to configure the LAN as a peer for AWS.
1) Grab Ubuntu-lans public key
2) Paste the key into the following command:
```
wg set wg0 peer (Ubuntu-lans public key) allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900
```
* Afterwards, run the following:
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
* However, since it doesn't save addresses-- you'll have to add your IP and PostUp/PostDown rules... for AWS this would look like: 
```
Address = [AWS IP]

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```
* Run the next few commands in order-- it may say to only do it on the LAN, but I did all of these commands between the LAN and AWS interface:
```
sysctl -w net.ipv4.ip_forward=1
sysctl -p

wg-quick down wg0
wg-quick up wg0
```
***


### XUbuntu-lan
* From this point forward, any configurations for XUbuntu-lan will be here (for this lab).
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
* Next portion is to configure the AWS as a peer for LAN.
1) Grab AWS Public key
2) Paste the key into the following command: 
```
wg set wg0 peer (AWS public key) allowed-ips 10.0.101.1/32 endpoint [User specific Amazon hostname]:51900
```
* Afterwards, run the following:
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
* However, since it doesn't save addresses-- you'll have to add your IP and PostUp/PostDown rules... for AWS this would look like: 
```
Address = [Assigned IP]

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
```
* Run the next few commands in order-- it may say to only do it on the LAN, but I did all of these commands between the LAN and AWS interface:
```
sysctl -w net.ipv4.ip_forward=1
sysctl -p

wg-quick down wg0
wg-quick up wg0
```
***
### Final Config
* These are what the final configs should look like:
* [Ubuntu Lan wg0 Config](https://github.com/DLyman2022/SEC-440-01/blob/main/wg0-config-ubu-lan)
* [AWS wg0 Config](https://github.com/DLyman2022/SEC-440-01/blob/main/wg0-config-aws)

### Reflections
* First and foremost, this lab was great when things _worked_. One of my primary issues here is that certain things were enabling when I never enabled them (UFW for example)-- UFW enabled and once I had disabled it on LAN and AWS, I was able to ssh from AWS --> LAN (Using 10.0.101.2). It was very frustrating, but it did get rectified in the end-- without this first part working, I would have never gotten the rest of the lab completed. Without #1, I couldn't complete #2 because it wouldn't be able to establish the http.server/curl it if it couldn't get to it. 
* Secondly, the final part _really_ was rooting against me on the OPT network-- I had to transfer this over to the LAN. Initially, this didn't work, but by setting both AWS and LAN with that IPv4 Forward command, things began to work after making me slowly lose my sanity! 