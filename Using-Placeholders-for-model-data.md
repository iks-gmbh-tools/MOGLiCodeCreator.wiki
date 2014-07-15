The StandardModelProvider implements the MOGLiCC MetaModel that consists of the following three abstraction levels: 

|k|Abstraction Level|Implementation|Reference in template|
|---|---------------|--------------|-----------------------|
|1.|Model|[[Model.java]]|$model|
|2.|Class|[[ClassDescriptor.java]]|$classDescriptor|
|3.|Attribute|[[AttributeDescriptor.java]]|$attributeDescriptor|

Every element from each level is accessible from the templates. To each element of each level MetaInfo elements can be added in order to enrich information. Basically, MetaInfo elements consist of a key and a value. For an example see see the [model file of the MOGLiCC JavaBeanModel] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/provider.model.standard/src/main/resources/defaultInputData/MOGLiCC_JavaBeanModel.txt).

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-define-an-input-artefact%3F)