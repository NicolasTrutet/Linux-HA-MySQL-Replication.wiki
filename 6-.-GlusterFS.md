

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

