On linear pipeline it is only possible (or at least only practical) to have buffers _between_ operations. The output from operation b can be stored in a buffer that is the input queue for operation c. In the RBT system it is practical, (and may be cheaper) to have a buffer that is shared by all operations. The Recirculator can "hold on to" a work item in its buffer until it is ready to be sent to an operation.

The advantage of a dedicated input queue for an operator is
1. No matter what happens to the rest of the system there is work available for that operator to do, at least until the queue is depleted.

1. The visible presence of a backlog of work is thought to be motivating for human operators.

1. In the case of a conveyor implementation, the hardware to make a physical queue is an unpowered passive dead-end section of conveyor, which is cheaper than an active powered section of conveyor.

The disadvantage of a dedicated input queue are

1. The production total TAT is increase by a factor equal to the average queue length. If the average queue length is 4 (say a 5 capacity queue aggressively replenished), then the total turn round for the manufacture of an item is 5 times what it would be without the queues. 80% of the end-to-end time would be spent waiting in a queue. If the average length is only a little over zero (by replenishing the queue just-in-time) most of the end-to-end manufacturing time would be actually manufacturing the item. Whether the increases TAT is important depends on the business model of the Factory. It always implies an increase in WIP (and therefore working capital). In the most complicated case, TAT made only matter at certain times. For example if the customer commitment is to ship the product in today's (only) Fedex pickup, and increased TAT only matters if increases the TAT of item beyond the Fedex. This can be managed by the system intentionally depleting input queues (and therefore decreasing TAT) as the shipping deadline approaches.

1. An operator who is motivated to work harder by a visible backlog of input does not increase the production of the factory; it increases the backlog of the next operation. Only if every operator works faster does the production of the factory increases. A more directly relevant visible motivating fact would be the operators output queue. An operator whose output queue is empty is potentially actually slowing down the total production. While a visibly full output queue would correctly indicate  that operator could take a bathroom break or help out an overloaded colleague without impacting the production of the factory.

1. Using a physically unchangeable fact to communicate a message is extreming high risk. If the operator interprets a full input queue as meaning job security and permission to slack off, there nothing you can do about changing the message. If an operator sees a near empty input queue as a premonition of a lack off, there's nothing you can do about the message. Messages should be communicated by a communication that can be changed, not by the potentially misleading or misunderstood interpretation of a physical attribute. For example if the system intentionally depletes input queues as the shipping deadline approaches, and the operators interprets the reduced input queue _as intended_ then they will slow down precisely at the time the business requires them to speed up. (Note that if you intending that a full input means "speed up", then you are *intending* that a non-full queue means "slow down".)


1. The downside of the cheap physical implementation of the input queue is that a decision to send work to that queue is a irreversible commitment. If the machine breaks or gets overloaded, or the operator takes a bathroom break, the system can re-route the work to what has become a better routing decision.

There is more compelling case of a dedicated output queue than a dedicated input queue.

1. It accurately signals the operator a need to produce,
2. If the release from the queue is controlled by the system it is as good a place as any to buffer work for which there is no immediately available destination, and the system could choose to release totes that it did not yet need in order to release ones that it did need. (Assuming it had somewhere else to store that them).

However on the whole conveyor belt dead-ends and dead-beginnings are regretted. In the case just described, there is a potential deadlock if the system has nowhere left to store the "not needed" totes, except in the queue that they are in, but it can't release them because it can't get them back into the "output queue".


The advantages of a shared buffer are:

1. If the structure of the system is such that a work item cannot be removed from an operator input queue, then the recirculator defers the decision of which operator to send the work to as late as possible, for example, to balance work load between two equivalent operators.

2. The whole buffer is shared all operators. This means the entire buffer can be consumed by the backlog for one operation. 
In the absence of visibility that's a problem, but the system knows that fact and needs to make it visible so that the backlog can be addressed. If it is not then it is diagnosed by [pleas for more totes](Pleas-for-more-totes). It means that the production system has a greater tolerance for deviations from the average, although it does not create an exemption from the [laws of pipelines](On--Demand-Pipeline-Math).

The physical implementation of buffer using conveyor system leaves much to be desired. Conveyors are very constraining. They are serial access devices - the order you get the item back is determined by the order you put them in. We use a loop as a buffer, and we use intersecting loops a sorting device. A random access WIP storage device would be much more flexible. [See AutoTotes](Chapter-x-Autototes).


















































































***
[Prev: Levels-of-Automation](Levels-of-Automation) \| On-Demand-Pipeline-Buffers \| [Next: On--Demand-Pipeline-Math](On--Demand-Pipeline-Math)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [Levels-of-Automation](Levels-of-Automation) | [On--Demand-Pipeline-Math](On--Demand-Pipeline-Math)  

