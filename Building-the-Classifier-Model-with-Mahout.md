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
### Create sequence files
```
$ mahout seqdirectory -i /user/servo/raw_data/noc2016_corpus/en -o /user/servo/noc2016/en/workdir/noc2016-seq -ow
```

### Convert sequence files to vectors
```
$ mahout seq2sparse -i /user/servo/noc2016/en/workdir/noc2016-seq -o /user/servo/noc2016/en/workdir/noc2016-vectors -lnorm -nv -wt tfidf
```
### Creating training and holdout set with a random 80-20 split of the generated vector dataset _(Optional)_
```
$ mahout split -i /user/servo/noc2016/en/workdir/noc2016-vectors/tfidf-vectors --trainingOutput /user/servo/noc2016/en/workdir/noc2016-train-vectors --testOutput /user/servo/noc2016/en/workdir/noc2016-test-vectors --randomSelectionPct 40 --overwrite --sequenceFiles -xm sequential
```


