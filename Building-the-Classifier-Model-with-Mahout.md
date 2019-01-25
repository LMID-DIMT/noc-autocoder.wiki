### Prerequisites:
* Preprocessed training set stored in HDFS
* Mahout Machine Learning framework
* Hadoop computing engine (Map Reduce)

### 1. Create a working directory in HDFS for English and French 
```
$ hdfs dfs -mkdir /user/servo/noc2016
$ hdfs dfs -mkdir /user/servo/noc2016/en
$ hdfs dfs -mkdir /user/servo/noc2016/en/workdir
$ hdfs dfs -mkdir /user/servo/noc2016/fr
$ hdfs dfs -mkdir /user/servo/noc2016/fr/workdir
```

### 2. Set workdir folder in your environment path
```
$ export MAHOUT_WORK_DIR=/user/servo/noc2016/en/workdir
```
### 3. Create sequence files
```
$ mahout seqdirectory -i /user/servo/raw_data/noc2016_corpus/en -o /user/servo/noc2016/en/workdir/noc2016-seq -ow
```

### 4. Convert sequence files to vectors
```
$ mahout seq2sparse -i /user/servo/noc2016/en/workdir/noc2016-seq -o /user/servo/noc2016/en/workdir/noc2016-vectors -lnorm -nv -wt tfidf
```
### 5. Creating training and holdout set with a random 80-20 split of the generated vector dataset _(Optional)_
```
$ mahout split -i /user/servo/noc2016/en/workdir/noc2016-vectors/tfidf-vectors --trainingOutput /user/servo/noc2016/en/workdir/noc2016-train-vectors --testOutput /user/servo/noc2016/en/workdir/noc2016-test-vectors --randomSelectionPct 40 --overwrite --sequenceFiles -xm sequential
```
### 6. Training with Multinomial Naive Bayes algorithm
```
$ mahout trainnb -i /user/servo/noc2016/en/workdir/noc2016-train-vectors -o /user/servo/noc2016/en/workdir/model80 -li /user/servo/noc2016/en/workdir/labelindex2 -ow
```
### 7. Testing on 80% training set and using 20% as test set
```
$ mahout testnb -i /user/servo/noc2016/en/workdir/noc2016-train-vectors -m /user/servo/noc2016/en/workdir/model80 -l /user/servo/noc2016/en/workdir/labelindex2 -ow -o /user/servo/noc2016/en/workdir/noc2016-test-vectors
```
### 8. Repeat steps 1 to 7 to build the French classifier model						
	

***

#### Reference:
+ [https://mahout.apache.org/users/classification/bayesian.html](https://mahout.apache.org/users/classification/bayesian.html)

+ [http://mahout.apache.org/users/classification/twenty-newsgroups.html](http://mahout.apache.org/users/classification/twenty-newsgroups.html)

+ [https://www.tutorialspoint.com/mahout/mahout_classification.htm](https://www.tutorialspoint.com/mahout/mahout_classification.htm)

+ [https://social.technet.microsoft.com/wiki/contents/articles/13811.the-hadoop-on-azure-mahout-classification-sample-tutorial.aspx](https://social.technet.microsoft.com/wiki/contents/articles/13811.the-hadoop-on-azure-mahout-classification-sample-tutorial.aspx)

