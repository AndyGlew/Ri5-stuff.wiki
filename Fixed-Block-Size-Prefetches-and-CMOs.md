Not really: [[STATUS: almost done?]]  This refers to the technical concepts, but NOT to this wiki page. Which as of 2020-01-23_Thursday_17h01 is just random clippings from two pages where meeting notes were taken, that have not yet been organized.

Briefly

Prefetch-R 64B <-- doable <-- AW: ORI with RD=R0, i.e. M[rs1+offset12]
Prefetch-W 64B <-- doable <-- AW: ANDI with RD=R0, i.e. M[rs1+offset12]

D1-Clean-to-L2 64B 
* OR format with RD=R0, RS2=R0
* "clean" 
  * write dirty back, 
  * keep clean copy of all lines in cache, both originally dirty and clean 
D1-Flush-to-L2 64B ,
* OR format with RD=R0, RS2=R0
* "flush" 
  * write dirty back, 
  * invalidate all lines in cache, both originally dirty and clean

The names "D1-Clean-to-L2" and "D1-Flush-to-L2" are just placeholders.

The intent is that dirty data be flushed to some cache level common or shared between all or most processors of interest. E.g. if all processors share the L2, flush their L1s to the L2. If all processors share and L3, then flush their L1s and L2s to the L3. And so on. Obviously, exactly what level flushes done to depends on the cache hierarchy and platform. 

(More precise control is found in the variable address range CMOs. We do not want to spend all of the increasingly scarce instruction encodings to encode all hypothetically desirable prefetches and CMOs in the instruction format that touches Mem[reg+imm12]. Some other instructions use register operands to allow more prefetch and CMO types.)

* Page Fault: NOT taken.
  * The intent is that loops may access data write up to a page boundary beyond which they are not allowed, and may contain prefetches that are an arbitrary stride past the current ordinary memory access. Therefore, such address range prefetches shall be ignored. 
    * => Not useful for initiating virtual memory spots from disk, copy-on-write, etc.

* Debug exceptions, e.g. data address breakpoints: YES taken.
* ECC and other machine check exceptions: taken?
  * In the interest of finding bugs earlier.
  * Although this is somewhat incompatible with allowing these prefetches and CMOs to become NOPs

====

### Crap not yet cleaned up

AW OK, most reviewers so far okay

Instruction encodings chosen

Instruction Name Choice - my suggestions, but I expect to be overruled




64 byte fixed size block
* *NOT* necessarily cache line size

PREFETCH.64B.R rs1,offset12


and PREFETCH.64B.W: Memory[reg+imm12], i.e. I–format with RD=0
CMO.64B.CLEAN, CMO.64B.FLUSH: Memory[reg], e.g. R–format, but only need one register


Prefetches Base Requirement, fixed block size PREFETCH.FSZ.(rs1,imm12), I-fornat

Prefetch-R 64B <-- doable <-- AW: ORI
Prefetch-W 64B <-- doable <-- AW: ANDI
AW: wants to only implement one block size, AW: not uarch dependent AW: not very many I-formats

Prefetch-R 256B
Prefetch-W 256B
Then there is a long tail - other block sizes, "non-temporal hints", etc., fetch into L2 but not L1, etc. But 4 is a good start, assuming that the encodings are scarce.

==> MINIMUM: Base: 4 load-like I-format prefetch instructions, fixed block size.

AW: ? only use fewer imm bits

Push-outs Base requirements, fixed block size CMO.FSZ.(rs1,imm12'), S-format Push-outs Base requirements, fixed block size CMO.FSZ.(rs1), S-format

D1-to-L2
D1-Clean-to-L2 64B <-- write dirty back, keep clean copy AND R-form, RS2 must be zero

D1-Flush-to-L2 64B <-- write dirty back, leave invalid for all lines, both originally dirty and clean OR R-form,

where I say "D1" to emphasize that this cleans/flushes the data L1$. No effect on I$.

D1-Clean-to-L2 64B
D1-Flush-to-L2 64B
D1-Clean-to-L2 256B <-- no
D1-Flush-to-L2 256B <-- no



See [[An even quicker and dirtier summary of proposed instruction encodings for RISC-V CMOs]]
