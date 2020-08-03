spatially parallel vector data paths naturally want to perform  vector-vector operations, such as

VMUL.VV vd.N[i] := vs1.N[i] + vs2.N[i]

(same-width - mixed width is less natural)

However, sometimes we want to do vector-scalar operations


# vector-scalar operations

where the scalar may be in an X register
* VMUL.VX vd.N[i] := vs2.N[i] * rs1

where the scalar may be an immediate 
* VMUL.VI vd.N[i] := vs2.N[i] * imm
  * the size of the immediate may differ by operation, e.g. multiply versus shift counts

Or the scalar may be an element of another vector 
* possibly hardwired to vector element zero
  * VMUL.VS vd.N[i] := vs2.N[i] * vs1.N[0]
* or in general, specifying which vector element 
   * VMUL.VSX vd.N[i] := vs2.N[i] * vs1.N[rs3]
   * VMUL.VSI vd.N[i] := vs2.N[i] * vs1.N[imm5]

often times these .VS forms are really part of a more complex operation such as a matrix multiply or convolution.


# data path trade-offs

Often times the data path is more naturally suited to vector-vector,
so it might be preferred to "splat" a scalar to every element of a vector.

otherwise wires have to cross the entire data pass to deliver the putatively scalar operand

However, splatting and doing vector-vector when vector-scalar would suffice may involve more data movement and bit toggling, e.g. it might waste power, possibly more power than having washed across the data path.

vector-scalar using a scalar register operand involves communication between the scalar register file and the vector register file. This can be problematic, since sometimes those are far apart, possibly even on separate chips (in the bad old days).

sometimes register renaming tricks have been used to track whether a "logical scalar register instance" lives in the scalar register file for the vector register file.



