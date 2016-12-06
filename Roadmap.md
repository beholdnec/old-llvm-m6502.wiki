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