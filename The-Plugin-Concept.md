The basic plugin idea is described in chapter [Solution] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Solution%2C-Ideas-and-Strategy). Some further insight is provided in the [Building Block View] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Building-Block-View) and the [Runtime View] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Runtime-View). 

When the MOGLiCC start script is started the subdirectory "lib/plugins" in the application root dir (where the start script is located) is searched for MOGLiCC plugins.

A MOGLiCC plugin is a jar-file with following attributes:
- it contains a "Mogli.properties" file in the root dir
- this properties file contains the key "starterclass"
- the value of this key conatains a fully qualified classname
- to this class, a java file within the jar file exists
- this class implements one of the following MOGLiCC interface

![Plugin Hierarchy](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/InterfaceHierarchy.png)
The MOGLiCC Plugin Hierarchy


---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
