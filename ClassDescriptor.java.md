The class descriptor in the meta model of the StandardModelProvider offers the following calls

java.lang.String **getSimpleName**()

_Return_: simple name of class read from model file

-

java.lang.String **getPackage**()

_Returns:_ package to which class belongs

-

java.lang.String **getFullyQualifiedName**()

_Returns:_ fully qualified of class read from model file (package + simple name)

-

java.util.List < AttributeDescriptor >  **getAttributeDescriptorList**()

_Returns:_ list of attribute descriptors that contain class definition details read from model file

-

In addition, the class descriptor implements the [[MetaInfoSupport]] interface.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-Placeholders-for-model-data)