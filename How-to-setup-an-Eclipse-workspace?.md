### A) Preconditions

1. Define the system property MAVEN_HOME (MOGLiCC tests will use this property to find your maven installation)

2. Define the system property MAVEN_REPO (MOGLiCC tests will use this property to find neccessary maven artefacts)

3. Download maven plugin ['cpsuite' version 1.2.6](http://johanneslink.net/projects/cpsuite.jsp) and add it to your local maven repository or your artifactory installation.

4. Get the MOGLiCC resources (either be cloning the repository or downloading the repository zip).


### B) IDE Configuration

1. Configure your maven installation in your IDE (Eclipse: Preferences-Maven-Installations)

2. Configure a Java 1.6 JDK as basic setting in your IDE (Eclipse: Preferences-Java-Installed JREs).

3. Configure "UTF-8" as basic charset in your IDE (Eclipse: Preferences-General-Workspace).

### C) Workspace

1. Import the MOGLiCC resources as Maven Projects (for that Eclipse needs the m2e plugin).

2. In file "application\src\main\resources\release\startMOGLiCodeCreator.bat" adapt variable 'JAVABIN' to the path of the JDK defined in step B2, e.g. "C:\Program Files (x86)\Java\jre6\bin".

3. Extend build path of project 'application' by all other projects except "inttest" (Properties - Java Build Path - Project). After refreshing and cleaning your workspace all resources should now compile.

4. Run "application/src/test/java/com/iksgmbh/moglicc/testexecutor/UnitTestExecutor.java" as JUnit Test. All Unit-Tests of the workspace should be executed successfully.

5. In your IDE create a launch configuration to execute 'maven clean install' and run it.

6. Execute "Run as JUnit Test" on project 'inttest'. All Integration-Tests should be executed successfully.

7. Run "application/src/test/java/com/iksgmbh/moglicc/testexecutor/BuildReleaseAndTestSystem.java" as JUnit Test. A release candidate is build and automatically tested. All System-Tests should be executed successfully.

Having all resource compiled and tested successfully on unit, integration and system level, your MOGLiCC development environment is ready for work.

