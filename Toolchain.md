Our lifter uses the following tools to perform x86 ELF to LLVM IR lifting:
- [ELFIO](https://elfio.sourceforge.net/)
- [Remill](https://github.com/lifting-bits/remill)

### ELFIO

ELFIO is a basic library to read different sections of ELF (x86 binary) files. Some sort of library to read ELF files is necessary to extract where the code is located, so that we can lift it.

The only alternative to such a library is [libbfd](https://ftp.gnu.org/pub/old-gnu/Manuals/bfd-2.9.1/html_chapter/bfd_1.html), which we found to be difficult to work with and figure out in a short amount of time. Because the ELF binary format is standard and can't change, and because we only want to perform simple computations on ELF files, we expect to find few (if any) bugs in a mature library like ELFIO.

### Remill

Remill is a general-purpose library for lifting x86 instructions into LLVM. To actually extract instructions from streams of raw bytes, it uses [Sleigh](https://github.com/lifting-bits/sleigh), [Ghidra](https://github.com/NationalSecurityAgency/ghidra)'s disassembly engine.