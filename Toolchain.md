Our lifter uses the following tools to perform x86 ELF to LLVM IR lifting:
- [ELFIO](https://elfio.sourceforge.net/)
- [Remill](https://github.com/lifting-bits/remill)

## ELFIO

ELFIO is a basic library to read different sections of ELF (x86 binary) files. Some sort of library to read ELF files is necessary to extract where the code is located, so that we can lift it.

The only alternative to such a library is [libbfd](https://ftp.gnu.org/pub/old-gnu/Manuals/bfd-2.9.1/html_chapter/bfd_1.html), which we found to be difficult to work with and figure out in a short amount of time. Because the ELF binary format is standard and can't change, and because we only want to perform simple computations on ELF files, we expect to find few (if any) bugs in a mature library like ELFIO.

## Remill

Remill is a library designed to lift machine-code instructions into LLVM IR. It supports multiple architectures (x86, ARM, SPARC), and the LLVM functions it creates *simulate* the underlying processor, which is more suitable for binary analysis (see [this page](https://github.com/krishtilani18/basic_lifter/wiki/Lifting-x86-assembly-into-LLVM-IR) for more details).

Specifically, it takes in a series of bytes (as a command-line tool) and returns lifted LLVM functions - because we need some way of identifying where the bytes of an executable *are*, ELFIO is necessary.

Remill provides a [`TraceLifter`](https://github.com/lifting-bits/remill/blob/master/lib/BC/TraceLifter.cpp) class which converts machine code bytes directly into LLVM IR. It has the following features:
- It performs **recursive descent**, meaning it reads instructions until it reaches a branching instruction (e.g. conditional jumps, calls), and reads instructions at all potential branching locations, recursing until it has exhausted all possible paths. See the [actual `Lift` function](https://github.com/lifting-bits/remill/blob/master/lib/BC/TraceLifter.cpp#L242) for more details.
- Specifically for x86, instruction details (including lengths) are fetched from [Intel XED](https://github.com/intelxed/xed). The [X86 disassembler](https://github.com/lifting-bits/remill/blob/master/lib/Arch/X86/Arch.cpp) then sets the location for the next instruction, `Instruction::next_pc`, according to however long the instruction is (or if there are any jumps etc.) Some relevant files include [the superclass for the disassemblers for each architecture](https://github.com/lifting-bits/remill/blob/master/include/remill/Arch/ArchBase.h#L108) and [its implementation](https://github.com/lifting-bits/remill/blob/master/lib/Arch/Arch.cpp#L956).

Remill also has [`SleighLifter`](https://github.com/lifting-bits/remill/blob/master/lib/BC/SleighLifter.cpp), which uses [Sleigh](https://fossies.org/linux/ghidra/GhidraDocs/languages/html/sleigh.html), [Ghidra](https://github.com/NationalSecurityAgency/ghidra)'s disassembly/decompilation engine, as a backend.