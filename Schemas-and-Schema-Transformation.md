
The purpose of a Part is to abstract the access to data - the value and its type. There are myriad of ways and places that data can be found, kept and, updated. That's the job of the Part to do, and to hide it from the consumer of the data.

The Part does nothing about the semantics of the data other than providing the vehicle - Type - from which an intelligent recipient can determine semantics, and, for known case, an object ValueType that can handle known semantics, and a dumb recipient can be protected from some errors.

In general a Part recipient will required the data provided across the Part interface to conform to some Schema. The idea that Schemas will exist, uniquely and universally accepted, for data in utopian. Reality will always be that Schemas sometime exist, sometimes are defined, and might only rarely  be unique.

