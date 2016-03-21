### E) Applying the ExcelStandardModelProvider: Managing large amounts of data in varying format

Following the tutorial parts A to D we have now a nice generation mechanism to convert data stored in the MOGLiCC model file into SQL scripts. For a small amount of data, this is completely sufficient. But if we imagine a requirements engineer coming again and again with an increasing amount of data which is needed in the database (e.g. for test purpose), this generation mechanism becomes ineffective because the data must be transferred manually into the model file. For mass data, this costs a great deal of time and is error-prone. Hence, we need to automate this step. We can do so, by using the ExcelStandardModelProvider. We reach an agreement with the requirements engineer: the data is maintained in an Excel sheet which is comfortable for the requirements engineer and helpful for importing into a MOGLiCC model. Let's see how this works.

**1** - 

[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)