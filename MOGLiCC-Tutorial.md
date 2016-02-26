Doing the followings steps yourself will give some guidance when developing a first feeling about MOGLiCC:

# A) Preparation
1. Dowlnload latest [release](https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/releasedBuilds) and unzip it.
2. Execute the start script (this will make MOGLiCC to extract the embedded default data and to process these data).
3. Move to the subdirectory ./input/StandardModelProvider, delete all files, and create a the new file SQLModelfile.txt with following content:
```
model InsertSQL
   class REMITTER
```
4. Execute the start script and open ./report/generation.report to see that for all three generators the same message is reported: "No model matching input artefact found. Nothing to do."

5. Move to the subdirectories ./input/VelocityClassBasedFileMaker, ./input/VelocityModelBasedLineInserter and ./input/VelocityModelBasedTreeBuilder and delete all fisubdirectories. Finally, create the file ./input/VelocityModelBasedLineInserter/InsertSQL/Main.tpl with following content:
```
@TargetDir <applicationRootDir>
@TargetFileName insert.sql
@NameOfValidModel InsertSQL

#set( $classDescriptorList = $model.getClassDescriptorList() )
#foreach( $classDescriptor in $classDescriptorList )
    INSERT INTO $classDescriptor.name (column1,column2,column3) VALUES (value1,value2,value3);
#end
```
The first three lines represent the template header with meta information. The second four lines represent the template body. The three lines starting with the number sign are Velocity instructions, that iterate over all classes of the model.

