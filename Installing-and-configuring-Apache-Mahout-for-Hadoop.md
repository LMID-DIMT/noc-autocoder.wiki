### Prerequisites:
* Java 8
* Hadoop cluster _(single or multinode)_
* Static IP for each node
### Installing Apache Mahout
1. Download the official release of Apache Mahout

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[https://mahout.apache.org/general/downloads](https://mahout.apache.org/general/downloads)

2. Upload the downloaded package to master (e.g. _apache-mahout-distribution-0.13.0.tar.gz_)

3. Login to the master node
```
$ ssh hduser@master
```
4. Unpack and install to /usr/local/mahout
```
$ tar xvzf apache-mahout-distribution-0.13.0.tar.gz
$ sudo mv apache-mahout-distribution-0.13.0 /usr/local/mahout
```
5. Own mahout
```
$ sudo chown -R hduser /usr/local/mahout
```

