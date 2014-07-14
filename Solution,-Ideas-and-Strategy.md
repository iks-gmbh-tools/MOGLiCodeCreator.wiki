[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

---

MOGLiCC is a Java programm started by calling its main method via a start script. The application core represents a simple plugin container. When started, the container basically searches for available plugins, initializes all plugins and finally executes the plugins in a defined order. The business logic (code generation) is separated into four different concerns: 

1. reading the model data

2. reading the templates

3. creating and calling the velocity engine for the defined templates and the model

4. writting the result into the file system

-

For these concerns specific plugins exists:

1. StandardModelProvider and ExcelStandardModelProvider for concern 1

2. The generators FileMaker, LineInserter and TreeBuilder for concern 2 and 4

3. VelocityEngineProvider for concern 3.

The plugins are separated into two types: provider and generator plugins.

-

There exist the following domain specific dependencies between the plugins:

![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/PluginDomainDependencies.png)

-

For explanations of individual terms, see the [Glossary] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Glossary).

---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)