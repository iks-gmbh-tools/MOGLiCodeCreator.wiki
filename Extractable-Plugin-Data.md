[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

There are two types of extractable plugin data: help files and default input data (see [The-Plugin-Concept] (https://github.com/iks-github/MOGLiCodeCreator/wiki/The-Plugin-Concept)).

To implement these features the corresponding methods of the MOGLiCC interface [MOGLiPlugin] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/interfaces/src/main/java/com/iksgmbh/moglicc/plugin/MOGLiPlugin.java) must be implemented (**unpackDefaultInputData()** and **unpackPluginHelpFiles()**). For this purpose, the helper class [PluginDataUnpacker] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/common/src/main/java/com/iksgmbh/moglicc/generator/utils/helper/PluginDataUnpacker.java) exists. To use this helper, a [PluginPackedData] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/common/src/main/java/com/iksgmbh/moglicc/generator/utils/helper/PluginPackedData.java) object must be created and the necessary resource files must be added to it.

It is good MOGLiCC practise that the resources to unpack are located in the project directory under 'src/main/resources/defaultInputData' and 'src/main/resources/helpData'. Note, that path and name of any file extracted by any MOGLiCC component must unique. Otherwise wrong files are likely to be extracted. Files such as 'generator.properties' that are not unique by its name must differ in their directory, e.g. 'src/main/resources/defaultInputData/VelocityModelBasedLineInserter/generator.properties'.

For plugins that read data from an input file, it is good practise to set default input data in order to demonstrate how the plugin is supposed to be fed.

---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)