### E) Applying the ExcelStandardModelProvider: Managing large amounts of data in varying format

Following the tutorial parts A to D we have now a nice generation mechanism to convert data stored in the MOGLiCC model file into SQL scripts. For a small amount of data, this is completely sufficient. But if we imagine a requirements engineer coming again and again with an increasing amount of data which is needed in the database (e.g. for test purpose), this generation mechanism becomes ineffective because the data must be transferred manually into the model file. For mass data, this costs a great deal of time and is error-prone. Hence, we need to automate this step. We can do so, by using the ExcelStandardModelProvider. We reach an agreement with the requirements engineer: the data is maintained in an Excel sheet which is comfortable for the requirements engineer and helpful for importing into a MOGLiCC model. Let's see how this works.

**1** - At first we need an Excel file that contains the data that is currently contained in the model file of the StandardModelProvider. You find such an Excel file named _TutorialData.xlsx_ [here](https://github.com/iks-github/MOGLiCodeCreator/tree/master/application/documentation/tutorial). Copy it to your _input/ExcelStandardModelProvider_ folder. Then, we have to tell the ExcelStandardModelProvider that this is our data file and where in this file our data is exactly located. We do so by replacing the content of _input/ExcelStandardModelProvider/excel.properties_ writting by the following lines: 
```
InserSQL.filename=TutorialData.xlsx

InsertSQL.matrix.InsertStatement.1=1#D:2
InsertSQL.matrix.InsertStatement.2=1#D:2
InsertSQL.matrix.InsertStatement.3=1#H:2
InsertSQL.matrix.InsertStatement.4=1#H:2
InsertSQL.matrix.InsertStatement.5=1#H:2
```
This defines for each of the five classes (supposed to be already defined in the standard model file _input/StandardModelProvider/SQLModelFile.txt_) the location of attribute data. "1#D:2" refers to cell D2 on sheet 1, the upper left cell of a data matrix, where attribute data is supposed to be found for class _InsertStatement.1_. Finally, we have to tell the StandardModelProvider to use its Excel-extension. We achieve this by adding _metainfo useExtensionPlugin ExcelStandardModelProvider_ to the model in the file _input/StandardModelProvider/SQLModelFile.txt_. Currently, the the same attribute data is located both in the standard model file and the Excel file. This would cause an error, since attribute must be unique for a single class. Hence, please, delete all attributes and their metadata from the standard model file. Now execute MOGLiCC.

**2** - Arrrrgggh, there is an error message. The excel file is not found. But why? Ah - we misspelled the model name: in the first line of the _excel.properties_ file the final t is missing. Since the model file is contained in each configuration file and compared to the corresponding model of the StandardModelProvider, the model names must match exactly. Now restart MOGLiCC. OOOOOh no - an error again! But this time it says the the attribute <ID> must be unique. Well, ok, all data matrices contain non-unique attribute names. Of course, each class refers only to a subset of the matrix. Let's specify the attributes of each class individually and precisely:
```
InsertSQL.matrix.InsertStatement.1=1#D:2>1-2
InsertSQL.matrix.InsertStatement.2=1#D:2>3-4
InsertSQL.matrix.InsertStatement.3=1#H:2>1-2
InsertSQL.matrix.InsertStatement.4=1#H:2>3-4
InsertSQL.matrix.InsertStatement.5=1#H:2>5-6
```
This tells the ExcelStandardModelProvider to assign only a specific part of the whole matrix (namely the lines defined by line number range starting with 1) to the named classes. Fine - but - look in the big result file. It contains several times "!MetaInfo FOR 'tableValue' NOT FOUND!". A close look onto the excel tables shows, that the metainfo name 'tableValue' does not exist. Instead there is a 'fieldValue' metainfo. Two solutions exist: first renaming the metainfo names in the Excel sheet, second configuring the ExcelStandardModelProvider to rename the metainfo. This is easily done by adding the following line to the excel.properties:
```
InsertSQL.rename.AttributeMetaInfo.Occurrence.fieldValue.1=tableValue
```
This configuration makes the ExcelStandardModelProvider to replace in all matrices the first occurrence of 'fieldValue' in each matrix  by 'tableValue'. This is very handy, if the requirement management uses different terms than the development. Restart MOGLiCC and see that our refactoring towards the ExcelStandardModelProvider was successful: the old generation result has been reached again. 

**3** - Two details of the current solution are disadvantageous for handling mass data: 1. Adding a new data set for one of the database tables require more than one line of new data in the excel sheet, 2. the data matrices contain redundant information (the fieldTypes of table columns are all the same within a matrix). We, firstly, care for first detail. We can change this problem by rotating the data matrix. Sheet 2 of the Excel file contains the same data matrices in rotated form. This data representation would allow to store one data set for the database table in one line of Excel data matrix if we could get rid of the redundant information of the fieldType. 
```
InsertSQL.rename.AttributeMetaInfo.Occurrence.fieldValue.1=tableValue

InsertSQL.ROTATION.MODE=Attribute Names In First Row

InsertSQL.AllowMetaInfoDoubles=true 
```
Because the attribute number and the metainfo number is equal, the line number ranges need no changes! If you start MOGLiCC now, you will get the !MetaInfo FOR 'tableValue' NOT FOUND! messages again, 

[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)