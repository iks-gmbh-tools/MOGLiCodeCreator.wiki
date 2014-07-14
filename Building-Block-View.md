[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

---

The MOGLiCC application consists of loosely coupled subsystems (see [Solutions Ideas and Strategy] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Solution%2C-Ideas-and-Strategy)). The most important ones are those:


![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/BuildingBlockViewLevel1.png)

**core:** Represents a container for MOGLiCC plugins. The container finds, loads and provides the plugins with an InfrastructureService (holding runtime information).

**plugins:** Components that are loosely coupled, do not know each other during compile time and interact only during runtime.

Technically, all of these components are independent (their jars do not reference each other). However, there are dependencies defined by the business logic (e.g. the model must be provided before running the velocity engine). These non-technical dependencies are illustrated by the black dashed arrows. The blue arrows do also not represent technical dependencies - the plugins are instantiated via reflection. For more information about the dependency management see  [Das fachlich offene Dependency management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf) und [Wohin mit den Utilities](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf).

See also the [Runtime View] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Runtime-View).

---

The MOGLiCC core (the plugin container) consists of the following classes:

![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/BuildingBlockViewLevel2.PNG)

**MogliCodeGenerator:** Starts the MOGLiCC application.

**MetaDataLoader:** Searches in the subdirectory 'lib/plugins' for jars, that represents MOGLiCC plugins and reads its meta data (most important the plugin starter class that is named in the Mogli.properties within the jar file of the plugin).

**PluginLoader:** Instantiates the plugin data class of all plugins via reflection.

**PluginExecuter:** Triggers each plugin in a defined order to do its job.

**DependencyResolver:** Proofs that plugin A that is needed by plugin B is basically known (by its MetaData) and secondly loaded before plugin B.

**MOGLiInfrastructure:** Provides runtime information for a plugin to do its job, e.g. a plugin can retrieve an instance of another plugin needed for its job.

---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)