A model is defined by its model file. Model files are located in the plugin specific input directories of the StandardModelProvider. If only one file is found there, it is selected automatically. Otherwise, the model file must be defined in the model properties file. It can be used to manage more than one model file in one workspace. For more information about model file configuration read the default model properties file. 

The whole idea of the metamodel of the StandardModelProvider is, that there are **three hierarchy levels: model, class and attribute**. The only concrete data for each element in each level is only “name”, i.e. for the model and each class in this model and each attribute in all of the classes you only define a name. All other information is defined by MetaInfo elements. **MetaInfos** can be defined for the model, a class or a single attribute. From the template file, these MetaInfos are addressable. Hence, model file and template must match very well to have reasonable output.

The best way to understand this model is to have a look at the default model file “MOGLiCC_JavaBeanModel.txt”. It contains both a description of the model definition DSL and an example, the MOGLiCC_JavaBeanModel, how the model DSL is used. If this file has been deleted in your current workspace, define a new workspace in the application property file. Having executed the application with the new workspace, the “MOGLiCC_JavaBeanModel.txt” file will be available there again.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)