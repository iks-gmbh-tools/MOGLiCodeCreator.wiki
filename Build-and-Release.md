[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

The project 'application' allows to build and release the MOGLiCC application. Build result is a zip file, the release candidate, that contains the start scripts and all necessarry jar files in the correct file structure. 

Precondition for building the MOGLiCC application is, that all MOGLiCC components are 1. successfully unit tested and bundled to jar files and 2. successfully integration tested (see [Quality Assurance and Tests] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Quality-Assurance-and-Tests)). The first step is done by calling maven with `mvn clean install` in the MOGLiCC parent project.

The build of the release candidate is implemented in the class [MOGLiReleaseBuilder] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/application/src/main/java/com/iksgmbh/moglicc/build/MOGLiReleaseBuilder.java). Running this class as a Java application bundles the start scripts and all necessarry jar files into the release candidate. If and when the MOGLiReleaseBuilder is modified, the [BuildTestExecutor] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/application/src/test/java/com/iksgmbh/moglicc/testexecutor/BuildTestExecutor.java) suite allows to verify the change.

The build is configurable by the [build.properties] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/application/src/main/resources/build.properties) file. It contains three **version settings** 1. about the current developer version to be replaced, 2. about the release version to be set in the release candidate and 3. the next developer version. Mostly, the build is performed for system test purpose. After such a test run, the developer version shall remain the same. Therefore, the property **testRun** exists which is usually set to true. This makes the system tests restore the old version settings when finished. Only when a real release is to be built, testRun is to be set to true. Finally the build.properties file contains **maven settings** where the local maven installation an the local maven repository is found. This is needed by the MOGLiReleaseBuilder to do its job.

The workflow of manual steps to do for a real release is described in [HowToBuildAReleaseCandidate] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/application/HowToBuildAReleaseCandidate.txt).

---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
