What are the semantics  of whole cache flush operations like CMO.ALL? 

In particular,  an issue that  as inspired much FUD:  what are the semantics of  such whole cache plus operations when a process migration might occur  in the middle,  i.e. when the whole cache flushed operation is not atomic with respect to process migration, or, that matter, interrupts. What does it mean for a whole cache flushed operation to be nonblocking, interruptible, preemptable, migratable?

= CMO.ALL = multiple CBO.IX = 

First,  I like to define the semantics of a whole cache operation CMO.ALL
as being equivalent to a  sequence of her cache operations, CMO.IX,  operating on cache indexes (set/way).

But that just begs the question: what is the semantics of individual CMO.IX?

So I will reverse it:  we have agreed that CMO.IX  is only really useful or meaningful if it invalidates an entire cache:

   CMO.ALL
   ==
   for all entries E in cache: CMO.IX E
   ==
   CMO.IX.L1 0
   CMO.IX.L1 1
   ...
   CMO.IX.L1 nEntries - 1
 
So I will defined semantics of CMO.ALL,  but I will also extend it so that there is a  meaning for each individual CMO.IX

But I will start by talking about the semantics of the "simple" by address at operations, CMO.EA

=  by address CMO.EA semantics =

A per address cache management operation has a fairly simple meaning that people are comfortable with:

:CMO.op.$id EA addr; 
:Performs the operation "op" on the cache $id  or the cache block containing "addr".

It is convenient to say  on the cache $id,  but in reality it might be performed
*  on that cache in isolation
*  on a set of caches,  e.g. caches that are included by it
*  in a coherence domain or subdomain
**  although inclusion is one of the  implementation techniques  for such coherence domain operations -  whether the inclusion is within the cache itself, or in a snoop filter, or a memory directory...
**  there are other ways of implementing coherence domain, such as snoopy buses
**  and we don't necessarily mean the maximal coherence domain including the cache $id,  but possibly a subset,  typically a subtree

If you have multiple such per address cache management operations, they operate on the union of the  cache blocks containing each of the addresses.

Now what does the operation imply?



It would be very convenient if an operation like FLUSH  implied that the  cache block containing the address was invalid after the operation. 
E.g.  in the short instruction  sequence
  CMO.FLUSH.$id.EA addr
  load addr
if we could guarantee that  the next instruction "load addr"  would have caused a cache miss.

Unfortunately, we cannot make such a guarantee in the presence of  aggressive speculation  and prefetching.

An aggressive  microarchitecture might immediately turn around and catch address into $id  after the flesh operations performed but before the next instruction starts executing.

In general, a cache management operation like a flush cannot guarantee that the data is invalid.   it can only guarantee that the data has been flushed.

A flush cannot guarantee that a subsequent instruction will take a cache miss. It can only guarantee that a cache miss will have  occurred after the flush and before the specific instruction has completed.

Many people find this behavior surprising.  Nevertheless, it is characteristic of many modern processors.  I have spent much of the last 30 years explaining this to people, e.g. in Intel's code tuning and operating system  coding guides.

This characteristic of noncausal cacheability  is not present in all processors.   It was not present in nearly all processors before the  1990s.   In processors that do not do speculative execution or  Prefetching. It is not present in processors that have speculative execution, but which do not allow speculative cache misses or  hardware prefetches.   insert and special cases you can make such guarantees -  e.g. if the address "addr"  that is flushed, is marked idempotent so that speculative execution and prefetching is not allowed.   but in general, if your ISA permits noncausal cacheability ( perhaps with some restrictions),  speculative execution and aggressive prefetching,  cache flushes do not implied the data is invalid when you next look at it. It only implies that the data has been flushed in the meantime.

This is standard  stuff.  It should not be surprising to people familiar with caches, speculative execution, and prefetching,  although as I note some microarchitectures and even models of speculation permit  stronger definitions. Nevertheless, many people continue to find it surprising.
(TBD:  notes about Spectre and CMOs)

=  semantics and the memory ordering model =

To be more accurate,  we should define the interaction of the CMOs with the memory ordering model.   E.g. with respect to observability from other processors.  

TBD:  I will leave that for the moment.


= CMO.ALL semantics - atomic wrt IPM =

IPM = nonblocking, interruptible, preemptable, migratable
(should be NIPM, but IPM  looks better to me for some reason. IMP  would be even better, since this is a discussion like the imp of the perverse).

By "atomic wrt IPM",  I mean that no  interruption/preemption/migration will occur in the middle of the CMO.ALL sequence.
I do not mean that it is atomic from the point of view of an observer  cross the bus.
[[All atomicity is relative]].

OK, so we have the semantics of by address PMO operations CMO/EA defined above: 





