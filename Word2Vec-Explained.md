#Word2Vec Explained

###Word2Vec Class
First, a negative sampling object is assigned to "optimizer", if the configuration has been set to negative sampling. Otherwise the optimizer will be given an Hierarchi
calSoftmax object.
This initialization accepts configuration details like vocabulary, a sigmoid function, vector size and negative size.

This optimizer is used both in the skipgram and in the bagofwords algorithms, each a
lgorithrm calls a method from the negative sampling class.


###Negative Sampling Class

The distribution table is set to the size of the vocabulary time the sample size tim
es 10. The amount of occurances of a single word within this table is set as a funct
ion of how many times that word occurs in the sample (see nextDistribution() ). This
 is the set up for both the skipgram and bagofwords algorithms. The negative samples
 will be chosen from this set.

learnSkipGram() and learnBagOfWords() both take a random sample set from getNegative
Sampling() and train their models based on this negative space.

getNegativeSampling() takes random elements (but not the current word) from the distribution table and adds them to the negative sample set.
