[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

The quality of the MOGLiCC application is assured by the following kinds of tests:

1. Automated Unit Tests
2. Automated Integration Tests
3. Automated System Tests
4. Manual System Tests

### 1. Automated Unit Tests
MOGLiCC is developed by applying the TDD paradigma. By that way, the code coverage for the different components varies between 70 and  90 percent (using [EclEmma] (http://www.eclemma.org/)). The unit tests are automatically added to a general unit test suite by applying the cpsuite tool. To make this working, the cpsuite sources are redeployed within the MOGLiCC workspace. This is necessary, because [cpsuite] (http://johanneslink.net/projects/cpsuite.jsp) is not available from any public maven repositories. Once in the local maven repository, the cpsuite sources are no more needed.

It is a good MOGLiCC practise to create in each project a TestParent class that contains all plugin specific settings. All TestParents are subclasses of AbstractMOGLiTest implemented in the test project. This abstract class provides MOGLiCC specific functionality. By this 'Best Practise' it is very easy to write and manage the unit tests.

The general unit test suite is called UnitTestExecutor and is located in [application/.../testexecutor] (https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/src/test/java/com/iksgmbh/moglicc/testexecutor). This suite automatically collects all junit tests found in the classpath.

This collection of junit tests represents the first step of the MOGLiCC quality assurance.


### 2. Automated Integration Tests
The second step of the MOGLiCC quality assurance is the sum of all junit tests in the inttest project. The success of these tests depends on components that have been successfully unit tested and built. For this prerequiste, `mvn clean install` must be called successfully on the MOGLiCC parent project. The integration tests allow to test and, if necessary, to debug the MOGLiCC sources when two or more components interact.

The intergration tests are separated into the inttest project for reasons explained in [Das fachlich offene Dependency- Management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf).

### 3. Automated System Tests
The third step of the MOGLiCC quality assurance are all tests defined by the suite called SystemTestExecutor located in [application/.../testexecutor] (https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/src/test/java/com/iksgmbh/moglicc/testexecutor). The system tests are executed as JUnit tests. Before the test execution starts, a release candidate is built. Before each system test the released zip  file is unzipped into a system test directory and the result used to execute the MOGLiCC application.

The system tests are configurable by the [test.properties] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/application/src/main/resources/test.properties) file. It contains the setting **cleanupWhenFinished** which usually is set to false. This does not clean the release dir and allows to analyse it. The test.properties files also contains the setting **buildReleaseBeforeTesting** which is usually set to true. This makes the build test building the current version of release candidate (see [Build and Release] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Build-and-Release)).

### 4. Manual System Tests
Only after the release candidate is tested manually and regarded as ready, the release becomes available in github.

### Deployment Pipeline
There are  release scripts to run the automated steps 1-3 in one turn. However, the intermediate results are currently not yet analysed automatically and need to be reviewed manually. The scripts are located in [application/mavenScripts] (https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/mavenScripts).

---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
