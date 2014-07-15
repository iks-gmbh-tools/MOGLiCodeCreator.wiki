[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

---

### The release zip
The MOGLi Code Creator is released as a zip-file. The last version is found [here] (https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/releasedBuilds). After unzipping its content, a lib directory containing the MOGLiCC jar files and a start batch file is present. 

### Starting MOGLiCC
Having set the environment variable JAVA_HOME pointing on a 1.6 JRE, the Code Creator will do its job when calling the start batch. When called the first time, some directories are created and a number of default files are extracted from the jar source files. 

### Input and Output
The most important directories are “input” and “output”. For each plugin that needs input data, the input directory contains a subdirectories named after the plugin the data belongs to. The same is true for the output dir, but in addition old output files are deleted on every application start. The input directory together with the corresponding output directory can be organized in different workspaces.

### Using different workspaces
The “application.properties” file allows you to move the default workspace directory – the application root directory – to an arbitrary file system folder. In this way, you can manage code generation for different projects. For more information how to configure a workspace directory read the default application properties file.

### Deactivation of specific plugins
You may wish to deactivate a certain generator plugin, because, for instance, you do not wish its result being generated. For that purpose you can use the workspace properties file. For more information about plugin deactivation read the default workspace properties file.

For each workspace, a log directory exists containing the log output of the last application run. With every application start the old logfiles are deleted. The main log file is named “_MOGLi.log” and contains log output of the core module (See 6. How is MOGLiCC designed?). For any problem analysis, the end of this file is the first place to look. Each plugin has its own log file with additional plugin specific information.

### Further topics:

A) [[How to define a model?]]

B) [[How to define a template?]]

C) [[How to validate MetaInfo elements?]]

D) [[How to follow the MOGLiCC workflow?]]

E) [[VelocityClassBasedFileMaker vs. VelocityModelBasedLineInserter]]

F) [[Class Based vs Model Based]]

---

[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

