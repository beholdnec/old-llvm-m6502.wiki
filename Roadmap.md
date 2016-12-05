llvm-m6502 will be designed primarily to compile ROMs that run on 6502-based computers. The program inside the ROM takes the form of 6502 instructions—no virtual machine or similar system is used.

To generate efficient code, llvm-m6502 will make the following assumptions about the program:
- **Static code:** All functions that will ever run in the program are known at compile-time. There is no dynamically-loaded or dynamically-generated code.
- **Three threads:** At any given moment, the program is running in the RESET, NMI or IRQ thread. These threads correspond to the interrupts that exist in the 6502 architecture.
- **One call graph per thread:** Each thread has one entry point attached to it, which is known at compile-time. The program cannot externally change a thread's instruction pointer.

Developers must treat these assumptions as rules, or else the program might break. Eventually, llvm-m6502 will gain the ability to relax these rules without breaking the program, so developers have more low-level control.

Compiling programs that run under an operating system (such as GEOS) will be considered during development, but will not be supported at first. Operating systems routinely break many of the assumptions listed above.