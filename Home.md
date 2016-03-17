# Linux HA & MySQL Replication Guide


## Purpose

An web application must provide services without interruptions. If your application is hosted on one server and it suddenly shutdown your service is no longer available.
A simple solution to this problem is to set up a cluster compose of two nodes where one of them is active and response to requests when the other one is in standby listening to take over in case the active node failed.

We might also face another problem. For instance, lets think about a booking application which allow users to book a conferencing room. In our context of a high availability solution, lets presume a node shutdown. The other one takes over, we know it has its own MySQL instance, but we can ask ourselves is our reservations stored in that database?
We need to have any writes, updates and deletes operations made on the active node to be replicated in the other one in order to preserve data coherence. 
The solution to this problem is to replicate any changes made to the active node’s database to the passive one, so when the passive becomes active the data coherence is preserved and two users cannot book the same conference room for the same date anymore.


## Table of contents
  1. [Technical Solution](#technical-solution)
  1. [Terms and IP addresses used in this documentation](#terms-and-ip-addresses-used-in-this-documentation)
  1. [Raid 10 and Raid 1](#raid-10-and-raid-1)
  1. [Bonding Channel](#bonding-channel)
  1. [GlusterFS](#glusterfs)
  1. [MySQL Master Master Replication](#mysql-master-master-replication)
  1. [Keepalived](#keepalived)



## Technical Solution
_This solution has been tested on VirtualBox using two instances of Ubuntu server 14.04 LTS._


The solution brings high availability in terms of:
* **networking** (Bonding channel)
* **storage** (RAID)
* **data coherence** (Database replication)
* **static files coherence** (Distributed file systems)

The tools used in this solution are :
* **Keepalived** (Failover)
* **Apache** (HTTP Server)
* **MySQL** (Replication)
* **GlusterFS** (Distributed file systems)
* **MDADM** (RAID)

[Back to Top](#table-of-contents)



## Terms and IP addresses used in this documentation

#### Node 1
* Server name: **m2lserver@node1**
* IP used for the communication between the nodes: **192.168.57.102**
* IP used to reach the server from outside the cluster: **10.54.0.10** 


#### Node 2
* Server name: **m2lserver@node2**
* IP used for the communication between the nodes: **192.168.57.103**
* IP used to reach the server from outside the cluster: **10.54.0.11** 

Virtual IP to reach the service: **10.54.0.100** 

#### Bondind-Channel
**eth0 and eth1:**
* Type: **Bond0** _load-balancing_
* Network: **192.168.57.0/24** 

**eth2 and eth3:**
* Type: **Bond1** _active-passive_
* Network: **10.54.0.0/24** 

[Back to Top](#table-of-contents)





## Raid 10 and Raid 1
### RAID 10

In order to support a crash disk we are going to set up a RAID 10 solution composed of 4 disks. This RAID will contain our MySQL data.

`m2lserver@node1:/$ sudo mdadm --create /dev/md10 --level raid10 --raid-disks 4 /dev/sd[bcde]`

To know the RAID capacity storage execute the following command:

`m2lserver@node1:/$ mdadm —query /dev/md10`

If you need to replace a failed disk in your RAID it is really important to remove it logically first.
This example illustrate a fail disk **sdb**.

`m2lserver@node1:/$ sudo mdadm /dev/md10 —remove /dev/sdb`

Once you disk is physically replaced, add it to the RAID like so.

`m2lserver@node1:/$ sudo mdadm /dev/md10 —add /dev/sdb`

Once added check the RAID state. sdb and the spare disk sde should normally be switched. sdb become the spare disk and sde is the disk in which the reconstruction process will occurs.

`m2lserver@node1:/$ mdadm —detail /dev/md10`

Theoretically the reconstruction time for one disk is (disk size / write speed).
For instance a 500GB disk with a write speed of 104MB/s would take 1H20 to be rebuild.

### RAID 1

This process is the same as above except that it is a RAID 1 solution composed of 2 disks. It will contain our static files.

`m2lserver@node1:/$ sudo mdadm --create /dev/md1 --level raid1 --raid-disks 2 /dev/sd[fg]`

[Back to Top](#table-of-contents)

## Bonding Channel

The bonding channel in a round-robin configuration brings redundancy and increase bandwidth at the same time. This load balancing mode transmits packets in a sequential fashion on every NIC. This solution will be used for a faster replication and for the failover to be working.

The following configuration must be done in both nodes.
Before you start check that the bonding module is installed on you machine and contain the following informations.

```
m2lserver@node1:/$ cat /etc/modules

# /etc/modules: kernel modules to load at boot time.

loop
lp
rtc
bonding
```

Shutdown the networking communication and load the module.

```
m2lserver@node1:/$ sudo service networking bonding
m2lserver@node1:/$ sudo modprobe bonding
```

Configure the bond’s networking interface in 0 mode, balance-rr. Then restart the networking service. The configuration file is located at /etc/network/interfaces.

```
# Set eth0 to  primary mode

auto eth0
iface eth0 inet manual
bond-master bond0
bond-primary eth0

#eth1 backup mode

auto eth1
iface eth1 inet manual
bond-master bond0

# Network configuration of bond0 for node1.

auto bond0
iface bond0 inet static
address 192.168.57.102
netmask 255.255.255.0
bond-mode balance-rr
bond-miimon 100
bond-slaves none
```

## GlusterFS

GlusterFS is a scale-out network attached storage file systems which is easy to implement and configure. The official documentation recommend to use XSF for the file system as it is said to be better at managing a large number of small files and does not pose data coherence issue as EXT4 does due to its cache. In our case it will replicate files located in the Apache directory /var/www. 

The following steps must be done in both nodes in order to make this system to work correctly.

First you need to install **xfsprogs**, then format the RAID 1.

```
m2lserver@node1:/$ sudo mkfs.xsf -i size=512 -f /dev/md0

```

Now we have to create a mount point for our RAID.
Add the following line in /etc/fstab.

```
/dev/md0 /data/glusterfs/share/brick01 xfs defaults 0 0
```

Then create the related directory and mount md0 on it.

```
m2lserver@node1:/$ sudo mkdir -p /data/glusterfs/share/brick01
m2lserver@node1:/$ sudo mount /data/glusterfs/share/brick01
```

Before installing GlusterFS check that each node can communicate by their hostname.
Configure the etc/hosts like so then install GlusterFS on both nodes.

```
# adresses utilisées pour la réplication et le Failover.

node1 192.168.57.102  
node2 192.168.57.103
```

In order to create a cluster with Gluster, a node has to pair with the other one.
Execute this command only in the node1.

```
m2lserver@node1:/$ sudo gluster peer probe node1
```

You can now check the state of the cluster.

```
m2lserver@node1:/$ sudo gluster peer status

Number of Peers: 1

Hostname: node2
Uuid: 17d644e3…
State: Peer in Cluster (Connected)
```

Once the cluster ready we can create a volume.
Gluster allow you to create a volume on both nodes in a single command from one node. Execute this command on node1.

```
m2lserver@node1:/$ gluster volume create share replica 2 transport tcp node1:/data/glusterfs/share/brick01 
/brick node2:/data/glusterfs/share/brick02/brick
```

_“/brick” is a sub directory that will contain data spreads on the cluster._

We can now start the volume.

```
m2lserver@node1:/$ sudo gluster volume start share
```

It is possible to get informations about the volume with the following command. You should get a similar result.

```
m2lserver@node1:/$ sudo gluster volume info

Volume Name: share
Type: Replicate
Volume ID: d48174a8…
Status: Started
Number of Bricks: 1 x 2 = 2
Transport-type: tcp
Bricks:
Brick1:node1:/data/glusterfs/share/brick01/brick 
Brick2:node2:/data/glusterfs/share/brick02/brick
```

If you want your volume to be mounted at start because of a maintenance case for instance, add the following lines in fstab. Change node1 in node2 on the other node.

```
node1:/share /var/www glusterfs defaults,_netdev,fetch-attempts= 5 0 0 
```

Before we use our Gluster volume we have to stop Apache because our volume will be mounted on /var/www. Keep in mind that all data on this directory will be erased.

```
m2lserver@node1:/$ sudo service apache2 stop
m2lserver@node1:/$ sudo mount /var/www
m2lserver@node1:/$ sudo service apache2 start
```

Now all data in this directory will be present on both nodes.
Let’s make a test to check the replication of our files.

```
m2lserver@node1:/$ sudo touch /var/www/file_from_node1
```


## MySQL Master Master Replication

As explain in the beginning of this documentation, a multi-master replication help to keep a coherence in our data when one node fails. This solution will replicate any changes made to the database hosted on the active node to the passive one.
This multi-master replication works fine in our case because we are using one node at a time and thus performing changes on one database at a time. Note that in a scenario of using two nodes at the same time like in a load balancing design this multi-master replication might cause some issues in terms of data coherences.

This solution uses MySQL 5.6 which has replication tools built-in.
We are using the port 3306 so make sure is not used by another application.

First install mysql client and server. You will be prompted to enter a password for the root account during the installation.

```
m2lserver@node1:/$ sudo apt-get install -y mysql-server-5.6 mysql-client-5.6
```

Stop MySQL and format the RAID _md10_

```
m2lserver@node1:/$ sudo service mysql stop
m2lserver@node1:/$ sudo mkfs -t ext4 /dev/md10
```

Mount _md10_ on /var/lib/mysql. Keep in mind that all data stored in your databases will be lost in that process.

```
m2lserver@node1:/$ mv /var/lib/mysql /mysql
m2lserver@node1:/$ mount /dev/md1 /var/lib/mysql
m2lserver@node1:/$ cp -R /mysql/* /var/lib/mysql/
```

Once the above preparation are done, both MySQL instances have to be configured in order to be synchronised. Every instance are master and slave at the same time. The slave read the binary log files to synchronised itself with the master on the other node. In order to achieve this apply the following changes to the /etc/mysql/my.cnf of each node.

```

[mysqld]

#Change server-id to  “2” on node2
server-id 	= 1
log-bin 		= master-bin.log

relay-log-index = slave-relay-bin.index
relay-log 	 = slave-relay-bin
auto_increment_increment = 10

#Change auto_increment_offset to  “2” on node2
auto_increment_offset = 1

replicate-wild-ignore-table = mysql.%
replicate-wild-ignore-table = information_schema.%
replicate-wild-ignore-table = performance_schema.%

#Comment localhost IP
#bind-address	= 127.0.0.1
```














