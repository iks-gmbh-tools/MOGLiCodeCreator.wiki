[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

For plugins that read data from an input file, it is best practise to set default input data in order to demonstrate how the plugin is supposed to be fed.

________________

All the plugins share the same input and output mechanism.

### Input

All data read from the plugins, e.g. templates, property files, model files...) is located in the input directory of the current [workspace] (). For each plugin that need input, a subdirectory exists named as the corresponding plugin. This subdirectory is known and accessible to the plugin during runtime.

Each generator plugin scans its input subdirectory and interprets each folder found there as an input artefact. To avoid this, the folder can be configured to be ignored in the plugin's property file (see ...). For each input artefact a main template must exist. 

A main template is detected by... It contains the artefact properties with metadata about the code to create, e.g. path and name of the target file. A main template can reference subtemplate which can reference other subtemplates and so on. It is good practise to separate blocks of code into different subtemplates in order to increase the understandibility and the maintainability.

Templates contain "target code", "metacode" and placeholders that are replaced by model data during code generation. Target code is code, that enters the target file. Metacode is code executed during code generation. Since MOGLiCC uses [Velocity] () as generation engine, the metacode must follow the [Velocity Template Language (VTL)] (). 


### Output

All code created by the generator plugins is written into the output directory of the current [workspace] (). For each generator plugin a subdirectory exists named as the corresponding generator. If a target is explicitely defined in the properties of the input artefact (see above),  the generated code is additionally written there (e.g. the workspace of your project where the generation result is needed).

Logs and reports are not written to the output directory, but to separate directories (see [Logging and Reporting] ()).


---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
