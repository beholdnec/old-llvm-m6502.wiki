llvm-m6502 can compile many LLVM IR modules to an ad-hoc form of 6502 assembly. Binary code isn't generated yet.

For example, this is a function that adds two 16-bit integers and returns the result:

Input (LLVM IR):
```
define i16 @add_16(i16 %x, i16 %y) {
  %result = add i16 %x, %y
  ret i16 %result
}
```

Output (ad-hoc 6502 assembly):
```
add_16:
	LD_stack A, [0]+0      # Fetch bytes from the stack
	LD_stack Y, [1]+0
	AD0_stack A, [2]+0     # Maps to CLC, ADC with a stack operand
	T_reg X, A
	T_reg A, Y
	ADC_stack A, [3]+0
	ST_stack A, [1]+0      # Store return values to stack slots
	ST_stack X, [0]+0
	RETURN
```