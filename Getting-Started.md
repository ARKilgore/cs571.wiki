## Java Development Kit (JDK)

* Download the latest version of JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install.
* Make sure the version is 1.8.x or higher by typing `java -version` on a terminal.

## Eclipse

* Download the latest version of Eclipse from [here](http://www.eclipse.org/downloads/) and install.
* Launch Eclipse by double-clicking [the icon](http://www.eclipse.org/downloads/images/classic2.jpg).
 * If it prompts to specify a working directory, keep the default one (`Workspace`).
 * If it shows a `Welcome` tab, close the tab.
* Create a new project `CS323` by choosing `File -> New -> Java Project`.
* Create a package `utils` by right-clicking `[CS323] -> New -> Package`.
* Create a class [`MathUtils`](../tree/master/src/main/java/edu/emory/mathcs/cs323/utils/MathUtils.java) by right-clicking `{utils} -> New -> Class`.
* Add the following methods to the `MathUtils` class:
```
static public int getMiddleIndex(int beginIndex, int endIndex)
{
    return beginIndex + (endIndex - beginIndex) / 2;
}
	
static public void main(String[] args)
{
    System.out.println(getMiddleIndex(0, 10));
}
```
* Run the program by choosing `Run -> Run`.
* If you see `5` on the console, your program is successfully run.

## JUnit Test

* Right click on the `CS323` project and choose `Build Path -> Add Libraries`.
* Choose `JUnit` and add `JUnit 4`.
* Create a class [`MathUtilsTest`](../tree/master/src/test/java/edu/emory/mathcs/cs323/utils/MathUtilsTest.java) under the `utils` package.
* Add the following method to the `MathUtilsTest` class.
 * Make sure to include the [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html) annotation.
```
@Test
public void getMiddleIndexTest()
{
    assertEquals(MathUtils.getMiddleIndex(0, 10), 5);
}
```
* Run the test by choosing `Run -> Run`.
* If you see a green bar, your test is passed.

## Quiz

* Login to `lab0z.mathcs.emory.edu`.
* Create a directory `quiz0` under the `cs323` directory.
* Put `MathUtils.java` and `MathUtilsTest.java` under `cs323/quiz0`.
* If you are using a Windows machine with no command-line tools:
 * Use an FTP client (e.g., [FileZilla](https://filezilla-project.org)) to upload your files.
* If you are using a Mac/Linux machine:
 * Run the following command (replace `yourID` with your `mathcs` ID).
```
rsync -avc MathUtils.java MathUtilsTest.java yourID@lab0z.mathcs.emory.edu:~yourID/cs323/quiz0/
```
