# BRIEF:

I am explicit about the requirements of three different implementations for address range operations - #1 per cache line, #2 trap and emulate, #3 state machine.

I suggest COMPROMISE,
SINGLE_ADDRESS_RANGE( src/dest LO_reg, HI_reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
	input: the address range is [RD, RS1)
	output: RD is updated next lo_address to start at
	rs2 is available for other inputs, like CMO type or memset value
	although I would prefer that the CMO type be in one or a few CSRs,
The main ugliness here is that RD is both a source and destination.
Although Derek will complain about the need for an adder.

I think this makes all three implementation models - #1 per cache line, #2 trap and emulate, #3 state machine - reasonably happy.

There is a minor ugliness in that this approach cannot be used for two address range instructions like MEMCOPY, not without having to update two source/destination registers.  But I can live with that. I like consistency, but it would be better to get consensus about an inconsistent approach than for me to stand up for consistency and get nothing.

---+ DETAIL

I have finally internalized that there are three different things we are trying to do with these CMOs
1)	enable per address per cache line stuff like Derek or Grigorios want to do
2)	allow Andrew and other people who already have CMOs in their system, using custom CSRs or MMIO, who want to trap and emulate, but don't want to have to trap every cache line
3)	possibly allow state machine-based implementations 
a.	which is where my head was
b.	although I am there more for MEMZERO/MEMSET and MEMCOPY than I am for CMOs
c.	and I don't think it needs to be implemented right now. I just think that it would be unfortunate to rule out the possibility of ever doing a state machine implementation, or to make it much more expensive than it needs to be.

For a long time I thought it was just per cache line versus address range. But #2 and #3 have different needs.

#2 and #3 are address ranges, so require single instructions that define an interval either [lo,hi) or [lo,lo+size).  That’s two inputs, almost certainly register inputs. If you want to have third operand which is a CMO type, it either needs another register, a CSR implicit operand, or it needs to fit in the instruction encoding.  

#1 doesn't need to be address range, but could be address range if it is allowed to just take off the first cache line.  This is what leads to the loop:
               LOOP
                               something  CMO( lo, hi_or_count, cmo_type )
                               lo  next_cache_line ( something, lo, hi_or_count )
                               hi_or_count  I just_if_necessary ( something, lo, hi_or_count )
                                              // as Grigorios points out, “something” might just need the actual next cache line 
               UNTIL f_finished(  hi_or_count, … )

#1 (per address per cache line) is naturally unblocking. #1 will always take exceptions like page faults before it has done anything.  
•	The CMO must return "something" that allows the loop to calculate the next cache line
•	The loop must update the interval, lo and/or hi_or_count, as necessary
o	above I have suggested that lo always needs to be updated to the next_cache_line, but elsewhere I have proposed ways that mean that only the count these to be updated
o	i.e. the loop may need to update
	only the low address (Grigorios's non-address range version, my [lo, hi) version
	only the count (my original [hi-nbytes,hi) version
	both address and count (Derek/Andrew’s original   [lo,lo+nbytes) version, assuming starting at low address)

#2 (trap and emulate), will take exceptions and interrupts inside the kernel trap handler that is performing the emulation, inside whatever emulation loop is doing the work. So it doesn't really need to be resumable or restartable.  The exception PC will be a PC inside the trap & emulate handler.
     (Unless the OS wants to do funky things like user level page handlers without down calls. Which amounts to #2 emulating #3.)

For #3 (state machine) exceptions and interrupts will go to the normal kernel exception handler, but the exception PC will be the PC of the address range CMO.  The exception handler will return to that instruction, and will want to pick up where it left off.
•	There is one big consequence:  anything that needs to be updated so that the instruction can pick up where left off must be source/dest.
•	Which basically means that anything that the loop in #1 needs to update must be considered a source/dest operand if a state machine implementation is to be enabled



I would definitely like to enable #3 state machine implementations. Perhaps not right now, but perhaps in the future. Perhaps not for CMOs, but perhaps for ZALLOC/MEMZERO and possibly for MEMCOPY.

I mention MEMCOPY, which involve two address ranges of the same size, as well as the single address range CMOs and MEMZERO, because maintaining "compatibility" between single address MEMZERO and double address range MEMCOPY motivates a particular binding of register operands.  The version that you all seem to dislike, although I suspect it is just unfamiliarity.

I would like to enable #3 state machine implementations as cheaply as possible. Which, to me, means that it would be nice for them to stay in the RISC mentality of only having a single destination register.  As far as I know there are two definitions of single address range operations, but only one definition of double address range operations like MEMSET:
•	single address range like CMOs or MEMSET/MEMCOPY
1.	SINGLE_ADDRESS_RANGE( src/dest LO_reg, HI_reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
	input: the address range is [RD, RS1)
	output: RD is updated next lo_address to start at
	rs2 is available for other inputs, like CMO type or memset value

2.	SINGLE_ADDRESS_RANGE( src/dest nbytes, HI_reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
	input: the address range is [RS1-RD, RS1)
	output: RD is updated to number of bytes remaining
	RS2 is available for other inputs, like CMO type or memset value
•	double address range like MEMCOPY
1.	DOUBLE_ADDRESS_RANGE( src/dest nbytes, FROM_HI_reg, TO_HI,reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
•	input: 
o	RD =nbytes
o	RS2 = start of memory regions to copy from
o	RS2 = start of memory region to copy to
i.e. the intervals are from[RS1-RD, RS1) to[RS2-RD,RS2)
•	output: RD is updated to number of bytes remaining

Any double address range form that starts off with the low addresses must update both of those low addresses if the copy is desired to go from low to high address. 


But I recognize that #3 state machine implementations are deprecated by many in the current RISC-V community.


This suggests COMPROMISE #1, which I repeat
SINGLE_ADDRESS_RANGE( src/dest LO_reg, HI_reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
	input: the address range is [RD, RS1)
	output: RD is updated next lo_address to start at
	rs2 is available for other inputs, like CMO type or memset value
The main ugliness here is that RD is both a source and destination.
Although Derek will complain about the need for an adder.

There is a minor ugliness in that this approach cannot be used for two address range instructions like MEMCOPY, not without having to update two source/destination registers.  But I can live with that. I like consistency, but it would be better to get consensus about an inconsistent approach than for me to stand up for consistency and get nothing.



But mostly I think this makes all of #1, #2, and #3 happy.


There is also a possible "COMPROMISE" #2
next_cache_line  SINGLE_ADDRESS_RANGE( LO_reg, NBYTES_reg )
i.e. SINGLE_ADDRESS_RANGE rd, rs1, rs2
	input: the address range is [RS1,RS1+RS2)
o	per cache line implementations do whatever they want to do on the address the contains RS1
	output: RD is updated next lo_address to start at 
o	the per cache line implementation need only write RD in the instruction
	the per cache line loop will just set aside new values RS1 and RS2 as appropriate the next time around 
o	HOWEVER, because we want to permit #3 state machine implementations, which would require both RS1 and RS2 to be updated
	we might say that ARCHITECTURALLY RS1 and RS2 may be modified, and should not be relied on
•	although in state machine implementations they would be updated appropriately so that exceptions can return transparently
	implementation #2, trap and emulate, might deliberately destroy RS1 and RS2, in a manner compatible with implementation #3,

I put quotes around "COMPROMISE" because it isn't really a compromise. 
•	It is basically giving in to #1. 
•	IMHO it makes implementation #3 state machines much less likely to be built, because it would require them to have to source dest operands.  
•	It is basically using architectural specification craftsmanship and pedantic terminology to try to allow all of #1, #2 and #3.
Furthermore
•	Because per address implementations are likely to be the earliest, it is extremely likely that compilers and programmers will ignore the part of the spec that says ARCHITECTURALLY RS1 and RS2 may be modified, and should not be relied on, because after all it's always nice to have two more registers available.
•	I.e. de facto implementation #1 that writes only RD and leaves RS1 and RS2 unaffected will probably override any architectural definitions
Therefore I cannot really in good faith recommend "COMPROMISE" #2.


Furthermore, although perhaps not unfortunately, in “COMPROMISE” #2 RS2 is not available for other inputs. So if there are more types of CMO than you want to assign specific opcodes or instruction fields to, you need an implicit operand like a CSR. Since I think it is better to have the CMO type in one or a few CSR fields than to have the CMO type in a general-purpose register, this may not be a bad thing. And I recommend having such a CSR (or a few fields) in any case.

