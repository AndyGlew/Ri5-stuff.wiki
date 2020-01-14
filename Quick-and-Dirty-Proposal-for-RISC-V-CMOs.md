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
