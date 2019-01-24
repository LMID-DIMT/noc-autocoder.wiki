### Prerequisites:
* Java 8
* Hadoop cluster _(single or multinode)_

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
5. Own the mahout directory
```
$ sudo chown -R hduser /usr/local/mahout
```
6. Configure hduser environment path
```
$ vi ~/.bashrc

Add:
	export MAHOUT_HOME=/usr/local/mahout
	export PATH=$PATH:$SCALA_HOME/bin:$JAVA_HOME:$SPARK_HOME/bin:$MAHOUT_HOME/bin:
```
7. Reload
```
$ source ~/.bashrc
```
8. Test
```
$ mahout version
```