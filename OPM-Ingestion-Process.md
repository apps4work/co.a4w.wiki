The purpose of the [OnPointManfacturing Factory](On-Demand-Manufacturing-Factory) to manufacturer garments represented as a [Digital Product](The-Digital-Product), and more specifically the file format we call an [App-For-Work](Apps-For-Work).

The content of the A4W that is delivered to an On Demand Factory should not be specific to the particular factory it is delivered to. The ingestion process is the set of steps translating from what the product should be into how this particular product should manufactured using the specific supplies, tools and people available to this factory.

While no two factories will be identical (even identical factories aren't identical the moment they take on workload), we should expect that the types of operations performed in the ingestion process would be similar, and typically be composed out of existing programming, possibly with factory-specific parameter values. This programming is in the form of Apps For Works functions.

The OPM Ingestion process starts with as instance of an [Apps For Work Manager](A4W-Managers) subclassed to notice registering Apps-For-Work and push them through the Ingestion Process, which meas successively applying [Apps-For-Work Functions(Function-Parts-and-Apps-For-Work) to alter the content of the garments required to be manufacturing.

These functions are currently OPM specific functions, but this in the place in the process where third party Apps4Work functions would get inserted.

For example, imagine that a Garment carries the semantic for a Part within the garment that "This part is a collar". Collars can either be made on a Collar machine, or can be sewn from parts. A given factory instance may or may not have a collar machine, and one collar machine might require different instructions from another collar machine. An enterprising App programmer might create an A4W that decomposes the "Collar" into the pieces and seams that are reuired to make the collar; another might construct the specific instructions to operate a specific type of collar machine.

These Apps would be executed in the ingestion process driven by OPM's [Apps For Work Manager](A4W-Managers).

In the current implementation of the [OPM factory's software](OPM-Software-Structure), in which the operation control of the manufacturing is performed by SQL programming, the end of the OPM managers ingestion process is to pass the JSON of the final A4W to SQL. The JSON represents a complete but static (unchangeable) representation of the garment to be manufactured.

The general information flow in OPM is

1. Do house-keeping for the new orders. (Record that they exist, due dates, etc.)
2. Manu Explosion. An Manu is the unit of manufacturing. It represents that pieces that will go into one tote and the beginning of the manufacturing process. The degenerate case is that a manu is equal to a item for sale that the customer purchased in an order, but the general case is that she ordered several different items, is various quantities, and for items rather are composed of several garments (eg. a pants suit is a jacket and pants), that are composed out of multiple fabrics (which, obviously, can't be cut out the same roll of cloth, and therefore will initially go into a different totes). The manu explosion "explodes" the order into a manu for each case.
3. Product Specification translation. 
4. Pre-manufacturing testing
3. Manufacturing Planning. Given the set of all Manus that have not started manufacturing, the server plans that relative priority for manufacturing them. The prioritization is:
    1. Promised Completion Date/Time.  For the On Demand Business this is always the number one priority. If the system isn't delivering product on or before the committed time, it isn't an On Demand Business. But there are two important additional considerations that prevents the prioritization being simply FIFO.
        1. The promised Completion Date/Time can be (and almost invariably will be) quantized.




> fixme. more?