> fixme confused/duplicated STP/A4w versions. (may be this page is obsolete?)

An A4W is a WAR file and can therefore be loaded into ("deployed") on a Web Application Server (WAS). If the WAS is not "A4W Aware", the deployed A4W is just a WebApp and can be invoked via its web interface only. If the Web Application Server is "A4W Aware" each A4W that is deployed on the WAS is capable of discovering other A4Ws deployed on the same WAS.

This anables suitable A4Ws to provide services (to humans and programs) that involve multiple A4Ws. 

### Making a WAS "A4W Aware"

1. The WAS must have the com.smarttechpack.jar in its shared library. This enables A4Ws (that are web applications) to have common class definition for the Part interface.

2. The WAS must have the [A4W registry jar currently called] registry.jar in its shared library. The enables A4Ws to share a common instance of the registry so that registered A4Ws can be mutually found. The registry is implemented as a `ConcurrentHashMap` for simplicity's sake and can be build as a jar  and dropped in the `lib/` directory of a Tomcat instance. It depends on the API library and the `Registry` class implements the `RegistryInterface` interface.

### Making A4Ws "serviceable"

A4Ws that are created by STPCreator contain

1. A `META-INF/context.xml` file that look like this:
```
<Context>
    <Loader delegate="true" />
</Context>
```
The important part of this is `delegate="true"` which means "use class in the shared WAS library in preference to class in the WebApp itself."

Note: it is possible to put the context information in other places. (for example to reference the WAR file so that it is deployed at WS startup. If this is done the `delegate="true"` must be specified there.

2. A servlet startup listener that discovers (by reflection) the WAS's shared registry and (if it finds it, because it is an A4W WAS) it registers the the A4W's context.


***

[fixme: editor needed here]

This directory contains code demonstrates how to access a shared library file in both a strongly-typed and optional manner. This means that A4Ws can use the `RegistryInterface` interface to communicate with the component registry rather than using reflection themselves. This could be generalized to use any interface we need (including `Part`).

The mechanism includes several components: [Fixme: _the following is specific to the Tomcat WAS_].

# API Library
This library is a required dependency for all A4Ws and includes the `RegistryLookup` class for retrieving the shared registry (along with logic to handle when the registry is not present), the `RegistryInterface` interface for interacting with the A4W registry, and would also include any other common interfaces/components (like `Part`). In this particular example, the `Registry` class implements `RegistryInterface`. The `RegistryInterface` can be used to attempt to resolve the `Registry` class, if present. If it exists, the `Object` returned from the reflective method invocation is cast to a `RegistryInterface` and the A4W can interact with it in a strongly-typed manner. If it doesn't exist, `null` is returned and the calling A4W should handle that accordingly. 



# Registry


# Example A4W
The example A4W depends on the API library and uses the `META-INF/context.xml` file to specify that the default app loader (`org.apache.catalina.loader.WebappLoader`) should delegate to parent class loaders before attempting to load a class. This is standard for normal Java apps, but the opposite of how Tomcat class loaders typically work. This means that if a class is present in *both* the `lib/` directory of the Tomcat server and in the `lib/` directory of the webapp, the version in the Tomcat `lib/` directory will be used.



# Reasons for the cast errors
The cast errors (_e.g._ `java.lang.String cannot be cast to java.lang.String`) occur because the a class is considered equal to another class if and only if the following two conditions are satisified:

- The have the same fully qualified name (FQN)
- The have the same class loader

This means that if a class is loaded by a ancestor class loader and then loaded again by a child class loader, these classes will not be considered equal and casts will fail. Tomcat class loader hierarchies are described in the following [diagram](https://tomcat.apache.org/tomcat-8.0-doc/class-loader-howto.html):

```
      Bootstrap
          |
       System
          |
       Common
       /     \
  Webapp1   Webapp2 ...
  ```

  ## Class Loaders
  Tomcat uses the following classloaders:

  ### Bootstrap
  This class loader loads the JRE system classes and any JRE extensions

  ### System
  This class loader loads the catalina system classes and any JAR files on the server classpath.

  ### Common
  This class loader loads JAR files present in the `$CATALINE_HOME/lib` directory. Classes loaded by this classloader are made available to the classes in the system class loader as well as all web application class loaders

  ### Webapp
  Each web application has its own instance of a class loader that is a child of the common class loader. The webapp class loader loads classes from within the `/WEB-INF/classes` directory as well as the JAR files contained within the `/WEB-INF/lib` directory. Because the webapp class loaders are siblings, they cannot share loaded classes. Further, if the common class loader has already loaded a class and the webapp class loader reloads that class, the two implementations will be considered incompatible.

  ## Normal Resolution Strategy
  Normally, in Tomcat, when a class needs to be loaded by a web application the web app class loader checks the following locations in this order:

  1. JVM bootstrap/system classes
  2. `/WEB-INF/classes`
  3. `/WEB-INF/lib`
  4. System class loader
  5. Common class loader

  This means that a class present in one of the `/WEB-INF` locations will _always_ be loaded in favor of the same class in the `$CATALINA_HOME/lib` directory.

  However, in order to make this shared library approach work, the `delegate` flag on in the `context.xml` file causes the `/WEB-INF` locations to be search last meaning that the shared library classes will always be loaded by and referenced from the common class loader.













































































***
[Prev: Making-an-A4W-a-service](Making-an-A4W-a-service) \| Making-Web-Application-Server-STP-Aware \| [Next: Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)  
Referenced by  [Contents](Contents) | [index](index) | [Making-an-A4W-a-service](Making-an-A4W-a-service) | [Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)  

