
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