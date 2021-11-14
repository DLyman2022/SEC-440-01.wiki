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
***
> [[Availability and Redundancy Security Reflection]]

> [[Installing Wordpress]]

