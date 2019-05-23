
The only things you _have to do_ be a `Part` are to receive data from another Part, and provide output data to another Part, using the Part interface. The only program code, that we provide, that you _must_ use is the api defined in the Part interface.

However, we have designed more super structure to make it easier to create Parts and make your Part work with other Parts. You can chose to do this our way, using our code and designs, or you can fork our code and go your own way, or you can do that whole thing differently - your way. But doing it our way will getyou started quicker and get more bang for your buck. 

This chapter describes this higher level super-structure.

Most of the super-structure exploits the fact that "everything is a NVH" and the "universal" translation of the NVH into an interface that is narrow (has few methods) and easy to proxy.