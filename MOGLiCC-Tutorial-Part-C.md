### C) Applying the ClassBasedFileMaker: Separating class specific output

Let's assume that the requirement exists, that not only one big sql statement is needed but that in addition the insert statements for all tables must be bundled into a class specific file. To realize this feature two very different alternatives exist. First, to use only ModelBasedFileInserter, second, to use a combination of the ModelBasedFileInserter and the ClassBasedFileMaker. To demonstrate the ClassBasedFileMaker, the second way is followed in the tutorial part.

**1** - The very first thing to do now is to create a new template file for the ClassBasedFileMaker. For this purpose create the file <applicationRootDir>/input/VelocityClassBasedFileMaker/InsertSQL/Main.tpl with the following content:
```
#set( $resultFileName = $model.getMetaInfoValueFor("resultFileName") )

@TargetFileName $resultFileName
@NameOfValidModel InsertSQL
@CreateNew true

#set( $classDescriptorList = $model.getClassDescriptorList() )

INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
```
Please note, that no targetDir is defined in the template header. This will cause the generation result only to be present in the plugin's output directory <applicationRootDir>/input/VelocityClassBasedFileMaker/InsertSQL!

[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-D)