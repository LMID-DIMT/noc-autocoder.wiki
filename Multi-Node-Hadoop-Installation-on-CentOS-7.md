### Preparation
1. Determine the number of nodes in your Hadoop cluster
2. Network all nodes and assigned a static IP for each
3. Install Hadoop on each node by following the instructions from this link [Single-Node Hadoop Installation on CentOS 7](https://github.com/LMID-DIMT/noc-autocoder/wiki/Single-Node-Hadoop-Installation-on-CentOS-7). 
4. Determine the IP address of your master node
5. Delete previous data in your namenode and datanode (all nodes)
```
$ rm -rf /home/hduser/hadoopdata/hdfs/namenode
$ rm -rf /home/hduser/hadoopdata/hdfs/datanode
```

### Multinode Hadoop configuration  (cluster architecture)


