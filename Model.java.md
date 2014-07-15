The model in the meta model of the StandardModelProvider offers the following calls

	
String **getName**();

_Return:_ Name of model

-

int **getSize**()

_Return:_ number of classes

-

List < ClassDescriptor > **getClassDescriptorList**()

_Return:_ list of all class descriptors

-

ClassDescriptor **getClassDescriptor**(String classname);	

	
_Return:_ class descriptors with the corresponding name

-

In addition, the model implements the [[MetaInfoSupport]] interface.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-Placeholders-for-model-data)