**First**, because it is open for extension by plugins. 

**Second**, because it is open source. 

**Third**, because it contains a small plugin framework that allows loosely coupled plugins to interact with each other (for more information about the software design see 6. How is MOGLiCC designed?). If the standard set of functionality does not match you purpose, create your own plugins, that does so. For example, it may be nice to model your domain objects using a graphical tool. To use this graphical model with MOGLiCC, export the object definitions as, e.g.,  xmi-files. Having written an XMI-Model-Provider plugin you would be able to connect the graphical model tool with MOGLiCC and use it without manually defining a model.
