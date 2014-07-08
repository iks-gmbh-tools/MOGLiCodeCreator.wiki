[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

There are two types of extractable plugin data: help files and default input data (see [The-Plugin-Concept] (https://github.com/iks-github/MOGLiCodeCreator/wiki/The-Plugin-Concept)).

To implement these features the corresponding methods of the MOGLiCC interface [MOGLiPlugin] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/interfaces/src/main/java/com/iksgmbh/moglicc/plugin/MOGLiPlugin.java) must be implemented (**unpackDefaultInputData()** and **unpackPluginHelpFiles()**). For this purpose, the helper class [PluginDataUnpacker] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/common/src/main/java/com/iksgmbh/moglicc/generator/utils/helper/PluginDataUnpacker.java) exists. To use this helper, a PluginPackedData object must be created and the necessary resource files must be added to it.

---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)