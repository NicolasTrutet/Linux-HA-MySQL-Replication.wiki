# Linux HA & MySQL Replication Guide

## Purpose

An web application must provide services without interruptions. If your application is hosted on one server and it suddenly shutdown your service is no longer available.
A simple solution to this problem is to set up a cluster composed of two nodes where one of them is active and response to client requests when the other one is in standby listening to take over in case the active node shutdown.

We might also face another problem. For instance, let's think about a booking application which allow users to book a conferencing room. In our context of a high availability solution, lets presume a node shutdown. The other one takes over, we know it has its own MySQL instance, but we can ask ourselves is our reservations stored in that database?
We need to have any write, update and delete operations made on the active node to be replicated in the other one in order to preserve data coherence. 
The solution to this problem is to replicate any changes made to the active node’s database to the passive one, so when the passive becomes active the data coherence is preserved and two users cannot book the same conference room for the same date anymore.



## Sources

**MYSQL**
<br/>
https://dev.mysql.com/doc/refman/5.6/en/


**KEEPALIVED**
<br/>
http://www.keepalived.org/pdf/UserGuide.pdf



**GLUSTERFS**
<br/>
http://www.gluster.org/community/documentation/index.php/Main_Page



**CHANNEL BONDING**
<br/>
https://help.ubuntu.com/community/UbuntuBonding



**RAID MDADM**
<br/>
https://raid.wiki.kernel.org/index.php/RAID_setup


## Author

<a href="http://www.nicolastrutet.com">Nicolas TRUTET</a>