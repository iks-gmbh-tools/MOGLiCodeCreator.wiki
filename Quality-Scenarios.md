[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

# Application types

MOGLiCC can be applied in several ways to which tables 2 and 3 refer as application type. 

**Table 1**: MOGLiCC application types 

|Application type|Description|
|----|-----------|
|A|MOGLiCC must be executed only.|
|B|The existing data model for the standard model provider that belongs to the templates of the MOGLiCC JavaBean Group must be modified.|
|C|A new data model for the standard model provider and one or more template(s) for a generator plugin that uses this new data model must be created.|
|D|A data model for the standard model provider that uses the MOGLiPlugin templates must be modified.|


# Good-Case scenarios

Typical szenarios demonstrate how MOGLiCC can be apllied. Quality goals refer to chapter 1 [Introduction and Goals] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Introduction-and-Goals).

**Table 2**: Good-Case scenarios

|No.|Description|Application type|Quality goal(s)|
|----|-----------|-----|---|
|1.|A programmer interested in testing MOGLiCC and seeing a demonstration of its functionalities, is able within minutes to download the MOGLiCC zip file of the current version, to unzip it, to execute the start script in order to analyse generated output. Execution is possible on Windows, Ubuntu and MacOS operating systems and lasts on an average developer machine less than 5 seconds maximum.|A|1,2,4|
|2.|An experienced Java programmer interested in applying MOGLiCC in order to generate JavaBeans for a domain model, is able to do this for a simple model within two hours without any previous knowledge about MOGLiCC.|B|2,6|
|3.|An experienced Java programmer interested in applying MOGLiCC in order to validate JavaBeans (e.g. for mandatory fields and field length), is able to do this for a simple data model within two hours without any previous knowledge about MOGLiCC.|B|2,6|
|4.|An experienced Java programmer interested in applying MOGLiCC in order to create [builder classes] (http://en.wikipedia.org/wiki/Builder_pattern) for domain objects, is able to do this for a simple data model within two hours without any previous knowledge about MOGLiCC. (A [builder] (http://en.wikipedia.org/wiki/Builder_pattern) is a tool, that is specific for a certain data class and used to easily create instances of this data class, e.g. for test purpose).|B|2,6|
|5.|An experienced Java programmer interested in applying MOGLiCC in order to create large amounts of test objects for a domain model with test data read from an Excel file, is able to do this for a simple data model within four hours without any previous knowledge about MOGLiCC.|B|2,6|
|6.|An experienced Java programmer interested in applying MOGLiCC in order to generate a mapper class for mapping data from a given source object to a give target object, is able to do so for a simple mapping within three hours with basic knowledge of the Velocity Template Language VTL (see [velocity.apache.org/engine/releases/velocity-1.5/user-guide.html](velocity.apache.org/engine/releases/velocity-1.5/user-guide.html)).|C|2,7|
|7.|An experienced Java programmer interested in applying MOGLiCC in order to generate a configuration file of a well-defined format,  is able to so for a little configuration within three hours with basic knowledge of the Velocity Template Language VTL (see velocity.apache.org/engine/releases/velocity-1.5/user-guide.html).|C|2,7|
|8.|An experienced Java programmer interested in applying MOGLiCC in order to generate a project folder consisting of a typical set of files, is able to so for a  simple folder structure within four hours.|C|2,9|
|9.|An experienced Java programmer interested to create a new MOGLiCC plugin for a new special purpose, is able to generate a new project folder for the new plug-in (containing properties file and starter class with all necessary method stubs) within one hours.|D|2,5,8|
|10.|A MOGLiCC user wishes to generate sources for more than one projects and plans to separate model files and templates for one projects from those of others. The MOGLiCC user defines in the file 'application.properties' workspace directories for each project as comment lines. By commenting in one of these lines, the corresponding workspace is used for the next MOGLiCC application. |B,D|3|
|11.|A MOGLiCC user sets the template property 'createNew' to false, modifies the previously generated target file manually and executes MOGLiCC again. The manually done changes in the target file are still available.|B,C,D|9|
|12.|A MOGLiCC user sets the template property 'createNew' to true, modifies the model file and executes MOGLiCC several times. The target file does not change when the execution is repeated.|B,C,D|9|


# Bad-Case scenarios

Typical szenarios for erroneously executing MOGLiCC demonstrate how problems the MOGLiCC user can handle execution problems. Quality goals refer to [].

**Table 3:** Bad-Case scenarios

|No.|Description|Application type|Quality goals|
|----|-----------|-----|---|
|1.|A MOGLiCC user modifies the model file in a way that the ModelProvider fails to parse it (e.g. due to misspelling keywords such as 'model', 'class', 'attribute'). The execution of MOGLiCC results in an error protocol file to be found in the application root directory where the MOGLiCC start script is located. This protocol file alloes to identify the problem.|B,D|10|
|2.|A MOGLiCC user modifies a template file in a way that the corresponding Generator fails to parse it (e.g. due to breaking the if-then-else syntax of the VTL). The execution of MOGLiCC results in an error protocol file to be found in the application root directory where the MOGLiCC start script is located. This protocol file alloes to identify the problem.|C|10|
|3.|A MOGLiCC user specifies a MetaInfo object in the model file which breaks a MetaInfo validation rule. Such rules can be defined for a generatot whose templates are using this MetaInfo. The execution of MOGLiCC results in an error protocol file to be found in the application root directory where the MOGLiCC start script is located. This protocol file alloes to identify the problem.|B,C,D|10|
|6.|A MOGLiCC user modifies the model file or a template in way that causes an unexpected error and the error protocol file does not help to fix the problem. The log files located in the log subdirectory of the current MOGLiCC workspace contains technical information what MOGLiCC has done during the last execution. The main log file is called '_MOGLiCC.log'.|B,C,D|10|
|5.|A MOGLiCC user modifies the model file or a template in way that does not cause an MOGLiCC error but results into an unexpected result. The report files located in the report subdirectory of the current MOGLiCC workspace contains daomain information what MOGLiCC has done during the last execution.|B,C,D|10|


---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)