---

1. As a free open-source templating engine which is well established and was well known from a previous project, apache velocity (see [http://velocity.apache.org/engine/](http://velocity.apache.org/engine/)) has been chosen for MOGLiCC.

2. To realize a most simple tool, other tools and frameworks should be avoided.

3. To realize a flexible tool open for extension, the dependency handling described in [Das fachlich offene Dependency management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf) und [Wohin mit enUtilities](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf) is to be applied.

4. For an intuitive usage the application must support processing plain text files (with UTF-8 default encoding). Text files content are supposed to have a most simple and understandable content.

5. The application must support Reverse Engineering (repeated code generations on the same model and template basis result in identical results).

6. Java (version 1.6 or higher) is to be used for implementation and maven3 for building the releases.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)