[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)

---

Each generator plugin has its own type of result:

|generator plugin|result|
|----------------|------|
|VelocityModelBasedLineInserter|one or more lines within an existing file or a single new file|
|VelocityClassBasedFileMaker|one or more complete new files|
|VelocityModelBasedTreeBuilder|a directory of subdirectories and files|
 
Common for all generators is, that the generator’s result is written twice. First, in the output directory of the application root directory. This is the central location for all generation results created by a single application run. For each application start this output directory is cleaned, thus, it contains only newly generated results. Second, if defined, in the target directory defined in the artefact properties. 

There are two benefits in this procedure: 

1. For many different artefacts, the second generation results may be highly distributed in your file system. For a quick (over-)view, the application’s output directory is very convenient. 

2. The second generation result creates the code at the very location where you actually want to have it, where you work with it (e.g. your IDE workspace). However, you may not allow the MOGLiCC to overwrite already existing code in your workspace (by using the artefact property CreateNew=false). Anyway, you find the generation result in the application’s output directory. In this way, you are able to compare the preserved code in your workspace with the new one.

---

[Back to the User Guide overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/User-Guide)
