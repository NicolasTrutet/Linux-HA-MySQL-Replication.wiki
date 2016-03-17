In order to get rid of SPOF, _Single Point Of Failure_, Keepalived will be using a virtual IP address which will be the one users will send requests to. The virtual IP is made possible by VRRP _Virtual Router Redundancy Protocol_. In case a server shutdown or becomes unavailable, Keepalived will switch the passive node to active mode which will respond to client's requests but the IP to reach the service will not change.

To install Keepalived execute the following command in your terminal

`m2lserver@node1:/$ sudo apt-get install -y keepalived`

Then configure /etc/keepalived/keepalived.conf on node1.

```
vrrp_script chk_haproxy {
	script “killall -o haproxy”
	interval 2   # Check the states of the active node every 2 second.
}

vrrp_instance VI_1 {
	state MASTER
	interface bond0
	virtual_router_id51
	priority 101
	vrrp_unicast_bind 192.168.57.102 # IP of the local server
	vrrp_unicast_peer 192.168.57.103 # IP of the other node
	virtual_ipadrress {
		10.54.0.100 dev eth2 label eth2:vip1
	}
	track_script {
		chk_haproxy weight 2
	}
}
```



