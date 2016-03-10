### D) Clean Coding for both template and generation code: using subtemplates and white space

Currently, we have three Main.tpl files that do all contain code that is very similar. From the Clean Code point of view we violated the DRY principle: Don't repeat yourself. We did so by copying template code. Now let's see how we can get clean. But was does clean mean? Well, see [Clean Coding Cosmos](http://clean-coding-cosmos.de/en/der-entwicklerkosmos/cleancoding1). In short: Clean Code means code that is simple to understand, quick to change and easy to test. Or even shorter: clean means efficient. By avoiding template code duplication we will achieve more efficiency and also by formatting SQL statements (which can be very long and ugly to read) in a human friendly way. The latter is achieved by setting white space in the right places. This is bit tricky, since Velocity simply cuts all white space.

**1** - At first, we will extract code from the VelocityClassBasedFileMaker/BundledSQL/Main.tpl which we like to share with other templates. Create the subtemplate file VelocityClassBasedFileMaker/BundledSQL/buildCommaSeparatedAttributeAndValueList.tpl with the following content:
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
Then, replace these lines in the VelocityClassBasedFileMaker/BundledSQL/Main.tpl file by
```
#parse("buildCommaSeparatedAttributeAndValueList.tpl")
```
Delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was ok.

**2** - This subtemplate should also be used in VelocityClassBasedFileMaker\InsertSQL\Main.tpl. For this purpose we have to move the subtemplate to where it is accessible for both main templates. Create the folder input\VelocityClassBasedFileMaker\commonSubTemplates. If you like to start MOGLiCC now, you will get an error report, that no main template is found in commonSubTemplates. MOGLiCC interprets this folder as input artefact and we have to configure the FileMaker that this is not the case. Do so by assuring that the file input\VelocityClassBasedFileMaker\generator.properties contains the following line
```
commonSubTemplates=ignore
```
Now move the buildCommaSeparatedAttributeAndValueList.tpl template to the folder and adapt the BundledSQL/Main.tpl template to
```
#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")
```
Again, delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was again ok.

**3** - Now the buildCommaSeparatedAttributeAndValueList subtemplate is accessible also for all FileMaker main templates. Change the body of  to:
```
#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")

#set( $tableName = $classDescriptor.getMetaInfoValueFor("tableName") )
INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
```
Once again, delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring was once again ok.

**4** - This subtemplate should also be used in VelocityModelBasedLineInserter\InsertSQL\Main.tpl. For this purpose we have to move the commonSubTemplate folder to where it is accessible for all three main templates, i.e. to input\commonSubTemplates. 


[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-E)