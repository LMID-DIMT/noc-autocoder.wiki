### Prerequisites:
* Java 8
* Eclipse J2EE IDE
* SSH Server
* Static IP for each node

### Preparing your cluster for Hadoop installation

1. Set a static IP address for each node. Edit the network config file for each CentOS 7 node.
```
$ cd /etc/sysconfig/network-scripts/
$ sudo vi ifcg-eno1 

Note: ifcg-eno1 is the file name of your active network profile.

A. Update or add these on your config file:
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.22.205.68
GATEWAY=10.22.205.91
DNS1=62.63.111.7

B. Save and exit (:wq)

C. Restart network
$ sudo service network restart


```

2. Activate SSH server
```

```
