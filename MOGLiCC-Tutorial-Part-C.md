### C) Applying the ClassBasedFileMaker: Separating class specific output

Let's assume that the requirement exists, that not only one big sql statement is needed but that in addition the insert statements for all tables must be bundled into a class specific file. To realize this feature two very different alternatives exist. First, to use only ModelBasedFileInserter, second, to use a combination of the ModelBasedFileInserter and the ClassBasedFileMaker. To demonstrate the ClassBasedFileMaker, the second way is followed in the tutorial part.

**1** - The very first thing to do now is to create a new template file for the ClassBasedFileMaker. For this purpose create the file <applicationRootDir>/input/VelocityClassBasedFileMaker/InsertSQL/Main.tpl with the following content:
```
@TargetFileName $classDescriptor.name.sql
@NameOfValidModel InsertSQL
@CreateNew true

#set( $tableName = $classDescriptor.getMetaInfoValueFor("tableName") )
INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
```

**2** - After executing MOGLiCC, several observations are worth to make. Firstly, the generation report tells that the FileMaker plugin has been active. Unfortunately, the file name is faulty. Secondly, since no property @targetDir is provided in the template header, the generation result is only present in the plugin's output directory <applicationRootDir>/input/VelocityClassBasedFileMaker/InsertSQL. Thirdly, the content of the generated file contains only one line and obviously the used Velicity variables could not be replaced.
What we now do is, that we correct the value of the @TargetFileName property. Velocity has to syntax alternatives for using a variable:
```
# this alternative is more readable, but requires a space or linebreak behind it
$firstSyntaxForCallingAVelocityVariable    

# this alternative is less readable, but appropriate to embed its use into a sequence of chars
${secondSyntaxForCallingAVelocityVariable}
```
To get along in our situation we apply the second alternative:
```
@TargetFileName ${classDescriptor.name}.sql
```

**3** - After rerunning MOGLiCC, for each class in the model file a sql file has been generated:
```
InsertStatment.1.sql
InsertStatment.2.sql
InsertStatment.3.sql
InsertStatment.4.sql
InsertStatment.5.sql
```
When we consider to replace the file names

[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-D)