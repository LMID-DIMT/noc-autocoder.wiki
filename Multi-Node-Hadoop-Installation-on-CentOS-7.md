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
9. Edit _mapred-site.xml_
```
<property>
 <name>mapreduce.framework.name</name>
 <value>yarn</value>
</property>
```
10. Edit _yarn-site.xml_
```
<property>
 <name>yarn.nodemanager.aux-services</name>
 <value>mapreduce_shuffle</value>
</property>
<property>
 <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
 <value>org.apache.hadoop.mapred.ShuffleHandler</value>
</property>
<property>
 <name>yarn.nodemanager.pmem-check-enabled</name>
 <value>false</value>
</property>
<property>
<name>yarn.nodemanager.vmem-check-enabled</name>
 <value>false</value>
</property>
```
### Prepare the master namenode
1. Logon to hduser@master
```
$ ssh hduser@master
```
2. Format namenode
```
$ hdfs namenode -format
```
### Start the Hadoop cluster
1. Start the master namenode. This will also automatically start the datanodes on all connected slaves.
```
$ start-dfs.sh
$ start-yarn.sh
```
2. Check each node's daemons to verify if running.
```
	Master Node
	 $ ssh hduser@master
	 $ jps

         Sample Output:

		4577 SecondaryNameNode
		4737 ResourceManager
		4851 NodeManager
		5177 Jps
		4270 NameNode

	Slave Nodes
	 $ ssh hduser@slave1
	 $ jps
         
         Sample Output:

		1717 DataNode
		1814 NodeManager
		1963 Jps

        Repeat Slave Node test for other slave nodes in the cluster
```
### Test, create folders, copy local files to the Hadoop Distributed File System (HDFS)
1. Create a folder in HDFS
``` 
$  hdfs dfs -mkdir /user
$  hdfs dfs -mkdir /user/servo
$  hdfs dfs -mkdir /user/servo/raw_data
```
2. Copy a local files to HDFS folder
```
$ hdfs dfs -copyFromLocal 20_newsgroups /user/servo/raw_data
$ hdfs dfs -copyFromLocal titanic.csv /user/servo/raw_data 
```
3. You can view the HDFS folder structure and the copied files on your web browser.

       http://master:50070
