A model is defined by its model file. Model files are located in the plugin specific input directories of the StandardModelProvider. If only one file is found there, it is selected automatically. Otherwise, the model file must be defined in the model properties file. This file can be used to manage several models in the same workspace. For more information about model file configuration read the default model properties file. 

The whole idea of the meta model of the StandardModelProvider is, that there are **three hierarchy levels: model, class and attribute**. The only concrete data for each element in each level is only “name”, i.e. for the model and each class in this model and each attribute in all of the classes you only define a name. All other information is defined by MetaInfo elements. **MetaInfos** can be defined for the model, a class or a single attribute. From the template file, these MetaInfos are addressable. Hence, model file and template must match very well to have reasonable output.

The best way to understand the meta model is to have a look at the default model file “MOGLiCC_JavaBeanModel.txt”. It contains both a short description of the meta model and an example, the MOGLiCC_JavaBeanModel, how the meta model is used. If this file has been deleted in your current workspace, define a new workspace in the application property file and execute MOGLiCC again. Having done so, the “MOGLiCC_JavaBeanModel.txt” file will be available in the created input subdirectory.

The model data of the StandardModelProvider can be enriched by Excel data read by the [ExcelStandardModelProvider](https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-the-ExcelStandardModelProvider). Using this model provider extension, you are able to administer large amounts of data in Excel and directly using it in MOGLiCC.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)