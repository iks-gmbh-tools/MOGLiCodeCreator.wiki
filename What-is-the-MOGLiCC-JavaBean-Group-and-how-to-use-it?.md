[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

---

The 'MOGLiCC JavaBean Group' represents data of a **Live Demo** example to demonstrate the use of the MOGLi Code Creator and the possibilities it offers. Furthermore, it can be used as **Template Code Base** where snippets can be extracted for various purposes. Finally, you can actually use the existing templates as **default functionality** in order to generate JavaBean and their Builders, Validators and Factories.

The probably most typical example for code generation is to create simple data classes, in Java, JavaBeans. Therefore, MOGLiCC comes with a set of default templates for generating a number of artefacts that closely belong together: The MOGLiCC JavaBean Group. When MOGLiCC is run without 'input' directory in the defined workspace, the plugins extract their embedded 'Default Data' which is then used for code genereation. The MOGLiCC JavaBean Group represents this default data. The model provider extracts the MOGLiCC_Model which contains a domain model consisting of 5 classes:

![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/MOGLiCCJavaBeanGroupPictures/KlassendiagrammMOGLiCCLiveDemo.gif )

To this model, a number of templates exists to generate the following artefacts of the MOGLiCC JavaBean Group :

- [[JavaBean class]] (domain class supporting 'toString', 'equals' and 'hashcode'). If the Clonable interface is found in the class definition, the clone method is additionally generated. If the Serializable interface is found in the class definition, a SerialVersionUID is generated. 
- [[Builder class]] (for easy creation of JavaBean instances with example data, supports 'with'-methode and 'withClone'-methods, follows the [Builder Pattern](http://en.wikipedia.org/wiki/Builder_pattern))
- [[Validator class]] (to check a JavaBean instance for valid data contains the most typical validation types: check for valid/invalid chars, mandatory checks, MaxLength and MinLength validations)
- [[Factory class]] (to create JavaBean instances fully initiated with test data - those data can be read from Excel files, [[supported data types]])
- For each of the artefacts mentioned above a corresponding JUnit test class (to demonstrate that all of the generated code is runnable and works without errors - test coverage around 80%).

After starting the MOGLiCC application you find the generated artefacts both in “\<workspaceDir\>/output/VelocityClassBasedFileMaker” and in the newly created eclipse project "\<application root dir\>/MOGLiCC_JavaBeanProject". This new project is ready to be imported into your Eclipse IDE. The JUnit test are ready to be executed.

If you want to have these artefacts for your own Domain model, you only have to write your own model. For that purpose, just adapt the default model file '\<application root dir\>/input/StandardModelProvider/MOGLiCC_JavaBeanModel.txt” which describes a few arbitrary objects just for illustration purpose. 

To assure maintainablity, the template code of the MOGLiCC JavaBean Group is subdiveded into several subtemplates. If you wish to study the Velocity Template Language (VTL), the templates of the MOGLiCC JavaBean Group provide a lot of snippets to learn from. Generally, you find the VTL refererence guide here: http://velocity.apache.org/engine/devel/vtl-reference-guide.html.

---

For more information see:

[Creating a file folder](https://github.com/iks-github/MOGLiCodeCreator/wiki/Hello%20World%20TreeBuilder%20Example)

[Examples](https://github.com/iks-github/MOGLiCodeCreator/wiki/Hello-World-Simple-Example)

[Using the ExcelStandardModelProvider](https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-the-ExcelStandardModelProvider)

---

[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)
