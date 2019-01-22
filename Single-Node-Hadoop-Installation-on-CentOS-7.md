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

2. Update or add these to your config file:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.22.205.68
GATEWAY=10.22.205.91
DNS1=62.63.111.7
```

3. Save and exit _vi_ editor (:wq)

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
$ sudo systemctl status sshd.service
```
### Installing Hadoop in single node (one machine or VM) 
1. Create Hadoop user
```
$ sudo useradd hduser
$ sudo passwd hduser
```
2. Switch user to hduser
```
$ su - hduser
```

3. Download Hadoop

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[https://hadoop.apache.org/releases.html](https://hadoop.apache.org/releases.html)

4. Install Hadoop
```
$ tar xvzf hadoop-2.8.5.tar.gz
$ sudo mv hadoop-2.8.5 /usr/local/hadoop
```
5. Own hadoop directory for hadoop (hduser) user
```
$ sudo chown -R hduser:hduser /usr/local/hadoop
```
