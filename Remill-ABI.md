The **Remill ABI** is the standard format that LLVM functions follow once they are in the Remill ecosystem. This document serves as a brief overview of what that format looks like.

### Functions

From [`LIFE_OF_AN_INSTRUCTION.md`](https://github.com/lifting-bits/remill/blob/master/docs/LIFE_OF_AN_INSTRUCTION.md):

> All Remill control-flow intrinsics and Remill lifted basic block functions share the same argument structure:
> 
> 1. A pointer to the `State` structure.
> 2. The program counter **on entry** to the lifted basic block.
> 3. A pointer to the opaque `Memory` structure.

Remill-lifted functions also return `Memory *` - the program's memory *after* being modified by the lifted function.

### State

From [McSema](https://github.com/lifting-bits/mcsema/blob/master/mcsema/BC/Util.cpp#L128), it appears that the state pointer is supposed to be a **global** struct that gets passed to the program's entry point.

### Program counter

Because LLVM has functions, it no longer has the need for a program counter by itself.