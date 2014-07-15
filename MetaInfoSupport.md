[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-Placeholders-for-model-data)

---

The class descriptor in the meta model of the StandardModelProvider offers the following calls:

-

java.lang.String **getMetaInfoValueFor**(java.lang.String metaInfoName)

_Returns:_ value for (first) MetaInfo element with metaInfoName

-

java.util.List<java.lang.String> **getAllMetaInfoValuesFor**(java.lang.String metaInfoName)

_Returns:_ list of values for MetaInfo elements with metaInfoName

-

java.util.List<MetaInfo> **getMetaInfoList**()

_Returns:_ list of MetaInfo elements of the current hierarchy level

-

java.util.List<MetaInfo> **getAllMetaInfos**()

_Returns:_ list of MetaInfo elements including those of containing hierarchy levels

-

boolean **doesHaveMetaInfo**(java.lang.String metaInfoName, java.lang.String value)

_Returns:_ true if the current MetaInfo list contains an element with metaInfoName and value

-

boolean **doesHaveAnyMetaInfosWithName**(java.lang.String metaInfoName)

_Returns:_ zrue if the current MetaInfo list contains at least one element with metaInfoName

-

java.lang.String **getCommaSeparatedListOfAllMetaInfoValuesFor**(java.lang.String metaInfoName) 

_Returns:_ String containing the comma separated list of values for MetaInfo elements with metaInfoName

_since_ v1.1.0

-

java.lang.String **isValueAvailable**(java.lang.String metaInfoValue) 

_Returns:_ false metaInfoValue represents “! Metainfo not found !”

_since_ v1.3.0 


---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Using-Placeholders-for-model-data)