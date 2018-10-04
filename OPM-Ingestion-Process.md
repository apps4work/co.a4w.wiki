The purpose of the [OnPointManfacturing Factory](On-Demand-Manufacturing-Factory) is to manufacturer garments represented as a [Digital Product](The-Digital-Product), and more specifically the file format we call an [App-For-Work](Apps-For-Work).

The content of the A4W that is delivered to an On Demand Factory should not be specific to the particular factory it is delivered to. The ingestion process is the set of steps translating from what the product should be into how this particular product should manufactured using the specific supplies, tools and people available to this factory.

While no two factories will be identical (even identical factories aren't identical the moment they take on workload), we should expect that the types of operations performed in the ingestion process would be similar, and typically be composed out of existing programming, possibly with factory-specific parameter values. This programming is in the form of Apps For Works functions.

The OPM Ingestion process starts with as instance of an [Apps For Work Manager](A4W-Managers) subclassed to notice registering Apps-For-Work and push them through the Ingestion Process, which means successively applying [Apps-For-Work Functions(Function-Parts-and-Apps-For-Work), in a sequence specified using [Part piping](Function-Part-Piping)  to add content to the A4W that is needed to manufacture the garment in this particular factory at this time.

These functions are currently OPM specific functions, but this in the place in the process where third party Apps4Work functions would get inserted.

For example, imagine that a Garment carries the semantic for a Part within the garment that "This part is a collar". Collars can either be made on a Collar machine, or can be sewn from parts. A given factory instance may or may not have a collar machine, and one collar machine might require different instructions from another collar machine. An enterprising App programmer might create an A4W that decomposes the "Collar" into the pieces and seams that are reuired to make the collar; another might construct the specific instructions to operate a specific type of collar machine.

These Apps would be executed in the ingestion process driven by OPM's [Apps For Work Manager](A4W-Managers).

In the current implementation of the [OPM factory's software](OPM-Software-Structure), in which the operation control of the manufacturing is performed by SQL programming, the end of the OPM managers ingestion process is to pass the JSON of the final A4W to SQL. The JSON represents a complete but static (unchangeable) representation of the garment to be manufactured.

The general information flow in OPM is

1. Do house-keeping for the new orders. (Record that they exist, due dates, etc.)

2. Manu Explosion. An Manu is the unit of manufacturing. It represents that pieces that will go into one tote at the beginning of the manufacturing process (after cutting). The degenerate case is that a manu is equal to a item for sale that the customer purchased in an order, but the general case is that she ordered several different items, in various quantities, and for items that may be composed of several garments (eg. a pants suit is a jacket and pants), that are composed out of several fabrics (which, obviously, can't be cut out the same roll of cloth, and therefore will initially go into a different totes). The manu explosion "explodes" the order into all of the manus required.

3. Product Specification translation. This translates the external specification of the product into internal specification of the product. The target specification is  whatever is called for by OPM designers and the tools that they used internally from whatever external designers used. In the origins of OPM this required human intervention for a class of product, which creates data needed for production and data for the translation process (which happens without human intervention). The purpose of Apps4Work is, from the manufacturing point of view, to eliminate this manual intervention.

3. Operations compilation. Each manu is attached a list of operations that must be performed sequentially on this particular manu for manufacturing. This defines the particular type of machine and/operator that is required to perform the operation and variable parameters for that operation that are specific to this manu. It does not define the specific machine or operator since that will be chosen in real time, just in time.

4. Pre-manufacturing testing. When the manufacturing process involves the used of software tools that are opaque (have no API at all, including none that can interrogate the tool) the system is forced into brute-force testing by running the step in advance to check for success. Failure of pre-manufacturing testing allows the manu to be put aside while waiting for the humans, and other production to continue.

3. Manufacturing Planning. Given the set of all Manus that have not started manufacturing, the server plans that relative priority for manufacturing them. The prioritization is:

    1. [Order Completion controller](Order-Consolidation). This is special prioritization overriding all other considerations, including manual override, in certain circumstances to prevent the factory deadlocking.

    2. Manual override. This permits the humans who think they know better than the automatic planning to act on their gut. This usually screws things up which prevents further occurrences.

    1. Promised Completion Date/Time.  For the On Demand Business this is always the number one priority. If the system isn't delivering product on or before the committed time, it isn't an On Demand Business. But there are two important additional considerations that prevents the prioritization being simply FIFO and allow other prioritazatin considerations to show throught.

        1. The promised Completion Date/Time can be (and almost invariably will be) quantized. For example, shipment trucks leave the Factory at fixed intervals. All packages leaving the Factory on the same truck are shipped at the same time (Well Duh!), so differences in the promised date/time for two orders that result in the orders being shipped on the same truck are irrelevant. Therefore the promised date/times can be quantized to the times that shipment trucks leave.

        2.On Demand Factory can [base-load](Base Loading On Demand Manufacturing). This results in some proportion of the throughput of the factory having promised date/times that are longer out than "now".

    2. Fabric. It consumes less cloth and less cutting machine time if multiple manus are cut at once. Since I have [yet](On-Demand-Printing-of-Fabric) to find a way to cut blue pieces and red pieces out of the same roll of cloth, we group together manus with same fabric requirement. 

    3. Order. Keeping manus from the same customer order together, other things being equal, reduces likelihood that the [Order Completion controller](Order-Consolidation) will take command.

    4. order group. (which is in effect the unquantized promised date/time). This keeps manus of orders from the same group together, other things being equal.

4. Realtime Manufacturing control. This is, in essence, [this SQL statement](OPM-Software-Structure). But hidden in the details of that statement, primarily in `[a expression for the priority for what is best to do next if there is a choice]` is dynamic scheduling of the factory's work load. The reasons for doing this are:
    1. The availability of equipment and operators.
    2. Optimization of the sequence of operations performed by a machine, in particular, a thread change or other change in operation parameters for the machine that requires set up time, decreases that throughput of the machine and operator. Therefore, other things being equal, it is better to process operations require the same thread or same value of the setup parameter.
    3. Bottleneck management. The business requirement is to operate the factory as efficiently as possible, and human instinct is to observe idles resources and feed them work to do. As usual, human instinct is wrong. You cannot increase the throughput of the factory by feeding work appropriate to underutilized resources. All that does is increase the backlog behind the bottle-necked resources. All focus on increasing the throughput should be on relieving the bottleneck. If possible re-deploy the underutilized resource to help with the bottleneck operations. Given knowledge of the flexibility of the resources this can be done automatically. Though humans, given control, usually deadlock the factory.
    3. Adherence to manufacturing priority. The optimization of work through cutting is largely based on fabric type. Some of the optimization through sewing is based on thread color. Often manus with the same fabric have different threads, especially when thread is used as highlighting, or used to attach contrasting items like buttons or trim. And manus with the same fabric and same thread do not necessary have the same manufacturing priority (eg promised date). And even if all those factors match, they may belong to different orders, and should be completed one order before the other to limit [factory deadlocks](Order-Consolidation).

The difficultly in performing Realtime Manufacturing control in the current, conveyor based, OPM factory is that the PLC doesn't ask the right question. 
The PLC sees at a tote and asks "what shall I do with this tote?". A better question would be "which of the totes that are waiting for operations shall I send to where?". A simple minded server response might to the question asked by the PLC might send a low priority tote to the bottle-necked resource and be forced to send the next tote, which might be high priority and require the same resource to the wait list.

It is obvious that an [autotote](Chapter-x-Autototes) implementation would not have that problem. The server would know that it has a crowd of autototes waiting for work, and would send the one that it chose to the workstation that it chose. The PLC can't do that because it can only see the one tote that just passed under the reader and it can only route that one tote.

But programming can fix this, not unlike how programming turns "pull" protocols into "push" protocols.

The server maintains a list of the manus, and the totes they are in, that are "in play". 
It determines among them the importance of getting their work done. It has operational parameters which are the number of totes that it can keep on the conveyors without deadlocking or crashing (the extreme limit) and without degrading performance (the practical limit) and without starving the machines (the lower limit). 
It identifies the totes up to the practical limit that are the highest priority. 
Lower priority totes are not dispatched to do work, but are side lined. 
Before the total number of totes gets to the deadlock limit it discards low priority totes send them to the inactive tote store. 
It tracks high priority totes in case they get lost (humans!), or otherwise stuck in the system. 
It also closes entry of new work into the system to prevent overload or deadlock, but will open entry if a high priority manu is stuck behind the gate, as might happen to honor human designated priorities or for [Order Completion](Order-Consolidation) to prevent deadlock.
This may cause a flood of low priority manus to come in also, but they not will be dispatched for work, and likely will be sent straight to the inactive queue.

Before the number of totes that are in play falls below to operation minimum, the system calls for the next higher priority totes to be released from the inactive store.
In the current OPM implementation the entry to and exit from the inactive store requires human intervention and is therefore error prone. 
(By definition, since the system is calling for action when it cant keep the totes in a mechanically controlled state).
Typical human failure modes are
1. Not doing the action when called for.
2. Removing the wrong tote
3. Replacing the wrong.
4. Unable to find the right tote.

The first is mitigated by alerting the humans, with an escalation path, and then, of necessity, handling the cascading overload of the system which will in due course, at its limit,  stop all production. That will be noticed.

The second is mitigated by sending the totes to a unique place and stopping them there. 
And it is corrected by the system noticing the absence of a high priority tote.

The third is fail-safe. A lower priority that is placed on the system, will to back to the active store.

The system can provide only limited help for the fourth human failure mode. 
It can report to the human where the tote was last seen and last sent to. 
This helps especially if it was not sent the inactive store. 
But the inactive store is necessarily human organized and cannot be seen by the system.
The system can assist the organization, by for example, instructing the human to put inactive totes in named piles and to retrieve the whole of the pile by name, using the fail safe behavior.


It considers


> fixme. more?





























***
[Prev: OPM-Software-Structure](OPM-Software-Structure) \| OPM-Ingestion-Process \| [Next: Order-Consolidation](Order-Consolidation)  
Referenced by  [Apps-For-Work](Apps-For-Work) | [_book](_book) | [Contents](Contents) | [index](index) | [On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory) | [OPM-Software-Structure](OPM-Software-Structure) | [Order-Consolidation](Order-Consolidation) | [The-Digital-Product](The-Digital-Product)  

