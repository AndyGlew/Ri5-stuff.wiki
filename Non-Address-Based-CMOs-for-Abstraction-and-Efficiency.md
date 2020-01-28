# TOP RANKED PROPOSAL

This is my, Andy Glew's, preferred proposal as of Monday, January 27, 2020-01-27. I prefer it, because it is both the most abstract animals flexible. However, I expect resistance, so have fallback proposals.

# CMO.UR - microarchitecture range CMO

Proposed name: CMO.UR rd, rs1
* register inputs:
   * RS1: a c indicating what CMO is to be performed
   * RD: the [[CMO UR index]] at which to start or resume the CMO
* register output:
   * RD: the [[CMO UR index]] indicating how complete the CMO is


## Interruptable and Partial Progress Supported

[[Instructions that Support Partial Progress]]

Note that the RD register in CMO.UR is both a source and destination register. This permits the CMO.UR instruction to be interrupted, e.g. by an interrupt of priority higher than that of the code running the CMO.UR instruction, and resumed simply returning from the interrupt to the CMO.UR instruction.

## How to encode source/destination for CMO.UR

There are two ways of encoding CMO.UR such that register operand RD is both a source and destination.

1. Single instruction field RD
   * the instruction format contains valid RD and RS1 fields, but no RS2
      * equivalently, RS2 must be register number R0, else [[trap or use for other instructions]]
2. Instruction field RS2 present, required to be the same register number as RD
   * if the register numbers in RD and RS2 do not match, [[trap or use for other instructions]]
 
## CMO.UR loop construct

CMO.UR is expected to be used in a loop that looks like

~~~~~
   reg_for_cmo_descriptor := ... see [[CMO descriptor]] ...
   ...
   reg_for_cmo_index := 1<<(XLEN-1)-1
   LOOP
      CMO.UR RD:reg_for_cmo_index, RS1:reg_for_cmo_handle
   UNTIL reg_for_cmo_index <= 0
   
   IF reg_for_cmo_index = 0 THEN
       ... completed successfully...
   ELSE
       ... reserved for possible future error indications...
~~~~~

## [[CMO descriptor]] - what is affected

See [[CMO descriptor]] for an explanation of how the CMO instructions, and this instruction CMO.UR in particular, specify which caches and branch predictors and other microarchitecture state should be managed.  

Suffice it to say that a single CMO.UR instruction is able to perform invalidations and/or cache flushes of multiple caches in the same CMO.UR loop construct. This is accomplished by the [[CMO UR descriptor operand]]

## [[CMO UR index]]

### Traditional microarchitecture cache invalidation loops in the past

Many computer architectures can invalidate a cache in time proportional to the number of entries within the cache using a code construct that looks like the following:

~~~~~~
   FOR S OVER ALL sets in cache C
      FOR W OVER ALL ways in cache C
           INVALIDATE (cache C, set S, way W)
~~~~~~

Note that not all microarchitecture data structures have the associative (set,way) structure. We might generalize the above as

~~~~~~
 FOR E OVER ALL entries in hardware data structure HDS
     INVALIDATE (hardware data structure HDS, entry E)
~~~~~~

If multiple hardware data structures need to be flushed or invalidated one might do something like the following

~~~~~~
  FOR H OVER ALL hardware data structures that we wish to invalidate
    FOR E OVER ALL entries in hardware data structure HDS
       INVALIDATE (hardware data structure H, entry E)
~~~~~~

Without loss of generality we will assume that if a hardware data structure has an O(1) bulk invalidate, that it is handle as above, e.g. that the "entry" for the purposes of invalidation will be the entire hardware data structure.  Similarly, some hardware data structures might invalidate for entries, e.g. all of the lines in a cache set, at once.

Portable code might be able to determine what hardware data structures it needs to invalidate by inspecting a [[system description such as CPUID or config string]]. However, it may be necessary to invalidate the hardware data structures e.g. caches in a particular order. E.g. on a system with no cache coherence, not even hierarchical, it may be necessary to flush dirty data first from the L1 to the L2, then from the L2 to the L3, ... ultimately to memory. 

### CMO.UR abstracts and unifies microarchitecture cache invalidation loops

CMO.UR and the [[CMO UR index]] abstract such microarchitecture dependencies as follows:

There is no need to loop over various caches and other hardware data structures.  The [[CMO.UR loop construct]] loops over all hardware data structures and all entries in those hardware data structures as needed.

~~~~~~
   reg_for_cmo_index := 1<<(XLEN-1) - 1   // maximum positive signed integer
   LOOP
      CMO.UR RD:reg_for_cmo_index, RS1:reg_for_cmo_handle
   UNTIL reg_for_cmo_index <= 0
~~~~~~

For any particular CMO (as specified by a [[CMO descriptor]]) all of the various hardware data structures, caches are combined into the same [[CMO UR index]] space, which is a subset of the positive integers of length XLEN.  

For example:
     
| CMO UR index  | Description |
| ------------- | ------------ |
| 1<<(XLEN-1)-1 | maximum positive integer, RD input value at start of CMO loop construct |
| | unused - CMO.UR skips over |
| ** L2$ ** | 16-way 64M L2 D$ / 64B lines => 2^20 = 1M entries 
| 1FFFFF | L2$ entry #1M-1, i.e. set #16K-1, way #15
| ... | ... other L2$ entries ... |
| 1.0000 | L2$ entry #0, i.e. set #0, way #0
|  | unused - CMO.UR skips over |
| ** L1 D$ ** | 8-way 32K L1 D$ / 64B lines => 2^9 = 512 entries 
| 21FF | D$ entry #511, i.e. set #63, way #7
| ... | ... other D$ entries ... |
| 2001 | D$ entry #1, i.e. set #0, way #1
| 2000 | D$ entry #0, i.e. set #0, way #0
|  | unused - CMO.UR skips over |
| ** L1 I$ ** | 4-way 16K L1 I$ / 64B lines => 2^8 = 256 entries 1000H 
| 10FF | I$ entry #255, i.e. set #63, way #3
| ... | ... other I$ entries ... |
| 1001 | I$ entry #1, i.e. set #0, way #1
| 1000 | I$ entry #0, i.e. set #0, way #0
|  | unused - CMO.UR skips over |
| 0 | final value if CMO.UR completes successfully |
| <0 | reserved for error reporting |

I.e. each hardware data structure is allocated a range of indexes in the [[CMO UR index]] space. The [[CMO.UR loop construct]] loops over the indexes from largest possible to smallest. Therefore, the order of the flushes or invalidations is implied by the index range allocation.

~~~~~~
   reg_for_cmo_index := 1<<(XLEN-1) - 1   // maximum positive signed integer
   LOOP
      CMO.UR RD:reg_for_cmo_index, RS1:reg_for_cmo_handle
   UNTIL reg_for_cmo_index <= 0
~~~~~~

The mapping of hardware data structures and their entries into the [[CMO UR index]] space is microarchitecture and implementation specific. Portable software should not rely on any such mapping.

The invalidation or flushes desired by any particular cache management operation, as specified by its [[CMO descriptor]], will probably not involve touching all possible [[CMO UR index]].  Therefore, the [[CMO UR index]] traversal for any particular [[CMO descriptor]] may skip - e.g. in the above example, if one desires only to invalidate the instruction cache, one would skip the ranges for the L2 in the L1 data cache. An alternate implementation would be to create a different mappings of CMO UR indexes to hardware data structure entries for different CMOs.

At the very least, CMO.UR will skip from the starting value 1<<(XLEN-1)-1 to the largest [[CMO UR index]] value defined for the requested operation. It is also expected to skip CMO UR index values when the hardware data structures are not allocated contiguously within the CMO UR index space.

## CMO UR indexes should not be created out of thin air

Software invoking CMO.UR should not create arbitrary CMO UR indexes "out of thin air".  

The index values should only be as obtained from the [[CMO.UR loop construct]]

   reg_for_cmo_index := 1<<(XLEN-1) - 1   // maximum positive signed integer
   LOOP
      CMO.UR RD:reg_for_cmo_index, RS1:reg_for_cmo_handle
   UNTIL reg_for_cmo_index <= 0

Invoking CMO.UR with input register (RD) index values that were not as obtained from the sequence above is undefined.
* Obviously, if invoked from user code there must be no security flaw. Similarly, if executed by a guest OS on top of a hypervisor.
* It is permissible for an implementation to ignore CMO UR index values that are incompatible with the [[CMO descriptor]]

If the software executing the [[CMO loop construct]] performs its own skipping of CMO UR indexes, the effect is undefined (although obviously required to remain secure).  In particular, it cannot be guaranteed that any or all of the work required to be done by the [[CMO.UR loop construct]] will have been completed.

Note: the loop construct can be interrupted and restarted from scratch. There is no requirement that the loop construct be completed.

A thread might migrate from one CPU to another while the CMO loop construct is in progress. If this is done it is the responsibility of the system performing the migration to ensure that the desired semantics are obtained. For example, the code that is being migrated might be restricted to only apply to cache levels common to all processors migrated across. Or similarly the runtime performing the migration might be required to ensure that all necessary caches are consistent. [[(see issue)|ISSUE: process migration argues for whole cache invalidation operations and against the partial progress loop construct]]. 

ISSUE: should it be legal for software to save the indexes from a first traversal of this loop and replay them later?
* Certainly not if the operation as specified by the [[CMO descriptor]] is different from that for which the indexes were obtained.
* I would like to make it illegal overall, but I can't CNP practical way to do this. 


## Errors during CMO.UR

CMO.UR's output register RD is set to zero on successful completion of the operation. 

Negative values for CMO.UR's output register RD are reserved to indicate possible errors. At this point in time (Monday, January 27, 2020-01-27), no such errors are defined. Any errors encountered while performing CMO.UR (e.g. on correctable errors in a cache tag) should be reported using normal [[RISC-V hardware error reporting]] mechanisms (e.g. [[machine check]] exceptions).

Rationale: it is probably best for CMO.UR to use normal [[RISC-V hardware error reporting]] mechanisms, such as immediate and/or deferred machine check exceptions, and/or recording error status in CSRs.  However, it is possible that some CMOs may be used in situations where normal error reporting is either not available or is inconvenient. It is straightforward to reserve negative values to indicate possible errors when the instruction is created. It would not be possible to retroactively change the definition of the CMO.UR instruction to do such error reporting if there were no such reserved values.

Note: unfortunately, such error reporting can not be performed for the memory address range based CMOs, CMO.FR, since there RD return value can assume all permissible values as it is an excellent address.  














