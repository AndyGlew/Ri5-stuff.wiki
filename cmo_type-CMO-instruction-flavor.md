There are more possible configurations of caches than are conceived of by computer architecture textbooks. E.g. number of I/D/unified levels, inclusive/exclusive/neither, virtual/physical, etc.  Let alone prefetchers, victim choosers (LRU), etc.

In general portable software does not want to need to know about cache microarchitecture details.
But sometimes software needs to, or benefits from, knowing microarchitecture details.
* performance: 
  * "I probably don't need this data again, so you might as well get it out of the cache" 
  * vs "this loop nest has one operand that fits in a 32K L1$, and one that doesn't fit in a 4MB cache,
        so use LRU for the first and MRU for the second"
* power management:  
  * "I am putting the whole system to sleep and will not be retaining data in the caches, so flush all data to battery backed up DRAM" 
   * vs "I am powering off CPU core #1 but not #2, so flush all dirty data in the caches that will be powered off"
   * vs "I happen to know that I can power off the L2$ and still operate the L1$ and the L3$, so do that"
* security
   * "flush/invalidate/reset all possible microarchitecture state that might be a timing channel"
   * vs "I am using way partitioning to isolate users in the large L2$, so flush the L1$ completely but do not topuch the L2$"

