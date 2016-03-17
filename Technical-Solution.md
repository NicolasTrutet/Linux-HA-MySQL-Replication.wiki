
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
