Think of MOGLiCC as a reactor for two separate source code ingredients: a model and a generator. The MOGLiCC plugin called StandardModelProvider allows you to define a model in a simple text file. Another MOGLiCC plugin called VelocityClassBasedGenerator allows you to define a template file. Now MOGLiCC works like this: model + template = code. Therefore, MOGLi is based on two equally important parts: model and generator.

For the actual merging of model and template the current plugins of MOGLiCC use the Velocity Framework. However, you will see no Velocity source code. The Velocity engine is created, configured and started by MOGLiCC. You just need feed the engine with data, i.e. templates. This means, you have to learn the simple but powerful Velocity Template Language (VTL) if you wish to create your own source code artefacts. And if you don’t like Velocity and its template DSL, write your own generator plugin – remember: MOGLi is open for extension.

There are three application forms of MOGLiCC that are worth to destinguish:

a)      Simple application: use the default templates of the MOGLiCC JavaBean Group. To do so, you only need to specify your model (class definitions).

b)      Advanced application: create your own templates to create completely new artefacts.

c)      Expert application: write your own MOGLi plugins, plug them into the MOGLi Code Creator and let them do their jobs.