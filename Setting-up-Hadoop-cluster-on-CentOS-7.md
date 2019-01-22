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

```
Note: _ifcg-eno1_ is the file name of your active network profile.

2. Update or add these on your config file:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.22.205.68
GATEWAY=10.22.205.91
DNS1=62.63.111.7
```

3. Save and exit (:wq)

4. Restart network
```
$ sudo service network restart
```

5. Activate SSH server. Check SSH status if active
```
$ sudo systemctl status sshd.service 
$ ssh localhost
```
6. Enable SSH service daemon (if ssh localhost connection is refused)
```

$ sudo systemctl enable sshd.service
$ sudo systemctl start sshd.service
$ systemctl status sshd.service
```
