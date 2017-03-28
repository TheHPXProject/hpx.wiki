## Motivation

We are currently reaching the limit of the design of our core runtime library. We are faced with adding more and more features which allow us to optimize certain aspects of the main HPX runtime.

A list of these features (please complete):* A locality can have various ways to communicate with other localities. Communication channels include, but are not limited to:
  * Shared memory
  * Ethernet
  * Infiniband
  * ...

A locality could additionally have more than one network interface which HPX might want to use to increase the throughput of parcels.
In order to support these features, we need to be able to query the localities for its capabilities and preferred way of communication.
This might also include the endianess and bitness of the two communication partners as this would allow further optimizations.

Other things which could be possibly be exposed are:
  * compression on the wire (cpompress payload in parcels to reduce bandwidth requirements)
  * chunking up messages into smaller parcels enabling better network utilization
  * message coalescing, buffering policies, routing policies (this could be action specific)

## Possible entities

  * NUMA awareness: while it is possible to allocate memory on a particular NUMA domain, HPX has currently no means to force executing code working on that memory right next to it.