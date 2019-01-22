### Preparation
1. Determine the number of nodes in your Hadoop cluster
2. Network all nodes and assigned a static IP for each
3. Install Hadoop on each node by following the instructions from this link [Single-Node Hadoop Installation on CentOS 7](https://github.com/LMID-DIMT/noc-autocoder/wiki/Single-Node-Hadoop-Installation-on-CentOS-7)
4. Determine the IP address of your master node
5. Delete any previous data in your namenode and datanode (all nodes)
```
$ cd ~/hadoopdata/hdfs/namenode
$ rm * -Rf
$ cd ~/hadoopdata/hdfs/datanode
$ rm * -Rf
```

### Building Hadoop cluster network with a master node and slave nodes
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

B. Add host name for master/slave 
   master
   
Note: This step also applies when creating a host name for slave nodes. For example: slave1, slave2, slave3, etc...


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

4. Repeat Step 1 to 3 for slave nodes

### Test the network connectivity of master/slaves nodes in the cluster
1. Test connection
```
$ ssh hduser@slave1

NOTE: You will be prompted with a password and a confirmation that the node will be permanently added to the list of known hosts.
```
2. Repeat step 1 for testing connectivity to other nodes

3. Make a passwordless system by copying the master's ssh RSA key to slave nodes
```
$ ssh-keygen -t rsa -P ""
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 0600 ~/.ssh/authorized_keys
$ ssh localhost

$ ssh-copy-id -i ~/.ssh/id_rsa.pub hduser@slave1	(Datanode1)
$ ssh-copy-id -i ~/.ssh/id_rsa.pub hduser@slave2	(Datanode2)
$ ssh-copy-id -i ~/.ssh/id_rsa.pub hduser@slave3	(Datanode3)
$ ssh-copy-id -i ~/.ssh/id_rsa.pub hduser@slave4	(Datanode4)	
```
4. Test the passwordless ssh connection from master to slaves. 
```
$ ssh slave1
```
5. Configuring master node, namenode, datanodes and slave nodes
```
	A) Logon to hduser@master	(master node)
		$ ssh hduser@master
		$ cd /usr/local/hadoop/etc/hadoop

	B) Edit or create masters file.
		$ vi masters 

		Add:			
			master

	C) Edit slaves file
		$ vi slaves

		Add:
			master
			slave1
			slave2
			slave3
			slave4
```
6. Copy (from master) both _masters_ and _slaves_ configuration files to all slaves machine

7. Configure master's _core-site.xml_. File path at /usr/local/hadoop/etc/hadoop
```
<configuration>
 <property>
     <name>fs.defaultFS</name>
     <value>hdfs://master:9000</value>
     <description>Master NameNode URI</description>
 </property>
</configuration>
```
8. Edit _hdfs-site.xml_ (Note: Value of dfs.replication should correspond to the number of nodes)
```
<property>
 <name>dfs.replication</name>
 <value>5</value>
</property>
<property>
  <name>dfs.namenode.name.dir</name>
  <value>file:///home/hduser/hadoopdata/hdfs/namenode</value>
</property>
<property>
 <name>dfs.datanode.data.dir</name>
 <value>file:///home/hduser/hadoopdata/hdfs/datanode</value>
</property>
<property>
 <name>dfs.permissions</name>
 <value>false</value>
</property>
```