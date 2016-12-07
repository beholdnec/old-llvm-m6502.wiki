## Overview
llvm-m6502 will be designed primarily to compile ROMs that run on 6502-based computers. The program inside the ROM takes the form of 6502 instructions—no virtual machine or similar system is used.

To generate efficient code, llvm-m6502 will make the following assumptions about the program:
- **Static code:** All functions that will ever run in the program are known at compile-time. There is no dynamically-loaded or dynamically-generated code.
- **Three threads:** At any given moment, the program is running in the RESET, NMI or IRQ thread. These threads correspond to the 6502's interrupts.
- **One call graph per thread:** Each thread has one entry point attached to it, which is known at compile-time. The program cannot externally change a thread's instruction pointer.

Developers must treat these assumptions as rules, or else the program might break. Eventually, llvm-m6502 will gain the ability to relax these rules without breaking the program, so developers have more low-level control.

These rules help llvm-m6502 make good decisions about local variables; see the section about The Stack, below.

Compiling programs that run under an operating system (such as GEOS) will be considered during development, but will not be supported at first. Operating systems routinely break many of the assumptions listed above.

---
## The Stack
The 6502 has built-in support for a 256-byte stack at addresses $0100-$01FF; this is called the stack page. If 256 bytes of stack are not enough, a software stack is needed. This is usually implemented as a 16-bit stack pointer managed entirely by software.

In typical computer architectures, the stack holds local variables that don't fit in registers. It also saves state between functions calls. However, because using the stack is expensive in terms of cycles and instruction bytes, llvm-m6502 will try to avoid the stack entirely.

llvm-m6502 will assign local variables to static memory locations if it can prove that it's safe to do so. A full analysis will be run on the program to find functions that are not recursive and are only called by one thread—in other words, only one instance of the function can be running. The local variables of these functions will be assigned to static memory locations. Additionally, llvm-m6502 can overlap the memory of variables with disjoint lifetimes, i.e. variables that don't exist simultaneously.

If a function is called by more than one thread, or is recursive, then it is not safe to assign its local variables to static memory locations—otherwise, the functions would interfere with each other. In this case, local variables will be allocated on the stack.

---
## Memory
The 6502 has a 16-bit address space. Since registers are 8 bits wide, they cannot hold full-width pointers. To access memory, the 6502 offers several addressing modes:

- **Absolute:** The instruction contains a 16-bit memory address. Example: `LDA $4012` means "fetch the byte from address $4012 and put it in the accumulator."
- **Zero-Page:** The instruction contains an 8-bit memory address referencing addresses $0000-$00FF in memory; this is called the zero-page. This form of addressing is faster and takes less space then Absolute addressing. Example: `LDA $12` means "fetch the byte from address $0012 and put it in the accumulator."
- **Absolute Indexed:** The instruction contains a 16-bit value that is added to the X or Y register to produce a memory address. Example: `LDA $4012,X` means "add $4012 to the value in the X register to create an address, then fetch the byte from that address and put it in the accumulator."
- **Zero-Page Indexed:** The instruction contains an 8-bit value that is added to the X or Y register to produce a memory address. The final address is always in the zero-page, so if the computed address is greater than $00FF, it wraps around. The 6502 masks off the upper 8 bits. Example: `LDA $12,X` means "add $0012 to the value in the X register, then clear the upper 8 bits to create an address, then fetch the byte from that address and put it in the accumulator."
- **X-Indexed Indirect:** The instruction contains an 8-bit value. This value is added to the X register—only the X register can be used. Then, the value is truncated to 8-bits to produce a zero-page address. Then, the 6502 reads two consecutive bytes from that address to form _another_ address, which is used as the source or destination of the instruction. Example: `LDA ($12,X)` means "add $0012 to the value in the X register to create an indirect address, then read two bytes from the indirect address to get another address. Fetch the byte from that address and put it in the accumulator."
- **Indirect Y-Indexed:** The instruction contains an 8-bit value, which is a zero-page memory address. The 6502 reads two consecutive bytes from that address to form a 16-bit value. Then, this value is added to the Y register to produce a final address, which is used as the source or destination of the instruction. This is like X-Indexed Indirect but with a different order of operations. Only the Y register can be used. Example: `LDA ($12),Y` means "read two bytes from address $0012 to get a 16-bit value. Add this value to the Y register to create an address, then fetch the byte from that address and put it in the accumulator."

llvm-m6502 will decide where to allocate variables, taking the usage and type of data into account. Frequently-used variables should be assigned to the zero-page, but be aware that some computers map hardware I/O ports to zero-page addresses leaving fewer bytes available for program use. Note that 16-bit pointers must be placed in the zero-page before they can be dereferenced.

llvm-m6502 should try to use addressing modes effectively. Generally, llvm-m6502 should look for addressing patterns of the form (Constant Base) + (Variable Offset in [0-255]). In the worst case scenario, llvm-m6502 will fall back to computing 16-bit addresses manually and generating Indirect Addressing instructions.