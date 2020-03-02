## Recent
Thursday, March, 2020: the "Converging on Proposals" section below. Pre-Working Group reviews [[Fixed Block Size Prefetches and CMOs]], interruptability definition accepted(?) [[Variable Address Range CMOs]], [[Microarchitecture Structure Range CMOs]].

Soon: RISC-V Foundation Working Group TBD



## Terminology

Briefly: this document, at this time, uses the term "CMO" (Cache Management Operation) generically for operations that have mandatory semantics (like cache flushes for purposes of software managed consistency or security timing channel mitigation) but also operations that have optional semantics (such as prefetch instructions as well as hints that a cache line is no longer needed).  See [[Terminology for instructions that manage microarchitecture state such as caches, prefetchers and predictors]].


## Converging on Proposals

It is eventually necessary to converge on a single proposal. While this proposal may not be final, and different parts may be at different stages of maturity, the links here are to what I believe are the latest and greatest.


## CMO Instruction Formats

* [[Fixed Block Size Prefetches and CMOs]]
  * [[STATUS: almost done?]] 
    * AW OK, most reviewers so far okay
    * Instruction encodings chosen
    * [[Instruction Name Choice]] - my suggestions, but I expect to be overruled
  * SUMMARY:
    * 64 byte fixed size block
    * PREFETCH.64B.R and PREFETCH.64B.W: Memory[reg+imm12], i.e. I–format with RD=0
    * CMO.64B.CLEAN, CMO.64B.FLUSH: Memory[reg], e.g. R–format, but only need one register
  
* [[Variable Address Range CMOs]]
  * STATUS: converging, expect arguments
    * 01-23-2020: reviewers have accepted explanation of register definitions suitable for interruptability, but still think the 2 acceptable definitions are "strange". I am trying to guess which one will be most acceptable.
  * ISSUE: [[CMO-types issue]]: abstraction, efficiency, extensibility

* [[Microarchitecture Structure Range CMOs]]
  * STATUS:
    * Recent
      * 03-02-2020: changes after AW discussion
      * 01-16-2020: reviewers rejected overloading address range CMOs for efficiency :-(
      * 01-20-2020: new proposal [[Non-Address Based CMOs for Abstraction and Efficiency]]
      * 01-22-2020: first SW/OS reviewer okay on concept, hardware reviewer interested but questioning
  * ISSUE: [[CMO-types issue]]: abstraction, efficiency, extensibility

## [[Actual Operations (CMOs)]]  

The section and linked pages above discusses the CMO instruction formats

The page [[Actual Operations (CMOs)]] discusses the actual cache management operations such as:
* CLEAN: write back dirty data, but leave clean data behind in structure
* FLUSH: writeback dirty data, and invalidate all data in structure
* Invalidate Branch Predictors and Prefetchers: e.g. for timing channel mitigation

## Stuff along the way

Some of this stuff along the way will be rejected alternatives, nevertheless preserved, e.g. in case they need to be revived.  Other of this stuff along the way constitutes rationales and explanations, which may be used, rewritten, or reorganized in support of the converged proposal.

TBD: eliminate obviously dated and obsolete stuff, which can always be obtained from the get history, or at least tag it as dated and obsolete with references to the up-to-date stuff. TBD: separate final or near final from historical stuff.

[[Overview of CMO operations]] - why needed, goals, etc.

[[Quick and Dirty Proposal for RISC-V CMOs]]

* [[An even quicker and dirtier summary of proposed instruction encodings for RISC-V CMOs]]
