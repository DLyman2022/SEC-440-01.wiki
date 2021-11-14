## Main Hub for Project 4
### Table of Contents 
* [[Reflection for Project 4]]

***

* All information (configurations/installation/other documentation/documents) will be present located on this page.
* Reference for future setup [https://ubuntu.com/tutorials/install-and-configure-wordpress#2-install-dependencies](https://ubuntu.com/tutorials/install-and-configure-wordpress#2-install-dependencies)

### Working with Galera Cluster 
* As I will detail in my reflection, it took 3 iterations-- from group replication to the eventual successor: The Galera Cluster.
* Firstly, you want to network the boxes accordingly (in my case, instead of u1, u2, and u3-- we are working with u7, u8, and u9). (NOTE: These are on the LAN network)
   - Using Netplan, please use the following scheme:
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.(111, 112, 113)/24]
      gateway4: 10.0.5.1
      nameservers:
              addresses: [10.0.5.1]
  version: 2
```
- Some information may already be included in the file, but take this as a reference for what it should look like. 
   - **IF YOU HAVE THE ABILITY TO SCREENSHOT YOUR SYSTEM, DO IT NOW-- if your system breaks then you won't be able to manually reset it.**
* Run **sudo netplan apply** to apply the changes, followed by **sudo apt update** and/or **sudo apt upgrade**. If you don't run these commands, you may receive errors when running the next command.
* To install mariadb, run **sudo apt install mariadb-server**
* Create and edit the /etc/mysql/mariadb.conf.d/**galera.cnf** file to include the following:
```
bind-address=0.0.0.0
default_storage_engine=InnoDB
binlog_format=row
innodb_autoinc_lock_mode=2

# Galera cluster configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_address="gcomm://10.0.5.111,10.0.5.112,10.0.5.113"
wsrep_cluster_name="mdb-gcluster"
wsrep_sst_method=rsync

# Cluster node configuration
wsrep_node_address="(Address for machine, such as 10.0.5.111 for u7, .112 for u8, and .113 for u9)"
wsrep_node_name="(u7 thru u9)" <== Depends on the box 
```
* On the 'u1' box, which in my case is u7, run **sudo galera_new_cluster**-- and on that box _only_.
* Run **sudo systemctl start mariadb** (and if you'd like, enable in the place of **start** to enable it at boot.)
### Setting up HAproxy boxes 
* As I will mention in my reflection, HAproxy, despite being configured correctly, did not balance it in the way that it should have-- but nevertheless, edit /etc/haproxy/haproxy.cfg on the ha1/ha2 boxes to include these lines: 
```
frontend mysql
    bind *:3306
    default_backend mysql_back

backend mysql_back
    balance roundrobin
    server u7-damion 10.0.5.111:3306 check
    server u8-damion 10.0.5.112:3306 check
    server u9-damion 10.0.5.113:3306 check
```
* While this never worked exactly as it should have-- this was meant to have the IP redirect to the HAproxy load balancer we set up in a previous lab

### Configuring port forwarding on vyos
* I set this up, despite it potentially being a non-factor in my lab due to other issues, but it ended up getting deleted at some point:
   - Adding a new rule for both VyOS boxes:
```
rule 50 {
  description "Port forwarding mysql to mysql cluster"
  destination {
    port 3306
  }
  inbound-interface eth1
  protocol tcp
  translation {
    address 10.0.6.90
    port 3306
  }
}
```
* Commit the rule and save it (commit and save in VyOS)

## Installing Wordpress
* To install Wordpress, we need to run 
``` 
curl wordpress.org/latest.tar.gz  
```
* If you can, do this in the /var/www/html directory, and unzip it using tar -xf latest.tar.gz 
* Install PHP by these means: 
```
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm -y
yum-config-manager --enable remi-php72
yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysql –y
(Had to check around for these dependencies-- trying to install Wordpress will likely not work unless you do this. You will likely get a PHP version error.
```
### Configuration 
* Firstly, go into mysql as root, add a Wordpress database, user (set a password), and then grant all privileges to that user to give the user complete access to what they need... run these commands to make it happen:
```
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'%' IDENTIFIED BY "(PASSWORD)";
GRANT ALL PRIVILEGES ON *.* TO 'wpuser'@'%';
FLUSH PRIVILEGES;
```
* NOTE: There are at least two ways to go with that last command:
   1) Set wordpress.* instead of * . * 
   2) You can create the user and set it to 'wpuser'@'10.0.5.%' to only let it run from the .5.X Network-- just setting it to % _can_ be a security risk if you're not careful, since it can access from anywhere. 
* Make sure that you edit the wp-config.php files on web01/web02 to include the database and user above, including that users password (to connect to the database), in addition to a database host/hostname (might be set to **localhost** by default, so change it to **10.0.5.30** in my case to connect, but whatever you set as your database IP should be able to connect to the database. 
* Also, make sure you allow httpd to communicate through selinux by running setsebool -P httpd_can_network_connect 1 (might have to run it w/ sudo), and then restart httpd through systemctl. 
* Once connected on web01, you should be able to go through the wordpress installation, and then have a working database. 
***
> [[Availability and Redundancy Security Reflection]]



