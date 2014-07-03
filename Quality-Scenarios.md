[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

---

**Table 1** is a list of Good-Case scenarios. MOGLiCC can be applied in several ways to which the table 1 refers as application type. See table 3 for details. The quality goals in table 1 refer to [].

|No.|Description|MOGLiCC application type|Quality goals|
|----|-----------|-----|---|
|1|A programmer interested in testing MOGLiCC and seeing a demonstration of its functionalities, is able within minutes to download the MOGLiCC zip file of the current version, to unzip it, to execute the start script in order to analyse generated output. Execution is possible on Windows, Ubuntu and MacOS operating systems and lasts on an average developer machine less than 5 seconds maximum.|A|Goal 3, 4|
|2|An experienced Java programmer interested in applying MOGLiCC in order to generate JavaBeans for a domain model, is able to do this for a simple model within one hour without any previous knowledge about MOGLiCC.|B|Goal 2|
|3|An experienced Java programmer interested in applying MOGLiCC in order to validate JavaBeans (e.g. for mandatory fields and field length), is able to do this for a simple data model within one hour without any previous knowledge about MOGLiCC.|B|Goal 2|
|4|An experienced Java programmer interested in applying MOGLiCC in order to create builder classes for domain objects, is able to do this for a simple data model within one hour without any previous knowledge about MOGLiCC (A builder class is a tool specific for a certain JavaBean with which instances with test data can easily be created for test purpose - see http://en.wikipedia.org/wiki/Builder_pattern).|B|Goal 2|
|5|An experienced Java programmer interested in applying MOGLiCC in order to create large amounts of test objects for a domain model with test data read from an Excel file, is able to do this for a simple data model within two hours without any previous knowledge about MOGLiCC.|B|Goal 2|
|6|An experienced Java programmer interested in applying MOGLiCC in order to generate a mapper class for mapping data from a given source object to a give target object, is able to do so for a simple mapping within two hours with basic knowledge of the Velocity Template Language VTL (see [velocity.apache.org/engine/releases/velocity-1.5/user-guide.html](velocity.apache.org/engine/releases/velocity-1.5/user-guide.html)).|C|Goal 2|
|7|An experienced Java programmer interested in applying MOGLiCC in order to generate a configuration file of a well-defined format,  is able to so for a little configuration within two hours with basic knowledge of the Velocity Template Language VTL (see velocity.apache.org/engine/releases/velocity-1.5/user-guide.html).|C|Goal 2|
|8|An experienced Java programmer interested in applying MOGLiCC in order to generate a project folder consisting of a typical set of files, is able to so for a  simple folder structure within two hours.|C|Goal 2|
|9|An experienced Java programmer interested to create a new MOGLiCC plugin for a new special purpose, is able to generate a new project folder for the new plug-in (containing properties file and starter class with all necessary method stubs) within two hours.|D|Goal 1|
|10|A MOGLiCC user sets the template property 'createNew' to false, modifies the previously generated target file manually and executes MOGLiCC again. The manually done changes in the target file are still available.|All| |
|11|A MOGLiCC user sets the template property 'createNew' to true, modifies the model file and executes MOGLiCC several times. The target file does not change when the execution is repeated.|All| |

---

**Table 2** is a list of Bad-Case scenarios. 


---

**Table 3** lists application types that can be distnguished using MOGLiCC.

|MOGLiCC application type|Description|
|----|-----------|
|A|MOGLiCC must be executed only.|
|B|The data model for the standard model provider that uses the templates of the MOGLiCC JavaBean Group must be modified.|
|C|A new data model for the standard model provider and a template for a generator plugin that uses this new data model must be written.|
|D|A data model for the standard model provider that uses the MOGLiPlugin templates must be modified.|

---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)