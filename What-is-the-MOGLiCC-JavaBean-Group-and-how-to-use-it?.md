[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

---

The probably most typical example for code generation is to create simple data classes, in Java, JavaBeans. Therefore, MOGLiCC comes with a set of default templates for generating a number of artefacts that closely belong together: The MOGLiCC JavaBean Group. This group of artefacts consists of 

- JavaBean class (including methods 'equals' and 'hashcode')
- builder class (for easy creation of JavaBean instances with example data - follows the [Builder Pattern](http://en.wikipedia.org/wiki/Builder_pattern - supports 'with'-methode and 'withClone'-methods)
- validator class (to check a JavaBean instance for valid data contains the most typical validation types: check for valid/invalid chars, mandatory, MaxLength and MinLength)
- factory classes (to generate JavaBean instances fully initiated with test data - those data can be read from Excel files)
- JUnit test classes to demonstrate that all of the generated code is runnable and works without errors (test coverage ca. 80%).

Because these JavaBean Group artefacts need to be created for each class within the model, the templates are default input files of the VelocityClassBasedFileMaker plugin. If you do not like defining your own model, you can use the default model file “MOGLiCC_JavaBeanModel.txt” which describes a few arbitrary objects just for illustration purpose. After starting the MOGLiCC application you find the generated artefacts both in “<workspaceDir>/output/ VelocityClassBasedFileMaker” and in the newly created eclipse project "<application root dir>/MOGLiCC_JavaBeanProject". This new project is ready to imported into your Eclipse IDE. The JUnit test are ready to be executed.

The most complex class is the JavaBean. It is by default created with the following methods: toString, hashcode, equals and compare. If the Clonable interface is found in the class definition, the clone method is additionally generated. If the Serializable interface is found in the class definition, a SerialVersionUID is generated. To assure maintainablity the JavaBean main template uses a large number of subtemplates. Some of them even use further subtemplates. If you wish to study the Velocity Template Language (VTL), the templates of the MOGLiCC JavaBean Group provide a lot of snippets to learn from. Generally, you find the VTL refererence guide here: http://velocity.apache.org/engine/devel/vtl-reference-guide.html.

---

[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)
