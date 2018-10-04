
As a creator of Parts you do not need to worry about the structure of an A4W file. It is all taken care of by the default implementation of [co.a4w.create.A4wCreator and its supporting classes](co-a4w-create-A4wCreator).


A4Ws that are created by A4WCreator contain

1. A `META-INF/context.xml` file that look like this:
```
<Context>
    <Loader delegate="true" />
</Context>
```
`delegate="true"` means "use class in the shared WAS library in preference to class in the WebApp itself."

Note: it is possible to put the context information in other places. (for example to reference the WAR file so that it is deployed at WS startup. If this is done the `delegate="true"` must be specified there.

2. A servlet startup listener that discovers (by reflection) the WAS's shared registry and (if it finds it, because it is an A4W WAS) it registers the the A4W's context.
















































































***
[Prev: Making-an-A4W-a-service](Making-an-A4W-a-service) \| Technical-details-for-A4W-registration \| [Next: A4W-Managers](A4W-Managers)  
Referenced by  [_book](_book) | [Contents](Contents) | [implementation-notes](implementation-notes) | [index](index) | [Making-an-A4W-a-service](Making-an-A4W-a-service) | [The-Production-Process-diagram](The-Production-Process-diagram)  

