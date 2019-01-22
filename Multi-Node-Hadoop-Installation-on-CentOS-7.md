### Preparation
1. Determine the number of nodes in your Hadoop cluster
2. Network all nodes and assigned a static IP for each
3. Install Hadoop on each node by following the instructions from this link [Single-Node Hadoop Installation on CentOS 7](https://github.com/LMID-DIMT/noc-autocoder/wiki/Single-Node-Hadoop-Installation-on-CentOS-7)
4. Determine the IP address of your master node
5. Delete any previous data in your namenode and datanode (all nodes)
```
$ rm -rf ~/hadoopdata/hdfs/namenode
$ rm -rf ~/hadoopdata/hdfs/datanode
```

### Configuring the master node
1. Stop all Hadoop daemons. Verify if all daemons are terminated.
```
$ stop-yarn.sh
$ stop-dfs.sh
$ jps
```
2. Check hostname status and create master hostname
```
A. Edit hostname file

   $ sudo vi /etc/hostname

B. Add host name 
   master

C. Echo active hostname
   $ hostnamectl

```
3. Edit hosts file
```
$ sudo vi /etc/hosts

Enter IP address for each host name. Example given below for a master and 4 slaves nodes cluster
	NOTE: Comment localhost bound to 127.0.0.1 
	#127.0.0.1       localhost

	10.14.205.10     master
	10.14.205.11     slave1
        10.14.205.12     slave2
        10.14.205.13     slave3
        10.14.205.14     slave4
```


```

