The concept of class based and model based plugins may appear difficult. The template of an input artefact of a model based generator is merged with the whole model that results into one output artefact. This is useful e.g. for generating a configuration file that contains for each class in the model some lines with configuration instructions (e.g. a hibernate configuration). In short:

**Model Based means:** Template + Model definition = one target file. 

Instead, the template of an input artefact of a class based generator is not merged with the whole model but with each class within the model. For 10 classes in the model this results in 10 output artefacts for each input artefact. This is useful e.g. for generating java beans for a group of classes. In short: 

**Class Based means:** Template + Class definitions = many target files.

---

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)