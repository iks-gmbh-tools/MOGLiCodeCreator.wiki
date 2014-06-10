### A) Preconditions

1. If not yet done, install a Java JDK on your system - version 1.6 or higher.

2. If not yet done, install Maven on your system - version 3.0.x or higher.

3. If not yet done, install your IDE on your system. Eclipse 4.2 (Juno) is a good choice.

4. If not yet done, define the system property MAVEN_HOME (MOGLiCC tests will use this property to find your maven installation)

5. Define the system property MAVEN_REPO (MOGLiCC tests will use this property to find neccessary maven artefacts)

6. Get the MOGLiCC resources (either be cloning the repository or downloading and unzipping the repository zip).


### B) IDE Configuration

1. Configure your maven installation in your IDE (Eclipse: Preferences-Maven-Installations)

2. Configure your Java JDK as a basic setting in your IDE (Eclipse: Preferences-Java-Installed JREs). 

3. Configure "UTF-8" as basic charset in your IDE (Eclipse: Preferences-General-Workspace).

### C) Workspace

1. Import the MOGLiCC resources as Maven Projects (for that Eclipse needs the m2e plugin). If your Java version defined in B2 is different to 1.6, adapt the setting of the maven-compiler-plugin in the pom.xml of the source project 'parent' correspondingly.

2. In file "application\src\main\resources\release\startMOGLiCodeCreator.bat" adapt variable 'JAVABIN' to the path of the JDK defined in step B2, e.g. "C:\Program Files (x86)\Java\jre6\bin".

3. Extend build path of project 'application' by all other projects except "inttest" (Properties - Java Build Path - Project). After refreshing and cleaning your workspace all resources should now compile.

4. Run "application/src/test/java/com/iksgmbh/moglicc/testexecutor/UnitTestExecutor.java" as JUnit Test. All Unit-Tests of the workspace should be executed successfully.

5. In your IDE create a launch configuration for project 'parent' to execute 'maven clean install' on it. Run it. Maven build should be successful.

6. Check application/src/main/resources/build.properties. Alternatively to step A4 aand A5, adapt Maven properties to your local system.

7. Execute "Run as JUnit Test" on project 'inttest'. All Integration-Tests should be executed successfully.

8. Run "application/src/test/java/com/iksgmbh/moglicc/testexecutor/BuildReleaseAndTestSystem.java" as JUnit Test. A release candidate is build and automatically tested. All System-Tests should be executed successfully.

Having all resource compiled and tested successfully on unit, integration and system level, your MOGLiCC development environment is ready for work.

***

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki)