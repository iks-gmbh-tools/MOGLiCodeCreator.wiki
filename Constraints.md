[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

---

1. As a free open-source templating engine which is well established and was well known from a previous project, apache velocity (see [http://velocity.apache.org/engine/](http://velocity.apache.org/engine/)) has been chosen for MOGLiCC.

2. To realize a most simple tool, other tools and frameworks are avoided.

3. To realize a flexible tool open for extension, the dependency handling described in [Das fachlich offene Dependency management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf) und [Wohin mit den Utilities](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf) is applied.

4. For an intuitive usage the application processes only plain text files (with UTF-8 default encoding). Content structure of the text files are supposed to be of most simple and understandable nature.

5. The application supports Reverse Engineering (repeated code generations on the same model and template basis result in identical results).

6. Java (version 1.6 or higher) is to be used for implementation and maven3 for building the releases. See also decision 5 in [Design Decisions] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Design-Decisions).

---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)