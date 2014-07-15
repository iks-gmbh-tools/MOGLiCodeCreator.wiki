Artefacts of a specific generator have to be defined in its specific form. It is common for all generators, that artefact properties must be defined. For the VelocityClassBasedFileMaker and the VelocityModelBasedLineInserter this is done in the header of the main template file. For the VelocityModelBasedTreeBuilder this is done in the artefact properties file. These properties define all necessary artefact metadata such as the generation target directory.


||**Artefact defined in**|**Artefact consists of**|**Artefact properties defined in**|
|VelocityModelBasedLineInserter|subdir of the plugin’s input folder|Number of template files|Header of one or more main templates|
|VelocityClassBasedFileMaker|subdir of the plugin’s input folder|Number of template files|Header of the main template|
|VelocityModelBasedTreeBuilder||subdir of the plugin’s input folder|Artefact properties file and a file structure|Artefact properties file|
 


---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)