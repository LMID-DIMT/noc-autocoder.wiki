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

### 8. Evaluating the training model accuracy with Confusion Matrix
The _mahout testnb_ command outputs a summary of the training set performance, accuracy/reliability statistics and a confusion matrix. A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known.

Training set performance and statistics sample:  	

```
19/01/30 15:54:42 INFO TestNaiveBayesDriver: Standard NB Results: 
=======================================================
Summary
-------------------------------------------------------
Correctly Classified Instances          :       1746	   94.7368%
Incorrectly Classified Instances        :         97	    5.2632%
Total Classified Instances              :       1843

=======================================================
Confusion Matrix
-------------------------------------------------------
a    	b    	c    	d    	e    	f    	g    	h    	i    	j    	k    	l    	m    	n    	o    	p    	q    	r    	s    	t    	u    	v    	w    	x    	y    	z    	ba   	bb   	bc   	bd   	be   	bf   	bg   	bh   	bi   	bj   	bk   	bl   	bm   	bn   	bo   	bp   	bq   	br   	bs   	bt   	bu   	bv   	bw   	bx   	by   	bz   	ca   	cb   	cc   	cd   	ce   	cf   	cg   	ch   	ci   	cj   	ck   	cl   	cm   	cn   	co   	cp   	cq   	cr   	cs   	ct   	cu   	cv   	cw   	cx   	cy   	cz  ...
...
=======================================================
Statistics
-------------------------------------------------------
Kappa                                       0.7173
Accuracy                                   94.7368%
Reliability                                93.6466%
Reliability (standard deviation)            0.1576
Weighted precision                          0.9603
Weighted recall                             0.9474
Weighted F1 score                           0.9456

19/01/30 15:54:42 INFO MahoutDriver: Program took 15565 ms (Minutes: 0.2594166666666667)

```
[Download the full statistical analysis and the confusion matrix data here](https://github.com/LMID-DIMT/noc-autocoder/blob/master/docs/confusionMatrix.txt)


### 9. Repeat steps 1 to 7 to build the French classifier model						
					
	

***

#### Reference:
+ [https://mahout.apache.org/users/classification/bayesian.html](https://mahout.apache.org/users/classification/bayesian.html)

+ [http://mahout.apache.org/users/classification/twenty-newsgroups.html](http://mahout.apache.org/users/classification/twenty-newsgroups.html)

+ [https://www.tutorialspoint.com/mahout/mahout_classification.htm](https://www.tutorialspoint.com/mahout/mahout_classification.htm)

+ [https://social.technet.microsoft.com/wiki/contents/articles/13811.the-hadoop-on-azure-mahout-classification-sample-tutorial.aspx](https://social.technet.microsoft.com/wiki/contents/articles/13811.the-hadoop-on-azure-mahout-classification-sample-tutorial.aspx)

