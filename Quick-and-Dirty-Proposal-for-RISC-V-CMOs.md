In general, CMO operations have the following parameters:
* what the operation is - flush dirty data, invalidate
* what caches are affected - flush L1 data to L2, to point of unification, flush all to NVRAM
* what range of addresses or cache entries are affected
  * by physical or virtual address: individual cache lines, address ranges
  * by location within cache: individual line by (set,way), entire cache, all of one set, all of one way...

The instructions proposed here differ mostly in how these parameters are provided to the CMO operation:
* implied by the instruction coding, e.g. via the opcode or field within the instruction
* implied by register operands (scalar X registers, possibly one or a few CSRs)

And also according to how instruction restart/resumeability is supported.

[[CMO goals]]

Now, on to the instructions:


This proposal does not have "single cache line" instructions. Certain RISC-V architects wish to not expose the cache line size of any implementation in the instruction set.

This proposal has fixed address range and variable address range instructions.

The generic instruction definition is

CMO.FR.<fixed_range>.<cmo_inst_type>

<fixed_range> 

The fixed address range instructions are defined to "work" on a small number of memory regions, which are power of two sized and aligned, denominated in bytes. The exact number of such sizes is TBD, but is probably something like 64B, 512B, 4KB - i.e. typical cache line and virtual memory page sizes.  "Work" is placed within sardonic quotes, because implementations are allowed to ignore the CMO if the size requested is inconvenient. Because this permission to ignore or treat as a hint would not be good for security, security is not recommended to use these operations, unless it can otherwise determine which sizes are actually implemented.

<cmo_inst_type>

There are more possible types of CMO than can be represented by a small number of instructions




