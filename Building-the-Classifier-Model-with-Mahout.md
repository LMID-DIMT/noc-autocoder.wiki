### Prerequisites:
* Preprocessed training set stored in HDFS
* Mahout Machine Learning framework
* Hadoop computing engine (Map Reduce)

### Create a working directory in HDFS for English and French 
```
$ hdfs dfs -mkdir /user/servo/noc2016
$ hdfs dfs -mkdir /user/servo/noc2016/en
$ hdfs dfs -mkdir /user/servo/noc2016/en/workdir
$ hdfs dfs -mkdir /user/servo/noc2016/fr
$ hdfs dfs -mkdir /user/servo/noc2016/fr/workdir
```

### Set workdir folder in your environment path
```
$ export MAHOUT_WORK_DIR=/user/servo/noc2016/en/workdir
```
