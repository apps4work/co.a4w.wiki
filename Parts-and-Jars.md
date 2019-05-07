
Parts are java objects and exploit the power of java, in particular, to be an open system. One of Java's design goals was dynamic linking of execution-time units: classes. A pair of Classes can interoperate at execution time, provided the interface between them is defined (eg as a java `interface`). The classes can be found by ClassLoaders who search along the ClassPath - in folders and JAR files - and anywhere else a ClassLoader chooses to look.

The Part system uses this dynamic loading capability to support the open PartFactory and TypeFactory mechanisms, in an analogous way that URL protocols are supported by Java.[something].

These mechanisms attempt to load a class with an algorithmically determined name. eg 
`us.a4w.partfactory.<name>.PartFactory` to find a partfactory for the protocol '<name>'.

This is fine as long as the required class has be provided somewhere along the classpath, but that implies that the definer of the classpath knew, in advance, the classes that would be required, which means knowing the type of Parts that would be handled. That's not an open system for Parts.

URLClassLoaders are able to load a class from a Jar file that is anywhere on the internet - if it knows the URL.
Maven, and similar repositories, provide URL accessible jar files.

But the problem is that there is no standard or convention for determining which JAR file contains a class. 
Therefore the Parts infrastructure includes a server: jar.a4w.co (FIXME?) that indexes JAR files by classname and returns the jar file containing the class at the url jar.a4w.co/stable/fully.qualified.classname.jar.

PartFactory, TypeFactory, and Part serialization (CreateA4W) and deserialization (deploy A4W) use this mechanism to locate classes.
