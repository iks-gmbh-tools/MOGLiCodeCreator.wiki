[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)

***

The **ExcelStandardModelProvider** represents an extension of the **StandardModelProvider**.
To integrate the ExcelStandardModelProvider it must be referenced in the model file of the StandardModelProvider in the following way:

`model TestModel`

`    metainfo useExtensionPlugin ExcelStandardModelProvider`

***

To configure the ExcelStandardModelProvider for a contribution to the model data of the StandardModelProvider, some properties must defined.

The input directory of the ExcelStandardModelProvider must contain the file '**_excel.properties**'. This file allows the definition of the excel data source. The data source has to be defined for a specific existing (valid) data model. This is done, by a property keys that start with the name of this valid model:

`<name of valid model>.filename=<filename of the excel file>`

For excel files located in the same directory as this property file, no path has to be defined, e.g.

`TestModel.filname=Testdaten.xlsx`

***

After setting this first property, information is required for which class Excel data is to read and where to find them within the Excel file. Is a given class name already known to model of the StandardModelProvider, metainfos and attributes are added to the existing class data. Is a given class unknown to to model of the StandardModelProvider, a new class is added to the model.

For each class a data matrix is read from one of the Excel file sheets. The matrix may consist of one or more rows or columns. The matrix is defined by the number of its excel sheet and its "First Cell" (upper left cell of the matrix). The lower right end of the matrix is, i.e. the number of rows and columns, is determined automatically by the first empty row or column relative to the First Cell.

Class and matrix are defined by the following syntax: 

`<name of valid model>.matrix.<classname>=<number of sheet starting with 1>#<number of column of the first cell starting with 1>:#<number of row of the first cell starting with 1>`

For example:  
`TestModel.matrix.ExampleClass=2#3:4`

In this example the matrix is read from the second Excel sheet, starting with Cell C4.
Alternatively to the sheet number, you can use the sheet name. 

For example:  
`TestModel.matrix.ExampleClass=First Sheet#1:1`

***

Within a matrix, attribute names are expected in the first column of each row.
The first row of a matrix is expected to contain the names of the attribute metainfos.
Thus, if the First Cell is 1:1, the value of cell 2:2 defines the value of the metainfo with the name defined in cell 1:2 for the attribute defined in cell 1:2.

If your matrix is organized in the way, that rows and column has to be exchanged, you can do so my setting

`MOGLiCC_JavaBeanModel.ROTATION.MODE=Attributes in columns`

The alternative rotation mode 'Attributes in rows' is default.


***


Furthermore, it is possible to rename attribute names or names of MetaInfos of attributes, if they are not unique.
This is done by the following setting: 

`<name of valid model>.rename.AttributeName.Occurrence.<old name of attribute>.<number of occurence>=<new name of attribute>
<name of valid model>.rename.AttributeMetaInfo.Occurrence.<old name of MetaInfo>.<number of occurence>=<new name of metainfo>`

Example: Two metainfos 'Size' exist in the matrix. This could be solved like that:

`TestModel.rename.AttributeMetaInfo.Occurrence.size.1=ExpectedSize  # replaces first occurence of 'size' to 'ExpectedSize'
TestModel.rename.AttributeMetaInfo.Occurrence.size.2=ActualSize    # replaces second occurence of 'size' to 'ActualSize'`

There exist problem: if the raw name to be replaced contains spaces or dots, parsing the property keys becomes difficult.
Therefore, when searching for matches between properties and excel data, spaces and dots are ignored and removed for matching.
Thus, avoid using spaces and dots in names that you like to rename. 

If you want to use multiple occurrences of MetaInfos names, you can allow it by setting:
`<name of valid model>.AllowMetaInfoDoubles=true`

***

Finally, the matrix may not represent data for a single class, but for list of different classes. 
In this case only a section of the matrix must be mapped onto a class.
This is done by additional info as shown in the following example:

`TestModel.matrix.ExampleClassA=1#1:1>2
TestModel.matrix.ExampleClassB=1#1:1>8-12`

The symbol '>' reduces the matrix to a subset of attribute(s). In the first line the attribute at position 2 is mapped to ExampleClassA, ``in the second line the 5 attributes at the position 8-12 are mapped to ExampleClassB.

***

Have a look onto the [MOGLiCC JavaBean Group](https://github.com/iks-github/MOGLiCodeCreator/wiki/What-is-the-MOGLiCC-JavaBean-Group-and-how-to-use-it%3F) and an corresponding [example](https://github.com/iks-github/MOGLiCodeCreator/wiki/ExcelStandardModelProvider%20Example). They demonstrates the use of the ExcelStandardModelProvider.

***

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki/How-to-apply-MOGLiCC%3F)