Doing the followings steps yourself gives a first feeling about working with MOGLiCC:

### Preparation: The first lines of generated SQL commands
1 - Dowlnload latest [release](https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/releasedBuilds) and unzip it.

2 - Execute the start script (this will make MOGLiCC to extract the embedded default data and to process these data).

3 - Move to the subdirectory ./input/StandardModelProvider, delete all files, and create a the new file SQLModelfile.txt with following content:
```
model InsertSQL
   class REMITTER
```

4 - Execute the start script and open ./report/generation.report to see that for all three generators the same message is reported: "No model matching input artefact found. Nothing to do."

5 - Move to the subdirectories ./input/VelocityClassBasedFileMaker, ./input/VelocityModelBasedLineInserter and ./input/VelocityModelBasedTreeBuilder and delete all subdirectories. Finally, create the file ./input/VelocityModelBasedLineInserter/InsertSQL/Main.tpl with following content:
```
@TargetDir <applicationRootDir>
@TargetFileName insert.sql
@NameOfValidModel InsertSQL

#set( $classDescriptorList = $model.getClassDescriptorList() )
#foreach( $classDescriptor in $classDescriptorList )
    INSERT INTO $classDescriptor.name (id,name) VALUES ('id1','Peter Pepper');
#end
```
The first three lines represent the template header with meta information. The second four lines represent the template body. The three lines starting with the number sign are Velocity instructions, that iterate over all classes of the model.

6 - Execute the start script and you will find the file insert.sql next to the start script. The sql file contains:
```
INSERT INTO REMITTER (id,name) VALUES ('id1','Peter Pepper');
```
7 - Now add a second class ORDER to your model file and restart MOGLiCC. This appears to create the same result. But why? - Wait, what's wrong? - Well, have a look into the generation report (see step 4) and see: "insert.sql did already exist and was NOT overwritten in 'applicationRootDir'". Ah ok, we have to allow MOGLiCC to overwrite the result file.

8 - Add the following line to your template header:
```
@CreateNew true
```
Restart MOGLiCC and you see two insert commands in the target file. Now, the preparation is finished and the basic setup of MOGLiCC is done. Let's see how to create a realistic use case.

### B) Using attributes and metaInfos: Adding SQL table data

The goal of this section is to replace the hard coded column names and the values within the insert commands by model data. A first guess to do so could be to use metainfo elements in the following way:
```
class REMITTER
    metainfo ID 123
    metainfo NAME Peter Pepper
```
The problem with this solution is that to a metainfo element no further information can be attached. Later on we will have to provide information about the field type (alphanummeric or number). Therefore we do not choose this way and follow another one...

1 - Add attributes to your classes as shown in the following lines:
```
model InsertSQL
	class REMITTER
	    attribute ID
	    attribute NAME
	class ORDER
	    attribute ORDERNUMBER
	    attribute REMITTERID
```
2 - Now, the attribute information must be used in the template file. Place within the foreach-classDescriptor-loop of your Main.tpl file the following lines:
```
#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
	
#foreach ($attributeDescriptor in $attributeDescriptorList)
	
	$attributeDescriptor.name
		
#end
```
3 - Restart MOGLiCC and see how attribute names are written in the result file. Now modify the last modification to
```
#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
#set( $commaSeparatedListOfAttributes = "" )
	
#foreach ($attributeDescriptor in $attributeDescriptorList)
	
    #set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $attributeDescriptor.name + ", ")
		
#end

$commaSeparatedListOfAttributes
```
4 - Restart MOGLiCC and view the comma separated attribute list in your result file. Before using it in the insert statement, we have to cut last comma:
```
#foreach( $classDescriptor in $classDescriptorList )

	#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
	#set( $commaSeparatedListOfAttributes = "" )
	
	#foreach ($attributeDescriptor in $attributeDescriptorList)
	
	    #set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $attributeDescriptor.name + ", ")
		
	#end

	#set( $numberOfChars = $commaSeparatedListOfAttributes.length() )
	#set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes.substring(0, $numberOfChars - 2) )
	INSERT INTO $classDescriptor.name ($commaSeparatedListOfAttributes) VALUES ('id1','Peter Pepper');

#end
```
5 - Having restarted MOGLiCC you face an error. Next to the start script you see an error.report file. It says: "
Problem for plugin 'VelocityModelBasedLineInserter': UNEXPECTED PROBLEM: ParseErrorException: Lexical error,   Encountered: " " (32), after : "-" at Main.tpl[line 20, column 110]". The information line 20 and column 110 points to a location where the last instruction was "$numberOfChars - 2". The parentheses look good, so this instruction is highly suspicious. Let's try a modification in following lines:
```
#set( $numberOfChars = $commaSeparatedListOfAttributes.length() - 2 )
#set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes.substring(0, $numberOfChars) )
```
This solves the problem and the attribute names are used in the insert statement.

6 - Now we can introduce the sql table values in the model file like this:
```
model InsertSQL
	class REMITTER
	    attribute ID
		  metainfo sqlValue 123
	    attribute NAME
		  metainfo sqlValue Peter Pepper
	class ORDER
	    attribute ORDERNUMBER
		  metainfo sqlValue 667788
	    attribute REMITTERID
		  metainfo sqlValue 123
```
7 - Correspondingly we have to adapt the template file to use this information. The following lines show the complete content of Main.tpl file necessary to attain the goal of this section:
```
@TargetDir <applicationRootDir>
@TargetFileName insert.sql
@NameOfValidModel InsertSQL
@CreateNew true

#set( $classDescriptorList = $model.getClassDescriptorList() )

#foreach( $classDescriptor in $classDescriptorList )

	#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
	#set( $commaSeparatedListOfAttributes = "" )
	#set( $commaSeparatedListOfTableValues = "" )
	
	#foreach ($attributeDescriptor in $attributeDescriptorList)
	
	    #set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $attributeDescriptor.name + ", ")
		
		#set( $tableValue = $attributeDescriptor.getMetaInfoValueFor("tableValue") )
		#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + $tableValue + ", ")
		
	#end

	#set( $numberOfChars = $commaSeparatedListOfAttributes.length() - 2 )
	#set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes.substring(0, $numberOfChars) )
	
	#set( $numberOfChars = $commaSeparatedListOfTableValues.length() - 2 )
	#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues.substring(0, $numberOfChars) )
	
	INSERT INTO $classDescriptor.name ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);

#end
```
8 - Well, the metainfo values are now used in the sql statement, however, there are two problems. Firstly, the metainfo element "tableValue" used in the modelfile was not found in the model data. Let's have a look there and see why. Oh man, we another term there: "sqlValue". Secondly, only the first name of our remitter name reached the result file. Ok, now let's fix these problems in the model data:
```
model InsertSQL
	class REMITTER
	    attribute ID
		  metainfo tableValue 123
	    attribute NAME
		  metainfo tableValue "Peter Pepper"
	class ORDER
	    attribute ORDERNUMBER
		  metainfo tableValue 667788
	    attribute REMITTERID
		  metainfo tableValue 123
```
Restart MOGLiCC and view the result file. Done! Section goal attained. :-)