The basic plugin idea is described in chapter [Solution] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Solution%2C-Ideas-and-Strategy). Some further insight is provided in the [Building Block View] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Building-Block-View) and the [Runtime View] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Runtime-View). 

When the MOGLiCC start script is started the subdirectory "lib/plugins" in the application root dir (where the start script is located) is searched for MOGLiCC plugins.

A MOGLiCC plugin is a jar-file with following attributes:
- it contains a "Mogli.properties" file in the root dir
- this properties file contains the key "starterclass"
- the value of this key conatains a fully qualified classname
- to this class, a java file within the jar file exists
- this class implements one of the following MOGLiCC interface

![Plugin Hierarchy](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/PluginHierarchy.png)

![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/PluginInterfaces.png)

The MOGLiPlugin is the most basic plugin type providing methods such as getId(), getPluginType() and getDependencies(). The plugin container handles all plugins the following way:

- when found, a PluginMetaData object (e.g. containing the name of the starter class) is created for the plugin
- the plugin is loaded by instanciating the starter class via reflection and casting it on the type MOGLiPlugin 
- it is checked whether all defined dependencies are resolved and an execution order is calculated
- if necessary, extractable data (help and default input data) are read from the plugin's jar file and written into corresponding subdirectories of the application root directory
- a MOGLiCC infrastructure object is creaded and set to the plugin which is needed for execution (e.g. to get an instance from another plugin on which a dependency exist)
- the plugin is executed
- 


---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
