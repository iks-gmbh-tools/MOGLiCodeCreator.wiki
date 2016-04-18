**First**, because it is an open source project under Apache License 2.0. 

**Second**, because you are able to extend the [default functionality](https://github.com/iks-github/MOGLiCodeCreator/wiki/What-is-the-MOGLiCC-JavaBean-Group-and-how-to-use-it%3F) of MOGLiCC by further templates.

**Third**, because a [dropin mechanism](https://github.com/iks-github/MOGLiCodeCreator/wiki/Injecting-static-utilities-by-the-dropin-mechanism) allows you to inject your own utilities so that you can call them in your template code.

**Fourth**, because it is open for extension by plugins. MOGLiCC contains a small plugin framework that allows loosely coupled plugins to interact with each other. If the standard set of functionality does not match you purpose, create your own plugins, that does so. For example, it may be nice to model your domain objects using a graphical tool. To use this graphical model with MOGLiCC, export the object definitions as, e.g.,  xmi-files. Having written an XMI-Model-Provider plugin you would be able to connect the graphical model tool with MOGLiCC and use it without manually defining a model.

[Back] (https://github.com/iks-github/MOGLiCodeCreator/wiki)
