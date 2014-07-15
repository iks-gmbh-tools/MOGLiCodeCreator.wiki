[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)

---

It is common for all generators, that each input artefact is named by the subdirectory containing its input data and that each input artefact needs artefact properties. However, the input artefacts of a specific generator have to be defined in its specific form:

||**Artefact consists of**|**Artefact properties defined in**|
|-----------|----|-----------|
|VelocityModelBasedLineInserter|Number of template files|Header of one or more main templates|
|VelocityClassBasedFileMaker|Number of template files|Header of the main template|
|VelocityModelBasedTreeBuilder|Artefact properties file and a file structure|Artefact properties file|
 
The VelocityClassBasedFileMaker and the VelocityModelBasedLineInserter accepts a single template file as main template. For more than one template file, the main template must have the syllable “Main” within its name. Other templates may serve as subtemplates used by the main template or by another subtemplate. 

Within a plugin’s input directory may exist subdirectories that do not represent artefacts, e.g. meta information of your version control system or a collection of subtemplates used for more than one artefact. For these subdirectories, you can tell the generator to ignore these for code generation (see [default generator properties file] (https://github.com/iks-github/MOGLiCodeCreator/blob/master/filemaker.classbased.velocity/src/main/resources/defaultInputData/VelocityClassBasedFileMaker/generator.properties)).

Artefact properties represent meta onformation about the code to create. Each artefact property starts with the annotation symbol ‘@’. The header of template files contains a list of such artefact properties, e.g. name of file to create or to insert in and where to insert within the target file. The body of a template file contains the actual generation content. Both header and body of the template file are merged with model data. This means, placeholders will be replaced by model data both in the header and the body. However, the header does not contribute to the generated content (body) and controls only what the plugin does with the generated content.

The artefact attributes “FileName” and “TargetDir” determine the target file. If the target file exists, the attribute ‘CreateNew’ controls whether the existing file is overwritten or not. If the target file does not exist, the inserter plugin will generate an error, the generator plugin will simply not create a target file. In any case, however, both plugins write the generated content into their plugin specific output dir. But after the next application start, this output will be deleted.

The behaviour of [Velocity Template Language (VTL)] (http://velocity.apache.org/engine/devel/vtl-reference-guide.html) concerning white space is quarrelsome, intensively discussed and strict: leading white space and empty lines are simply removed. This is troublesome for formatting purpose. To increase the easeness of creating well formatted content, the MOGLiCC generators apply a little parser after merging model and templates. This MOGLiCC specific parser removes leading apostrophes <’> from each line of the generated content. An apostrophe prevents Velocity from removing the whitespace that follows it. With this parser it is possible to write both well formatted templates and well formatted generation result. Use white space before an apostrophe to format only a template line. Use white space after an apostrophe to format both the template line and the corresponding line of the generation result.

When writing MOGLiCC template files or artefact properties files, following functionalities are available:

- [Velocity Template Language (VTL)] (http://velocity.apache.org/engine/devel/vtl-reference-guide.html) 
- [[Using MOGLiCC template utilities]]
- [[Using Placeholders for model data]]

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)