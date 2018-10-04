
A4wCreator creates an A4W that can be deployed in a WAS.

It registers to an instance of PartRegistry that it locates by Class.forName(hardcodedname-fixme);

The PartRegistry Interface permits the registration of Parts via their relative URL (why not whole URL?) and discovery of a ClassLoader.

***

fixme: why not

classloader = classforname(name from servlet context)
registry = cl.loadclass("registry") load registry from whereever it wants

why not loads implements PartRegistry, implements classloader.

does it matter?

***

The default registry implementation provides a classloader that gets its class from (fixme-where to config) currently hardcode /s/repo/Smart-Tech-Pack/*/build/classes/*

but nevers loads from co.a4w.registry or store.a4w.registry - its own stuff. They MUST be in the WAS shared lib.





















































































***
[Prev: A4W-Managers](A4W-Managers) \| co-a4w-create-A4wCreator \| [Next: none]  
Referenced by  [A4W-Managers](A4W-Managers) | [_book](_book) | [Chapter-x-Autototes](Chapter-x-Autototes) | [Chapter-x-Conclusion](Chapter-x-Conclusion) | [Contents](Contents) | [index](index) | [Technical-details-for-A4W-registration](Technical-details-for-A4W-registration)  

