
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



