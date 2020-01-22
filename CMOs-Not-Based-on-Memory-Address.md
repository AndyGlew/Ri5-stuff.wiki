Some applications only need to flush known addresses or address ranges out of their caches. 

* E.g. a JIT code generator may know precisely what instructions it has generated, and conversely which old instructions it has zeroed or overwritten, so it knows precisely what address range needs to be invalidated from a noncoherent I cache.

Other applications don't know the address ranges.

* E.g. security code targeting timing channels may not know what addresses the user program it is switching between has touched. It is unrealistic to flush all possible addresses, O(size of address space).  Such security code only really needs to touch the caches that it is worried about. E.g. in the seL4 example from Gernot Heiser, the microkernel only needs to flush all of the L1 I$ and D$, not the L2.
  * E.g. even security code that is doing its own flushes, e.g. of a lookup table and memory that might provide a cache residency channel, while it might know the size of the lookup table, it also has to flush all other addresses that map to the same sets in the cache as its own data. This suggests a hybrid... That I will go into right now.

* E.g. software coherency management by the operating system for user processes that touch a lot of memory. As in HPC systems.

Reviewers of the early versions of this CMO proposal emphasized that it was important to have such "whole cache invalidates" as well as address range invalidates. In fact, for security, they said address range invalidates were useless.

I had hoped that an address range invalidate that was larger than an entire cache might be optimized to invalidate the cache, not every cache line in the address space. However, other reviewers prefer not to have that optimization.

---

Briefly: the possibility of monolithic instructions like Intel x86 WBINVD and INVD
* WBINVD is typically a microcode scan, and inherently O(number of dirty lines) if not O(number of lines in cache)
* INVD may be O(number of lines in cache), or it may be O(1) complexity if there is a [[bulk invalidate]] operation
O(N) scans that are not interruptible or a problem.


The traditional way of doing efficient, interruptible, non-address range cache invalidates is to do something like

   Read the cache parameters, number of sets, number of ways, from something like CPUID
   FOR s FROM 0 TO number of sets
      FOR w FROM 0 TO number of ways
         flush or invalidate (set,way)

Obviously this has many issues:
* it exposes the microarchitecture 
  * you may need to do this for multiple caches, and all software may not be aware of new caches
  * the very concept of way associativity is questionable in some modern computer architecture work, e.g. skewed associativity
    * skewed associativity does not break things if a loop such as the above is used to invalidate the entire cache
    * but skewed associativity breaks things if the user assumes that it understands the function that hashes address lines to sets within the cache, and tries to be smart and save work by only invalidating particular sets.
* Privilege issues
  * we want to be able to do invalidates in user mode. The above cannot be allowed in general. ... TBD: I must be faster
  * set/way locking

---

# My proposal for non-address range CMOs

  Early in time, near boot
     OS is assumed to have investigated the CPUID cache configuration
     (especially if it were in some format like XML the way I would prefer to be in order to be extensible)

  Early in program
     cmo_handle <-- syscall by user to OS saying "this is what I want to invalidate"
              user may have inspected cache configuration from CPUID
              or OS may have done so, and have heuristics that give user more abstraction


  At point where the CMO is needed
     ...
     regCmoIndex := maximum positive signed integer, E.g. 0x7FFF.FFFF on RV32
     LOOP
         








 