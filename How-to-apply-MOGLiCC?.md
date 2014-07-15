[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

---

The MOGLi Code Creator is released as a zip-file. After unzipping its content, a lib directory containing the MOGLiCC jar files and a start batch file is present. Having set the environment variable JAVA_HOME pointing on a 1.6 JRE, the Code Creator will do its job when calling the start batch. When called the first time, some directories are created and a number of default files are extracted from the jar source files. The most important directories are “input” and “output”. For each plugin that needs input data, the input directory contains a subdirectories named after the plugin the data belongs to. The same is true for the output dir, but in addition old output files are deleted on every application start. The input directory together with the corresponding output directory can be organized in different workspaces. The “application.properties” file allows you to move the default workspace directory – the application root directory – to an arbitrary file system folder. In this way, you can manage code generation for different projects. For more information how to configure a workspace directory read the default application properties file.

You may wish to deactivate a certain generator plugin, because, for instance, you do not wish its result being generated. For that purpose you can use the workspace properties file. For more information about plugin deactivation read the default workspace properties file.

For each workspace, a log directory exists containing the log output of the last application run. With every application start the old logfiles are deleted. The main log file is named “_MOGLi.log” and contains log output of the core module (See 6. How is MOGLiCC designed?). For any problem analysis, the end of this file is the first place to look. Each plugin has its own log file with additional plugin specific information.

A) [[How to define a model?]]

B) [[How to define a template?]]

C) [[How to validate MetaInfo elements?]]

### VelocityClassBasedFileMaker vs. VelocityModelBasedLineInserter
 
There are four differences between these two generators. 

First, only the inserter can insert into existing files and create new ones, whereas the file maker can only create new files. 

Second, the artefact property “TargetDir” is mandatory for the inserter (otherwise iT would be unkown where to insert), but not so for the file maker. 

Third, for the file maker must exist exactly one main template, for the inserter more than main templates are possible, but they must reference the same target file, allowing to insert into different sections within the same target file.

Fourth, “class based” means, that for each class defined in the model an output artefact (a file, e.g. a JavaBean) is created. “Model based” means that an insertion is made in only one file (or only one output artefact is created) for the whole model. 

The concept of class based and model based plugins may appear difficult. The template of an input artefact of a model based generator is merged with the whole model that results into one output artefact. This is useful e.g. for generating a configuration file that contains for each class in the model some lines with configuration instructions (e.g. a hibernate configuration). In short: Template + Model definition = one target file. Instead, the template of an input artefact of a class based generator is not merged with the whole model but with each class within the model. For 10 classes in the model this results in 10 output artefacts for each input artefact. This is useful e.g. for generating java beans for a group of classes. In short: Template + Class Definitions = many target files.



---

[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

