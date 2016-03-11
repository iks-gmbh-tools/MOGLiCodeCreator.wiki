### D) Clean Coding for both template and generation code: using subtemplates and white space

Currently, we have three _Main.tpl_ files which do all contain code that is very similar. From the Clean Code point of view we violated the DRY principle: Don't repeat yourself. We did so by copying template code. Now let's see how we can get clean. But was does clean mean? Well, see [Clean Coding Cosmos](http://clean-coding-cosmos.de/en/der-entwicklerkosmos/cleancoding1). In short: Clean Code means code that is simple to understand, quick to change and easy to test. Or even shorter: clean means efficient. By avoiding template code duplication we will achieve more efficiency and also by formatting SQL statements (which can be very long and ugly to read) in a human friendly way. The latter is achieved by setting white space in the right places. This is bit tricky, since Velocity simply cuts all white space.

**1** - At first, we will extract code from the _VelocityClassBasedFileMaker/BundledSQL/Main.tpl_ which we like to share with other templates. Create file _VelocityClassBasedFileMaker/BundledSQL/ buildCommaSeparatedAttributeAndValueList.tpl_ with the following content:
```
#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
#set( $commaSeparatedListOfAttributes = "" )
#set( $commaSeparatedListOfTableValues = "" )
	
#foreach ($attributeDescriptor in $attributeDescriptorList)
	
    #set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $attributeDescriptor.name + ", ")
		
	#set( $tableValue = $attributeDescriptor.getMetaInfoValueFor("tableValue") )
	#set( $fieldType = $attributeDescriptor.getMetaInfoValueFor("fieldType") )
		
	#if( $fieldType.equals("alphanumeric") )
		
		#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + "'" + $tableValue + "', ")
			
	#elseif( $fieldType.equals("number") )
		
		#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + $tableValue + ", ")
		
	#else
		
		Unkown fieldtype ($fieldType) used for attribute $attributeDescriptor.name of class $classDescriptor.name !
			
	#end
		
#end

#set( $numberOfChars = $commaSeparatedListOfAttributes.length() - 2 )
#if( $numberOfChars > 0)
	#set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes.substring(0, $numberOfChars) )
#end

#set( $numberOfChars = $commaSeparatedListOfTableValues.length() - 2 )
#if( $numberOfChars > 0)
	#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues.substring(0, $numberOfChars) )
#end
```
Then, replace these lines in the _VelocityClassBasedFileMaker/BundledSQL/Main.tpl_ file by
```
#parse("buildCommaSeparatedAttributeAndValueList.tpl")
```
Delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was ok.

**2** - This subtemplate should also be used in _VelocityClassBasedFileMaker\InsertSQL\Main.tpl_. For this purpose we have to move the subtemplate to where it is accessible for both main templates. Create the folder _input\VelocityClassBasedFileMaker\commonSubTemplates_. If you like to start MOGLiCC now, you will get an error report, that no main template is found in _commonSubTemplates_. MOGLiCC interprets this folder as input artefact and we have to configure the FileMaker that this is not the case. Do so by assuring that _input\VelocityClassBasedFileMaker\ generator.properties_ contains the following line (case sensitive!):
```
commonSubTemplates=ignore
```
Move _buildCommaSeparatedAttributeAndValueList.tpl_ into the new folder and replace the dublicated code in _BundledSQL/Main.tpl_ by:
```
#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")
```
Again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was again ok.

**3** - Now the subtemplate is accessible also for all FileMaker main templates. Change the body of _VelocityClassBasedFileMaker\InsertSQL\Main.tpl_ to:
```
#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")

#set( $tableName = $classDescriptor.getMetaInfoValueFor("tableName") )
INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
```
Once again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was once again ok.

**4** - The subtemplate should also be used in _VelocityModelBasedLineInserter\InsertSQL\Main.tpl_. For this purpose we have to move the directory _commonSubTemplates_ one folder up. There (in the input directory), it is accessible for all three main templates. Note, that the reference of the subtemplate remains unchanged, because both the input directory itself and all containing plugin subdirs are known to the Velocity Engine. Now, the subtemplate can be introduced to the third main template, by replacing the same dublicated code. _VelocityModelBasedLineInserter\InsertSQL\Main.tpl_ should look like that:
```
#set( $resultFileName = $model.getMetaInfoValueFor("resultFileName") )

@TargetDir <applicationRootDir>/InsertSQL
@TargetFileName $resultFileName
@NameOfValidModel InsertSQL
@CreateNew true

#set( $classDescriptorList = $model.getClassDescriptorList() )

#foreach( $classDescriptor in $classDescriptorList )

	#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")
	
	#set( $tableName = $classDescriptor.getMetaInfoValueFor("tableName") )
	#set( $classType = $classDescriptor.getMetaInfoValueFor("classType") )
	
	#if( $classType.equals("insert") )
		INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
	#end

#end
```
Another time, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was (another time) ok.

**5** - Template is code is hard to read. To increase the maintainablity, you should keep templates simple. We will now extract a subtask from our subtemplate into a "subsubtemplate". We extract the following lines into a new file called _addToTableValuesList.tpl_ in the same directory _input/commonSubTemplates_:
```
#set( $tableValue = $attributeDescriptor.getMetaInfoValueFor("tableValue") )
#set( $fieldType = $attributeDescriptor.getMetaInfoValueFor("fieldType") )
		
#if( $fieldType.equals("alphanumeric") )
		
	#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + "'" + $tableValue + "', ")
			
#elseif( $fieldType.equals("number") )
		
	#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + $tableValue + ", ")
		
#else
		
	Unkown fieldtype ($fieldType) used for attribute $attributeDescriptor.name of class $classDescriptor.name !
			
#end
```
In the file _buildCommaSeparatedAttributeAndValueList.tpl_ we replace these lines by:
```
#parse("addToTableValuesList.tpl")
```
It starts to get boring, but delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was ok.

**6** - You have propably seen, that using subtemplates has two beneficial effects: 1. it does help to make the template code easier to understand (although this needs some experience - doing it wrong makes it worse), 2. reusing template code allows to do changes much effectively because the DRY principle is not violated. For a bigger example how to use subtemplates see the [subtemplates of the MOGLiCC JavaBeans](https://github.com/iks-github/MOGLiCodeCreator/tree/master/filemaker.classbased.velocity/src/main/resources/defaultInputData).

**7** - Let's focus on the readability of the generated SQL files.


[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-E)