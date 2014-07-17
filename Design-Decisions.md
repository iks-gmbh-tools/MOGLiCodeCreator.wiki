[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)

---

Main goal of MOGLiCC's architecture is to follow the open-closed-principle, in order to optimise extensibility. Based on this necessarity , a modular design is chosen which is shaped by the following subsequent decisions: 

### 1. Dependency Management
**Problem:** The more requirements are implemented, the more components come to existence and the more dependencies between components arise. This causes increasingly often dependency cycles.

**Constraint:** The modular design must not be weakened by monolithic structures to avoid dependency cycles.

**Assumption:** Over time, more and more extensions to the basic functionality of MOGLiCC will be added.

**Considered Alternatives:** If and when dependency cycles occur, an individual solution of this problem will be realised.

**Decision:** A clear architecture to avoid dependency cycles by design is realised by the "open domain approach" described in [Das fachlich offene Dependency- Management](http://www.iks-gmbh.com/files/pdf/SD_Oberrath_JS_06_12_web_NEU2.pdf).

### 2. Reusing Implementation
**Problem:** Implementation that is shared between different MOGLiCC components may or may not also be used in other projects. This depends on whether this implementation uses or does not use MOGLiCC specific interfaces or objects. Can those two kinds of implementations be separated?

**Assumption:** Over time, some basic functionality implemented for MOGLiCC will be needed in another project.

**Considered Alternatives:** If and when some implementation of basic functionality is needed in other projects, it will be extracted and possible problems solved then.

**Decision:** Reusing MOGLiCC-non-specific implementations in other projects is enabled by design. The component *com.iks_gmbh.global* exists which can easily be introduced into other projects. For MOGLiCC-specific implementations shared between different MOGLiCC components, the components *com.iks_gmbh.moglicc.common* for commonly used product implementation and *com.iks_gmbh.moglicc.test* for commonly used test resources exist. More details about this decision can be found in [Dependency- Management von technischen Standardkomponenten ](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf).

### 3. Configuration effort for new domain components
**Problem:** For an easy extensibility it is important, that components for new business logic (domain components) can easily be configured.

**Assumption:** Over time, more and more domain components will be added to MOGLiCC.

**Decision:** Maven is used as build tool. A parent project exists containing the necessary basic configuration from which all components inherit the genreal dependencies. Furthermore, there is a second parent project especially for the domain components. More details about this decision can be found in [Dependency- Management von technischen Standardkomponenten](http://www.iks-gmbh.com/files/pdf/JavaSPEKTRUM_iks_Wohin%20mit%20den%20Utilities_web.pdf).

### 4. Pluggable domain components
**Problem:** Are the dependencies between the MOGLiCC components resolved during compile time or during runtime? 

**Assumption:** Over time, more and more domain components will be added to MOGLiCC.

**Considered Alternatives:** If the dependencies are resolved during compile time, pluggable domain components are not possible to implement.Thus, dependencies during compile time strongly restrict the open-closed-principle.

**Decision:** Dependencies between domain components will not be resolved before runtime. That means that for compilation the domain components remain totally independent. During runtime, a plugin container searches and instantiates available plugins via Java reflection. However, the dependencies between technical core components are resolved during compile time and, therefore, are not pluggable.  More details about this decision can be found in [The Plugin Concept] (https://github.com/iks-github/MOGLiCodeCreator/wiki/The-Plugin-Concept).

### 5. Release Build
**Problem:** How is the MOGLiCC application built and released? 

**Considered Alternatives:** Only maven is considered as build tool. It is totally suitable to manage the complexity of the MOGLiCC and much knowhow about this tool was available.

**Decision:** Maven 3.0 is used as tool to automatically build and JUnit-test the MOGLiCC sources. The bundling of the MOGLiCC sources to a deployable unit (release candidate) is implemented within the MOGLiCC sources.

---

**Dependency Management**

The five decisions mentioned above result into the following dependency hierarchy:

![](https://raw.github.com/iks-github/MOGLiCodeCreator/master/application/arcPictures/DependencyHierarchy.png)

---

[Back to arc42 overview] (https://github.com/iks-github/MOGLiCodeCreator/wiki/Architectural-Documentation)