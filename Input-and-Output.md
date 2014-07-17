[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)

---

All the plugins share the same input and output mechanism.

### Input

All data read from the plugins (e.g. templates, property files, model files...) are located in the input directory of the current workspace (see application.properties in [Property Files] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Property-Files)). For each plugin that need input, a subdirectory exists named as the corresponding plugin. This subdirectory is known and accessible to the plugin during runtime.

Each generator plugin scans its input subdirectory and interprets each folder found there as an input artefact. To avoid this, a folder can be configured to be ignored in the plugin's property file (see generator.properties in [Property Files] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Property-Files)). For each input artefact, a main template must exist. 

A main template is detected by containing 'Main' in its file name. It contains the artefact properties (metadata about the code to create, e.g. path and name of the target file). A main template can reference subtemplates which can reference other subtemplates and so on. It is good practise to separate blocks of code into different subtemplates in order to increase understandibility and maintainability of the templates.

Templates contain "target code", "metacode" and placeholders. **Target code** is code, that enters the target file. **Metacode** is code executed during code generation. Since MOGLiCC uses [Velocity] () as generation engine, the metacode must follow the [Velocity Template Language (VTL)] (). **Placeholders** are replaced by model data during code generation. This replacement is not a VTL feature, but a MOGLiCC feature. Even the artefact properties in the main template (see above) may contain placeholders that are replaced by model data.

### Output

All code created by the generator plugins is written into the output directory of the current workspace (see application.properties in [Property Files] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Property-Files)). For each generator plugin a subdirectory exists named as the corresponding generator. If a target is explicitely defined in the properties of the input artefact (see above),  the generated code is additionally written there (e.g. the workspace of your project where the generation result is needed).

Logs and reports are not written to the output directory. Instead, separate directories exist for this purpose (see [Logging and Reporting] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Logging-and-Reporting)).

Finally, a file 'ModelStatistics.txt' is created by the StandardModelProvider. Correspondingly this file is located in the output subdirectory of this plugin. For more information see [MetaInfo Validation] (https://github.com/iks-github/MOGLiCodeCreator/wiki/MetaInfo-Validation).

---

[Back to the overview of Concepts] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Concepts)
