### D) Clean Coding for both template and generation code: using subtemplates and white space

Currently, we have three _Main.tpl_ files which do all contain code that is identical. From the Clean Code point of view we violated the DRY principle: Don't repeat yourself. We did so by copying template code. Now let's see how we can get clean. But was does clean mean? Well, see [Clean Coding Cosmos](http://clean-coding-cosmos.de/en/der-entwicklerkosmos/cleancoding1). In short: Clean Code means code that is simple to understand, quick to change and easy to test. Or even shorter: clean means efficient. By avoiding template code duplication we will achieve more efficiency and also by formatting SQL statements (which can be very long and ugly to read) in a human friendly way. The latter is achieved by setting white space in the right places. This is bit tricky, since Velocity simply cuts all white space.

**1** - At first, we will extract code from the _VelocityClassBasedFileMaker/BundledSQL/Main.tpl_ which we like to share with other templates. Create file _VelocityClassBasedFileMaker/BundledSQL/ buildCommaSeparatedAttributeAndValueList.tpl_ with the following content:
```
#set( $attributeDescriptorList = $classDescriptor.getAttributeDescriptorList() )
#set( $commaSeparatedListOfAttributes = "" )
#set( $commaSeparatedListOfTableValues = "" )
	
#foreach ($attributeDescriptor in $attributeDescriptorList)
	
	#set( $columnName = $attributeDescriptor.name)	
	#set( $tableValue = $attributeDescriptor.getMetaInfoValueFor("tableValue") )
	#set( $fieldType = $attributeDescriptor.getMetaInfoValueFor("fieldType") )
		
	#if( $fieldType.equals("alphanumeric") )
		
		#set( $tableValue = "'" + $tableValue + "'" )
			
	#elseif( $fieldType.equals("number") )
		
		# do nothing
		
	#else
		
		Unkown fieldtype ($fieldType) used for attribute $attributeDescriptor.name of class $classDescriptor.name !
			
	#end

	#set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $columnName + ", ")
	#set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + $tableValue + ", ")
		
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
Delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been ok.

**2** - This subtemplate should also be used in _VelocityClassBasedFileMaker\InsertSQL\Main.tpl_. For this purpose we have to move the subtemplate to where it is accessible for both main templates. Create the folder _input\VelocityClassBasedFileMaker\commonSubTemplates_. If you like to start MOGLiCC now, you will get an error report, that no main template is found in _commonSubTemplates_. MOGLiCC interprets this folder as input artefact and we have to configure the FileMaker that this is not the case. Do so by assuring that _input\VelocityClassBasedFileMaker\ generator.properties_ contains the following line (case sensitive!):
```
commonSubTemplates=ignore
```
Move _buildCommaSeparatedAttributeAndValueList.tpl_ into the new folder and replace the template body of _InsertSQL/Main.tpl_ by:
```
#parse("commonSubTemplates/buildCommaSeparatedAttributeAndValueList.tpl")

#set( $tableName = $classDescriptor.getMetaInfoValueFor("tableName") )
INSERT INTO $tableName ($commaSeparatedListOfAttributes) VALUES ($commaSeparatedListOfTableValues);
```
Again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. But wait, there is an error: the subtemplate couldn't be found from the _VelocityClassBasedFileMaker/BundledSQL/Main.tpl_ template, because its reference is not yet adapted to the new location. Ah ok, the new folder must be set into Velocity parse-instruction. Do so and our refactoring has been again ok.

**3** - The subtemplate should also be used in _VelocityModelBasedLineInserter\InsertSQL\Main.tpl_. For this purpose we have to move the directory _commonSubTemplates_ one folder upwards. There (in the input directory), it is accessible for all three main templates. Note, that the reference of the subtemplate remains unchanged, because both the input directory itself and all containing plugin subdirs are known to the Velocity Engine. Now, the subtemplate can be introduced to the third main template, by replacing the same dublicated code. _VelocityModelBasedLineInserter\InsertSQL\Main.tpl_ should look like that:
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
Once again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been once again ok.

**4** - Template is code is hard to read. To increase the maintainablity, you should keep templates simple. We will now extract a subtask from our subtemplate into a "subsubtemplate". We extract the following lines into a new file called _getColumnValueFromAttribute.tpl_ in the same directory _input/commonSubTemplates_:
```
#set( $tableValue = $attributeDescriptor.getMetaInfoValueFor("tableValue") )
#set( $fieldType = $attributeDescriptor.getMetaInfoValueFor("fieldType") )
		
#if( $fieldType.equals("alphanumeric") )
		
	#set( $tableValue = "'" + $tableValue + "'")
			
#elseif( $fieldType.equals("number") )
		
	# do nothing
		
#else
		
	Problem: Unkown fieldtype ($fieldType) used for attribute $attributeDescriptor.name of class $classDescriptor.name !
			
#end
```
In the file _buildCommaSeparatedAttributeAndValueList.tpl_ we replace these lines by:
```
#parse("commonSubTemplates/getColumnValueFromAttribute.tpl")
```
Please note, that although the two template are located in the same folder, the parent folder must be provided when the subsubtemplate is referenced. It starts to get boring, but delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been ok.


**5** - Ok, now let's focus on the readability of the generated SQL files. If the number of attributes (i.g. number of columns in the database table) increase, the insert statements will become hard to read. To avoid this, we firstly create the new subtemplate _input/commonSubTemplates/addSpacesToMeetStringLength.tpl_ with the following content:
```
# This template takes the two String values string1 and string2
# and adds spaces to the shorter one so that both become equal in length

#set( $charCounter = 0 )

#if( $string1.length() > $string2.length() )

	#set( $charList = $string1.toCharArray() )
	
	#foreach( $char in $charList )
	
		#set( $charCounter = $charCounter + 1 )
		
		#if( $charCounter > $string2.length() )
		
			#set( $string2 = $string2 + " " )
			
		#end
		
	#end

#end

#if( $string1.length() < $string2.length() )

	#set( $charList = $string2.toCharArray() )
	
	#foreach( $char in $charList )
	
		#set( $charCounter = $charCounter + 1 )
		
		#if( $charCounter > $string1.length() )
		
			#set( $string1 = $string1 + " " )
			
		#end
		
	#end

#end	
```
To apply this new subtemplate, modify the insert statements of the three main templates to
```
        #set( $valuesText = "VALUES" )
		
        #set( $string1 = $valuesText )
        #set( $string2 = $tableName )
        #parse("commonSubTemplates/addSpacesToMeetStringLength.tpl")
        #set( $valuesText = $string1 )
        #set( $tableName = $string2 )
		
        INSERT INTO $tableName ($commaSeparatedListOfAttributes) 
       '            $valuesText ($commaSeparatedListOfTableValues);
```
Restart MOGLiCC and considering the generation result: we observe that all leading spaces in the insert line of the template has been removed. This is a feature (like it or not) of Velocity. To allow white space formatting, MOGLiCC comes with the white space marker '. This marker makes Velocity to preserve the trailing spaces, but without entering the generation result itself. Thus, you can use it to move the visible start of a line to the right.
Another consideration is, that the two lines of the insert statement are adjusted by white space (injected by the new subtemplate) so that column names and values start from the same position.

**6** - Considering the template code, we have again code dublication: the last block of template code above. Therefore, we do a refactoring and move this code block into a new subtemplate that we name _createInsertStatement.tpl_. We call this new template from the three main templates by replacing the two insert statement lines by the Velocity parse-instruction. Another time, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been (another time) ok.

**7** - The next step is to apply the template _addSpacesToMeetStringLength.tpl_ not only to the table name / VALUES text, but also to the column names / table values. This will make the output looking very readable. Do so by modifying the _buildCommaSeparatedAttributeAndValueList.tpl_ template like this:
```
...
#foreach ($attributeDescriptor in $attributeDescriptorList)
	
    #set( $columnName = $attributeDescriptor.name)
    #parse("commonSubTemplates/getColumnValueFromAttribute.tpl")
	
    #set( $string1 = $columnName )
    #set( $string2 = $tableValue )
    #parse("commonSubTemplates/addSpacesToMeetStringLength.tpl")
    #set( $columnName = $string1 )
    #set( $tableValue = $string2 )	
	
    #set( $commaSeparatedListOfAttributes = $commaSeparatedListOfAttributes + $columnName + ", ")
    #set( $commaSeparatedListOfTableValues = $commaSeparatedListOfTableValues + $tableValue + ", ")

#end
...
```
You already know what has to be done: restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been ok.

**8** - The last step to go in this tutorial part is to use empty lines, in order to separate blocks of code in the big _insert.sql_ file. This is simply done, by setting the space marker in the _VelocityModelBasedLineInserter\InsertSQL\Main.tpl_ into a separate line, but only if the tableName changes. How this can be achieved shows this snippet:
```
        #if( $classType.equals("insert") )
 
               #if( ! $tableName.equals($tablenameOfLastClass) )
		
                         ' 
                         ' # two empty lines are more visible
                         #set( $tablenameOfLastClass = $tableName )
			
               #end

                ...

                INSERT INTO $tableName ($commaSeparatedListOfAttributes) 
               '            $valuesText ($commaSeparatedListOfTableValues);
         #end
```
Restart MOGLiCC and you will see:
```
INSERT INTO REMITTER (ID , NAME          )
            VALUES   (123, 'Peter Pepper');
INSERT INTO REMITTER (ID  , NAME          )
            VALUES   (2345, 'Peggy Peeper');


INSERT INTO ORDER  (ORDERNUMBER, REMITTERID)
            VALUES (55443322   , 123       );
INSERT INTO ORDER  (ORDERNUMBER, REMITTERID)
            VALUES (99118822   , 2345      );
INSERT INTO ORDER  (ORDERNUMBER, REMITTERID)
            VALUES (66336633   , 2345      );
```

You have propably seen, that using subtemplates has two beneficial effects: 1. it does help to make the template code easier to understand (although this needs some experience - doing it wrong makes it worse), 2. reusing template code allows to do changes much effectively because the DRY principle is not violated. For a bigger example how to use subtemplates and for more examples using the MOGLiCC white space marker see the [subtemplates of the MOGLiCC JavaBeans](https://github.com/iks-github/MOGLiCodeCreator/tree/master/filemaker.classbased.velocity/src/main/resources/defaultInputData).


[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-E)