# Exam Essentials

**Create module-info.java files.** Place the module-info.java file in the root directory of&#x20;the module. Know how to code exports, requires, provides, and uses directives. Additionally, be familiar with the opens directive.

**Use command-line operations with modules.** The java command can describe a module,&#x20;list available modules, or show the module resolution. The jar command can describe a&#x20;module similar to how the java command does. The jdeps command prints details about a&#x20;module and packages. The jmod command provides various modes for working with JMOD&#x20;files rather than JAR files. The jlink command creates custom Java images.

**Identify the three types of modules.** Named modules are JARs that have been modularized.&#x20;Unnamed modules have not been modularized. Automatic modules are in between. They are&#x20;on the module path but do not have a module-info.java file

**List built-in JDK modules.** The java.base module is available to all modules. There are&#x20;about 20 other modules provided by the JDK that begin with java.\* and about 30 that&#x20;begin with jdk.\*.

**Explain top-down and bottom-up migration.** A top-down migration places all JARs on&#x20;the module path, making them automatic modules while migrating from top to bottom. A&#x20;bottom-up migration leaves all JARs on the classpath, making them unnamed modules while&#x20;migrating from bottom to top.

**Differentiate the four main parts of a service.** A service provider interface declares the&#x20;interface that a service must implement. The service locator looks up the service, and a&#x20;consumer calls the service. Finally, a service provider implements the service.
