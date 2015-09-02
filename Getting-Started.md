## Development Environment

* [Java SE Development Kit](http://www.oracle.com/technetwork/java/javase/): 1.8.x or above.
* [Apache Maven](http://maven.apache.org/index.html): 3.1.x or above.
* [Git](http://git-scm.com/): 2.3.x or above.
* [LaTex](http://www.latex-project.org/latex3.html).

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

* Run [POSTest](../blob/master/src/test/java/edu/emory/mathcs/nlp/component/pos/POSTest.java) with several machine learning algorithms and hyper-parameters.
* Use ambiguity classes as features and see how the accuracy improves.
* Create a wiki page `Part-of-Speech Tagging Results` under your repository and report your findings.