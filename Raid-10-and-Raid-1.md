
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

Once added check the RAID state. **sdb** and the spare disk sde should normally be switched. **sdb** become the spare disk and **sde** is the disk in which the reconstruction process will occurs.

`m2lserver@node1:/$ mdadm —detail /dev/md10`

Theoretically the reconstruction time for one disk is (disk size / write speed).
For instance a 500GB disk with a write speed of 104MB/s would take 1H20 to be rebuild.

### RAID 1

This process is the same as above except that it is a RAID 1 solution composed of 2 disks. It will contain our static files.

`m2lserver@node1:/$ sudo mdadm --create /dev/md1 --level raid1 --raid-disks 2 /dev/sd[fg]`
