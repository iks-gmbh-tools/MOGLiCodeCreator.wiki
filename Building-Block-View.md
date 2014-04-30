---

The MOGLiCC application consists of its core module (representing a plugin container) and a number of loosely coupled subsystems (the MOGLiCC-plugins):


![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/BuildingBlockView.png)

Technically, all of these components are independent (their jars do not reference each other). However, there are dependencies defined by the business logic (e.g. the model must be provided before running the velocity engine). These non-technical dependencies are illustrated by the black dashed arrows. The blue arrows do also not represent technical dependencies - the plugins are instantiated via reflection. For more information about the dependency management see  [Das fachlich offene Dependency management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf) und [Wohin mit den Utilities](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf).

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)