A manufacturing production line is a pipe: a series of operations done in a particular order.

>fixme draw diagrams

 a>b>c>d>e  _(fixme: draw nicely)_

In long run manufacturing the production line is set up at the beginning of a long run

for long run #1

 a>b>c>d>e _(fixme: draw nicely)_

for long run#2, the operations are re-arranged: customizing and/or omitting or/and changing the order of operations.

  a>D>b>e _(fixme: draw nicely)_

In On-Demand manufacturing the "design run length" is one. The rearrangement happens between each unit manufactured, so it is not practical to physically re-arrange the operations. Instead we have a physical topology equivalent to 

 
![pipeline](images/OnDemandOperations.png)

where is the Recirculator R  is able to route work to an Operator/Operation. This means that the production line as seen by any work item may be different for each succession item, without any actual physical changes to the production line.

btw, It is tempting the believe that you know in advance the beginning and ending on the production line. eg. garments start at Cutting, may be going to "Parts" first, and then go into the variable production system and finish with Quality Assurance and then at Shipping. You would be more  90% right, which in an automated system is the same as being 100%. Routing back to sewing and to cutting happens in exceptional situations. Exceptional situations happen every day.

A production pipeline is a fragile engine. It requires each part of the pipeline to work at the nice speed. No work at an operation can be performed until the previous work has done.

It's nice to believe that if one operator works faster the production line would produce more. It is not true. But the reverse is true: if one operator slows down the entire production slows down. The production line works at the speed of teh slowest operation: the bottleneck. Relieving the bottleneck by adding capacity for that operation increases teh production. Adding capacity any where else has no effect on production and is a waste of resources. Of course relieving a bottleneck just moves the bottleneck to another part of the pipeline. The ideal pipeline has both no bottleneck and bottlenecks everywhere - it is "balanced". (Which gets back to if one operation slows down everything slows down).

Operations have buffers. A stock of work ready to do - the output from the previous operation. 
[The Recirculator also has a buffer, which is effectively shared between all operations.](On-Demand-Pipeline-Buffers)

It is tempting to believe that these buffers and the branches and alternatives created by the Recirculator exempt the production line from the laws of pipelines. They do not. But they make them more complicated.

A linear pipeline without buffers obeys "what comes out is what goes in". What gets completed is what got started a fixed time ago.   Buffers permit a short-term limited deviation from the rule, but the rule applies absolutely over a period. You can start work faster than you complete it until all the buffers are full. You can finish work faster than you start it until you deplete all the buffers. The buffers cannot be more than full or less than empty. The average output over time T is exactly equal to the average input over that period a fixed interval earlier. T is B/N where B is the size of the buffers and N is the rate of completion through the pipeline. This is the "average Pipeline rule"

The branches and alternatives created by the Recirculator do not change the fact that each work item is in a pipeline of operations. The recirculator creates more opportunity to relieve bottlenecks (automatically) when there are alternatives (eg two operators who do the same job), but that does not break the pipeline rule - it just makes it more complicated to manage.

The pipeline rule does not just apply to individual work items; it also applies to groups of items. And it is true regardless of any meaning to the grouping. If you randomly label input items "A" and "B", the the "A" group of items will obey the average pipeline rule on their own. The average rate of A items going in will match the rate of A items coming out.

The relevant example is order consolidation. If the items belong to an order that will be shipped together, so that the items are not considered complete until all the items in the order are complete, the "orders" obey the average pipeline rule: the rate of orders being completed is the rate of orders being started. To be more precise, the rate of orders being completed (i.e. ready ship) is, on average, the rate at which **the last item of orders** is started. (Consider the "last item" being like group "A").

Note that in the RBT calculating the averages gets a bit hairy. For example, unlike a simple linear pipelines, items in RBT can overtake.  We may start item A and then B, but it possible that B will be complete before A. This means the TAT for the order of A and B is better if the slower item is started first. This is important if TAT is important. It is also important because items consume buffer space - at least at the end while waiting for the rest of the order.

An RBT system can have **multiple bottlenecks**.  A simple linear pipeline can be balanced (every operation has equal loading), or bottlenecked (one operation is running slower than the rest, and slowing the pipeline down to its speed), and there's coincidental case of more than one operation the exact same speed that's slower than the rest. But an RBT system can have multiple non-coincidental bottlenecks because the products flowing through the RBT system have differnt paths. If some products are

 a>b>c>d>e _(fixme: draw nicely)_

and some are

  a>D>b>e _(fixme: draw nicely)_

then 'c' might b the bottleneck for the first set, but obviously cant be the bottleneck for the second set.

It is possible, for example, that 'c' is the bottleneck for producing the first set, "D" is the bottleneck for producing the second set, and 'b' is the bottleneck for the total factory production.

Manufacturing "1-off" has costs - the set up of machines for the specific product. In "long Run" this same setup cost is amortized across a large number of pieces to the point it is negligle. In On-demand manufacturing, the amortorizatin can be in between. An On Demand product may be unique but its button holes may the same as a large number of other unique products. This means the scheduler (and the recirculator) can conspire to send products to the button-hole machine that do not require the machine to be re-configured for each product.  The biggest gain in amortization is going from 1 to 2 - it halves the unit cost - it's all diminishing returns thereafter.

Therefore the RBT can optimise production by choosing when to start items and how to sequence operations.

However the [full use of capacity and on-demand manufacturing are antithetical.](Utilization-vs-On-Demand)






















































































***
[Prev: On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers) \| On--Demand-Pipeline-Math \| [Next: Humans-in-Automation](Humans-in-Automation)  
Referenced by  [_book](_book) | [Contents](Contents) | [index](index) | [On-Demand-Manufacturing-Factory](On-Demand-Manufacturing-Factory) | [On-Demand-Pipeline-Buffers](On-Demand-Pipeline-Buffers)  

