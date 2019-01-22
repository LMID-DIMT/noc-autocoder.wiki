### Prerequisites:
* Java 8
* Eclipse J2EE IDE
* SSH Server
* Static IP for each node

### Preparing your node for Hadoop installation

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

3. Save and exit _vi_ editor (ESC+:wq)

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
6. Update $HOME/.bashrc for hadoop user (hduser)
```
$ vi ~/.bashrc
```
7. Add Hadoop and Java environment path
```
export JAVA_HOME=/usr/java/jdk1.8.0_181 
export JAVA_JRE=/usr/java/jdk1.8.0_181/jre

# Set Hadoop-related environment variables
export HADOOP_HOME=/usr/local/hadoop
# Some convenient aliases and functions for running Hadoop-related commands
unalias fs &> /dev/null
alias fs="hadoop fs"
unalias hls &> /dev/null
alias hls="fs -ls"
# Add Hadoop bin/ directory to PATH
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
```
8. Reload and test 
```
$ source ~/.bashrc
$ java -version
$ echo $PATH
```
### Single-node Hadoop configuration
1. Edit hadoop environment file (_hadoop-env.sh_)
```
$ echo $JAVA_HOME	(copy the path for JAVA_HOME)
$ vi /usr/local/hadoop/etc/hadoop/hadoop-env.sh

Edit export JAVA_HOME...

# The java implementation to use.
export JAVA_HOME=/usr/java/jdk1.8.0_181

Save and exit (ESC+:wq)
```
2. Edit core-site.xml _(/usr/local/hadoop/etc/hadoop)_
```
$ vi /usr/local/hadoop/etc/hadoop/core-site.xml

Add:

<configuration>
 <property>
  <name>fs.default.name</name>
  <value>hdfs://localhost:9000</value>
 </property>
</configuration>

```
3. Create data folder for HDFS (Hadoop Distributed File System)

Hadoop file system is store in the /tmp folder by default. Best practice is to create a custom path for hdfs directories. Create directory for the main file system. Create subdirectories that will contain these folders that are declared in the value tag (e.g. /home/hduser/hadoopdata/hdfs/) in the hdfs-site.xml.
```
$ mkdir -p ~/hadoopdata
$ cd ~/hadoopdata
$ mkdir -p hdfs
$ cd hdfs
$ mkdir -p namenode
$ mkdir -p datanode
```
4. Configure hdfs-site.xml _(/usr/local/hadoop/etc/hadoop)_
```
$ vi /usr/local/hadoop/etc/hadoop/hdfs-site.xml

Add:

<configuration>
<property>
 <name>dfs.replication</name>
 <value>1</value>
</property>
<property>
  <name>dfs.name.dir</name>
  <value>file:///home/hduser/hadoopdata/hdfs/namenode</value>
</property>
<property>
  <name>dfs.data.dir</name>
  <value>file:///home/hduser/hadoopdata/hdfs/datanode</value>
</property>
</configuration>
```
5. Copy/Edit mapred-site.xml _(/usr/local/hadoop/etc/hadoop)_
```
$ cd /usr/local/hadoop/etc/hadoop
$ cp mapred-site.xml.template mapred-site.xml
$ vi mapred-site.xml

Add:

<property>
  <name>mapreduce.framework.name</name>
  <value>yarn</value>
</property>
```

6. Edit yarn-site.xml _(/usr/local/hadoop/etc/hadoop)_
```
$ vi yarn-site.xml

Add:

<property>
  <name>yarn.nodemanager.aux-services</name>
  <value>mapreduce_shuffle</value>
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
### Prepare, run and test Hadoop
1. Format namenode
```
$ hdfs namenode -format
```
2. Generate a new ssh RSA key for hduser
```
$ ssh-keygen -t rsa -P ""
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 0600 ~/.ssh/authorized_keys
$ ssh localhost
```
3. Start Hadoop service
```
$ start-dfs.sh
$ start-yarn.sh
```
4. Check hadoop daemons
```
$ jps

    Sample Output:

	1171 SecondaryNameNode
	1383 ResourceManager
	1483 NodeManager
	941 NameNode
	1037 DataNode
	1518 Jps
```
5. Test Hadoop on a web browser.

Allow port 50070 through the firewall.
```
$ sudo firewall-cmd --permanent --add-port=50070/tcp
$ sudo firewall-cmd --reload
```
Hadoop NameNode starts at port 50070 by default. 

Access your server on port 50070 on your favorite web browser. 
For example:

http://10.14.205.70:50070/ (testing on an external client)

http://localhost:50070/ (testing on the same machine)

6. Allow other Hadoop ports to pass through firewall by repeating step 5.

* Port **8088** - Show information about cluster and all applications
* Port **50090** - Show details about secondary namenode
* Port **50075** - Show details about DataNode

7. Stop all Hadoop daemons.
```
$ stop-yarn.sh
$ stop-dfs.sh
```



