---

The MOGLiCC application consists of its core module (representing a plugin container) and a number of loosely coupled subsystems (the MOGLiCC-plugins):


![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/BuildingBlockView.png)

Technically, all of these components are independent (their jars do not reference each other). However, there are dependencies defined by the business logic (e.g. the model must be provided before running the velocity engine). These non-technical dependencies are illustrated by the black dashed arrows. The blue arrows do also not represent technical dependencies - the plugins are instantiated via reflection. For more information about the dependency management see 

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)