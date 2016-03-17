In order to get rid of SPOF, _Single Point Of Failure_, in our two nodes cluster we need to watch when the passive node must take over, this is where Keepalived comes in. The two nodes communicate their health state by sending a ping to their pair. When the active node stop communicating Keepalived order the passive node to take over. 
<br/><br/>
But how the client knows what IP it has to send its requests to ?
<br/>
Keepalived is using a virtual IP address which will be the one users will send requests to, no matter which node is providing the service. The virtual IP protocol used by Keepalived is VRRP _Virtual Router Redundancy Protocol_.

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



