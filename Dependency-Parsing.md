#Instructions
Clone our repo and set up maven with:  
```
export MAVEN_OPTS:"-Xmx20g -XX:+UseConcMark
mvn compile
```  
and then run DEPTrain.java with
```
mvn exec:java -Dexec.mainClass="edu.emory.mathcs.nlp.bin.DEPTrain" -Dexec.args="-c /PATH/TO/DIRECTORY/src/main/resources/configuration/config_train_dep.xml -t /PATH/TO/TRAIN/DATA -d /PATH/TO/DEV/DATA -te dep -de dep -f 1"
'''