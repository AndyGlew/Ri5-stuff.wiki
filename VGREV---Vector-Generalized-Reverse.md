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