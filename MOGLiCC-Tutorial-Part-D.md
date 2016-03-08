### D) Clean Coding for both template and generation code: subtemplates and white space formatting

Currently, we have three Main.tpl files that do all contain code that is very similar. From the Clean Code point of view we violated the DRY principle: Don't repeat yourself. We did so by copying template code. Now let's see how we can get clean. But was does clean mean? Well, see [Clean Coding Cosmos](http://clean-coding-cosmos.de/en/der-entwicklerkosmos/cleancoding1). In short: Clean Code means code that is simple to understand, quick to change and easy to test. Or even shorter: clean means efficient. By avoiding template code dublication we will achieve more efficiency and also by formatting SQL statements (which can be very long and ugly to read) in a human friendly way. 

**1** - 

[Back to the tutorial main page](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial)

[Next tutorial part](https://github.com/iks-github/MOGLiCodeCreator/wiki/MOGLiCC-Tutorial-Part-E)