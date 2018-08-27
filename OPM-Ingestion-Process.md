The purpose of the [OnPointManfacturing Factory](On-Demand-Manufacturing-Factory) to manufacturer garments represented as a [Digital Product](The-Digital-Product), and more specifically the file format we call an [App-For-Work](Apps-For-Work).

The OPM Ingestion process starts with as instance of an [Apps For Work Manager](A4W-Managers) subclassed to notice registering Apps-For-Work and push them through the Ingestion Process, which meas successively applying [Apps-For-Work Functions(Function-Parts-and-Apps-For-Work) to alter the content of the garments required to be manufacturing.

These functions are current OPM specific functions, but this in the place in the process where third party Apps4Work functions would get inserted.

For example, imagine that a Garment carries the semantic for a Part within the garment that "This part is a collar". Collars can either be made on a Collar machine, or can be sewn from parts. A given factory instance may or may not have a collar machine, and one collar machine might require different instructions from another collar machine. An enterprising App programmer might create an A4W that decomposes the "Collar" into the pieces and seams that are reuired to make the collar; another might construct the specific instructions to operate a specific type of collar machine.

These Apps would be executed in the ingestion process driven by OPM's [Apps For Work Manager](A4W-Managers).

In the current implementation of the [OPM factory's software](OPM-Software-Structure), in which the operation control of the manufacturing is performed by SQL programming, the end of the OPM managers ingestion process is to pass the JSON of the final A4W to SQL. The JSON represents a complete but static (unchangeable) representation of the garment to be manufactured.

> fixme. more?