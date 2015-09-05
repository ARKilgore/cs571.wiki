## Quiz 0

* Create a [Github](http://github.com) account if you don't already have one.
* Fork this repository by clicking the `Fork` button at the right-upper corner.
* Import the forked repository to the IDE (e.g., [Eclipse](http://eclipse.org), [IntelliJ](https://www.jetbrains.com/idea/)) as a Java project on your local machine.
* Compile the project with either a command line or your IDE.
```
mvn compile
```
* Run the [MavenTest](../blob/master/src/test/java/edu/emory/mathcs/nlp/bin/MavenTest.java).
* Take the [screenshot](../blob/master/src/test/resources/edu/emory/mathcs/nlp/img/jinho_choi.png) showing the success of your unit test and rename it with your full name (e.g., `jinho_choi.png`).
* Put the screenshot under your [img](../blob/master/src/test/resources/edu/emory/mathcs/nlp/img) folder.
* Commit and push your change to your Github repository.

## Quiz 1

* Read the post on [POSTagger](../blob/master/src/main/resources/md/POSTagger.md).
* Download the training, development, and evaluation data: [wsj-pos.tgz](http://mathcs.emory.edu/~choi/courses/cs571/dat/wsj-pos.tgz).
* Run [POSDevelop](../blob/master/src/test/java/edu/emory/mathcs/nlp/component/pos/POSDevelop.java) and show the difference between:
 * Perceptron vs. AdaGrad.
 * Averaging vs. non-averaging.
 * L2-regularization (extra credit).
* Create a wiki page `Part-of-Speech Tagging Results` under your repository and report your findings.