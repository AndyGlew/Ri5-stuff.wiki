# Vector generalized reverse instruction(s) summary

~~~
vgrev.vi vd,vs2,uimm,m
~~~

No: vector-vector `.vv`, or vector-scalar forms `.vs`, `.vx`

Overall, this is the vector version corresponding to the B-extension
generalized reverse instruction family, `grev` - although we propose
only to support the vector equivalent of `grevi`, with the control
operand in an immediate, not the vector equivalent of `grev` with the
control  operand in a register.


# vector-vector single width generalized reverse
~~~
vgrev.vv vd,vs2,uimm,vm
~~~

## Functional notation

I'll use my notation, since the V-spec doesn't consistently use a
notation to describe functionality. (Eventually this will be SAIL, but
need the V-spec in SAIL first).

~~~
vd.sew[i] :=  generalized_reverse( sew, vs2.sew[i], uimm ) if vm[i] else vd.eew[i]
~~~

where EEW = the effective element width.  (Being explicit about
EEW here, because some of the variants below might differ in their
handling of SEW and EEW.)

TBD: V spec  says that it is an implementation option as to whether mask 0 leaves unchanged or zeroes.  I'll leave that out for now.

## Generalized reverse operation

~~~
uint_t<width>
generalized_reverse(
        unsigned const width,
	uint_t<width>_t data,
	unsigned control
)
{
    tmp := data
    for i from 0 to width-1 do
        pow2i := 1<<i
        for j from 0 to width/pow2i/2 do
	     swap( tmp.bits[pow2i].[2*j], tmp.bits[pow2i].[2*j+1] )
    return data
}
~~~

~~~
swap( a, b )
{
    tmp := a
    a := b
    b := tmp
}
~~~

TBD: versions in C or SAIL that may be more familiar notation

Note that the above implies that  bits of the immediate beyond SEW are ignored.

# Other forms - IMHO optional

## vector-scalar/imm single width generalized reverse

GLEW OPINION: not really worth spending the instruction encoding space on.

~~~
# vector-vector single width generalized reverse
# vd[i] = generalized_reverse(sew, vs2[i], vs1[i]) if vm[i] else ...
vgrev.vv vd,vs2,rs1,vm

# vector-scalar single width generalized reverse
# vd[i] = generalized_reverse(sew, vs2[i], rs1) if vm[i] else ...
vgrev.vx vd,vs2,rs1,vm
~~~


# Supported Reversals

Implementations/profiles are not required to support all reversal patterns

immediate Bits Hi .. Lo (0)

...000111  => reverse bits in 8-bit byte vector elements

...011000 => reverse byres in 32-bit vector elements

...111000 => reverse bytes in 64-bit  vector elements

 



# Rationale

* VGREV.I only, control/mask in immediate, because that's mostly what we need

* VGREV With control/mask in a register a friend, because nobody's asked for it yet, and were trying to save up code space

GLEW COMMENT: minor concern should have the ability to do GREV for 128 bit vector elements?
it's not just the crypto likes 128 bit vector elements.
128 bit data is pretty common in graphics, e.g. 4×32 bits WXYZ or RGBA.
128 bit is pretty much the smallest 2D tile you can have, 2 x 2. (remember my "novel" approach in AES?)
It's also pretty common in numerical, if only because so many machines have 128 bit SIMD.

on the other hand, it hardly seems worthwhile doubling the number of encoding points just to support
1.111.000
reverse bites in 128 bits
using the immediate mask

I suppose this is a good reason why so many systems don't provide all immediate mask combinations for generalized reversals.
Whereas it doesn't cost anything to make a generalized reversal where the control mask is in a register look pretty.

Anyway, if there's any hint that people would like reverse bites and 128 bits, I would be tempted to provide

VGREV.VI with a five bit immediate mask, which gets you all the way up 32 bits, and 
VGREV.VX with control mask in a register operand, which I suppose gets you up to 2^64 !!!

GLEW COMMENT: another reason to provide VGREV with the control/mask in a register - that would allow a single binary work on both big endian and little endian systems.   You do a query, put the endian type in a register, and then use the same code. Lacking something like VGREV.VX, you would either have to use an if statement, or link with different libraries, or give up on having the same binary.

(However, I have also espoused a byte reversal that says "convert data from whatever datatype I say it has (big/little) to the type of the current machine". Krste points out that corresponds to a BSD library calls like htobe32 and be32toh.)

VGREV.VV is overkill, and again is not highly demanded. Although probably like the VROT.VX vs VROT.VV, the data path probably supports VGREV.VV more naturally than it supports VGREV.VX. 

See [[vector-vector versus vector-scalar - VV vs VX vs VI vs VS]].
