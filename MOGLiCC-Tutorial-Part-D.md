### D) Clean Coding for both template and generation code: using subtemplates and white space

Currently, we have two _Main.tpl_ files which contain code that is quite identical. From the Clean Code point of view we violated the DRY principle: Don't repeat yourself. We did so by copying template code. Now let's see how we can get clean. But was does clean mean? Well, see [Clean Coding Cosmos](http://clean-coding-cosmos.de/en/der-entwicklerkosmos/cleancoding1). In short: Clean Code means code that is simple to understand, quick to change and easy to test. Or even shorter: clean means efficient. By avoiding template code duplication we will achieve more efficiency and also by formatting SQL statements (which can be very long and ugly to read) in a human friendly way. The latter is achieved by setting white space in the right places. This is bit tricky, since Velocity simply cuts all white space.

**1** - At first, we will extract code from the FileMaker's main template which we like to use for the LineInserter. We create the file _.input/VelocityClassBasedFileMaker/BundledInsertSQLScripts/createClassSpecificInsertStatements.tpl_. As content we take the whole body of _.input/VelocityClassBasedFileMaker/BundledInsertSQLScripts/Main.tpl_. Thereafter replace the body of the _Main.tpl_ by
```
#parse("createClassSpecificInsertStatements.tpl")
```
Delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been ok.

**2** - Now, we create the folder _.\input\VelocityClassBasedFileMaker\_commonSubTemplates_. If you start MOGLiCC now, you will get an error report, that no main template is found in _commonSubTemplates. MOGLiCC interprets this folder as input artefact and we have to configure the FileMaker that this is not the case. Do so by assuring that the file _./input/VelocityClassBasedFileMaker/generator.properties_ exists containing the following case sensitive line:
```
_commonSubTemplates=ignore
```
Move _createClassSpecificInsertStatements.tpl_ into the new folder, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated. 
But wait, there is an error: the subtemplate couldn't be found from the _VelocityClassBasedFileMaker/BundledInsertSQLScripts/Main.tpl_ template, because its reference is not yet adapted to the new location. Ah ok, the new location of the subtemplate must be defined in the Velocity parse-instruction. Modify the template body of _Main.tpl_ to:
```
#parse("_commonSubTemplates/createClassSpecificInsertStatements.tpl")
```
Again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors.

**3** - With its new location the subtemplate could be used now from other artefacts of the FileMaker. However, we want to use it in the LineInserter's main template. For this purpose we have to move the directory _./input/VelocityClassBasedFileMaker/_commonSubTemplates_ one folder upwards. There (in the input root directory), it is accessible for templates of all generators. Note, that the reference of the subtemplate in the template file remains unchanged this time, because both the input directory itself and all containing plugin subdirs have been registered at the Velocity Engine in the same way. Now, the subtemplate can be introduced to the LineInserter's main template, by replacing the same dublicated code. The body of _.\input\VelocityModelBasedLineInserter\SQLInsertScript\Main.tpl_ should look like that:
```
#set( $classDescriptorList = $model.getClassDescriptorList() )
#foreach( $classDescriptor in $classDescriptorList )

    #if( ! $classDescriptor.doesHaveAnyMetaInfosWithName("skip") )

		#parse("_commonSubTemplates/createClassSpecificInsertStatements.tpl")
		
	#end	
#end
```
Once again, delete the _InsertSQL_ result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been once again ok.

**4** - Template is code is hard to read. To increase the maintainablity, you should keep templates simple. We will now extract a subtask from our subtemplate into a "subsubtemplate". We extract the following lines into a new file called _getColumnValueFromAttribute.tpl_ in the same directory _input/_commonSubTemplates_:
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
#parse("_commonSubTemplates/getColumnValueFromAttribute.tpl")
```
Please note, that although the two template are located in the same folder, the parent folder must be provided when the subsubtemplate is referenced. It starts to get boring, but delete the InsertSQL result directory, restart MOGLiCC and check that all result files are generated without errors. If so, our refactoring has been ok.


**5** - Ok, now let's focus on the readability of the generated SQL files. If the number of attributes (i.g. number of columns in the database table) increase, the insert statements will become hard to read. To avoid this, we firstly create the new subtemplate _input/_commonSubTemplates/addSpacesToMeetStringLength.tpl_ with the following content:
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
        #parse("_commonSubTemplates/addSpacesToMeetStringLength.tpl")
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
    #parse("_commonSubTemplates/getColumnValueFromAttribute.tpl")
	
    #set( $string1 = $columnName )
    #set( $string2 = $tableValue )
    #parse("_commonSubTemplates/addSpacesToMeetStringLength.tpl")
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

You may see, that using subtemplates has two beneficial effects: 1. it does help to make the template code easier to understand (although this needs some experience - doing it wrong makes it worse), 2. reusing template code allows to do changes much effectively because the DRY principle is not violated. For a bigger example how to use subtemplates and for more examples using the MOGLiCC white space marker see the [subtemplates of the MOGLiCC JavaBeans](https://github.com/iks-github/MOGLiCodeCreator/tree/master/filemaker.classbased.velocity/src/main/resources/defaultInputData).


[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-E)