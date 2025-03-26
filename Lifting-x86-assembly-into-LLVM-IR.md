After investigating existing tools, we have discovered that there are three main ways to lift x86 assembly into LLVM IR:

### Idiomatic lifting

[Microsoft's `mctoll`](https://github.com/microsoft/llvm-mctoll) takes this approach. Each x86 function is split into "basic blocks", consisting of sequential instructions that end at a branching (or conditionally branching) instruction:

```asm
_start:
    ; Block 0 of _start
    mov ecx, 5          ; Counter set to 5
    xor eax, eax        ; Initialize sum to 0

loop_start:
    ; Block 0 of loop_start
    add eax, ecx        ; Add counter to sum
    dec ecx             ; Decrement counter
    jnz loop_start      ; Repeat loop until ECX == 0
    ; Block 1 of loop_start
    mov [sum], eax      ; Store the sum in memory
    mov eax, 1          ; Exit system call
    xor ebx, ebx        ; Exit code 0
    int 0x80
```

The blocks in each function are directly transformed into LLVM IR basic blocks:

```llvm
define void _start() {
bb.0:
    ; ...
}

define void loop_start() {
bb.0:
    ; ...
bb.1:
    ; ...
}
```

The translation process works like so:
1. All used registers are transformed into SSA variables, with their mappings to actual values stored (since we need to track them).
2. All instructions are mapped to their nearest equivalents in LLVM IR, which could be 0 instructions (e.g. register moves), 1 instruction (e.g. binary register operations), or multiple instructions (e.g. division).
3. All branch instructions get converted to LLVM IR instructions that jump based on the same conditions to their equivalent blocks.

> [!note]
> 
> The following files are useful in understanding how `mctoll` performs this type of lifting:
> - [`X86AdditionalInstrInfo.h`](https://github.com/microsoft/llvm-mctoll/blob/master/X86/X86AdditionalInstrInfo.h) - the `X86AdditionalInstrInfo` struct contains metadata on the size of operands each instruction is working with, as well as its general category (e.g. binary operations, division, moves), and the `const_addl_instr_info` type is a *mapping* of actual instructions to its metadata. The actual `const_addl_instr_info` map for all x86 instructions can be seen in the [corresponding `.cpp` file](https://github.com/microsoft/llvm-mctoll/blob/master/X86/X86AdditionalInstrInfo.cpp).
> - [`X86MachineInstructionRaiser.cpp`](https://github.com/microsoft/llvm-mctoll/blob/master/X86/X86MachineInstructionRaiser.cpp) - the core functionality is done in `raiseMachineFunction`, which then delegates raising instructions to specific sub-functions, one for each `InstructionKind` (e.g. `raiseCallMachineInstr`).
> - [`X86RaisedValueTracker.cpp`](https://github.com/microsoft/llvm-mctoll/blob/master/X86/X86RaisedValueTracker.cpp) - because registers are tracked as SSA variables (yet they must persist through function calls), the `X86RaisedValueTracker` class allows us to keep track of which variables correspond to which registers.

### Simulating the processor

[Remill](https://github.com/lifting-bits/remill) takes this approach. As with the more idiomatic approach, x86 functions are separated into basic blocks, but the lifted functions are now of the form:

```llvm
define %struct.Memory* @__remill_basic_block_804b7a3(%struct.State* dereferenceable(2688) %state2, i32 %pc, %struct.Memory* %memory1) #0 {
    %1 = getelementptr inbounds %struct.State, %struct.State* %state2, i64 0, i32 6, i32 33, i32 0, i32 0
    ; ...
}
```

Instead of representing registers as SSA local variables and storing their mappings to actual values, we pass in a `State` struct which contains the data of each register, and use that to "simulate" the processor itself. Similarly, the `Memory` struct is whatever the program needs to store - any writes to local memory are done to the struct instead.

> [!note]
>
> For more details on how Remill implements lifting, and how instructions are implemented/can be rewritten to suit specific needs, the docs outlined in [the project's README](https://github.com/lifting-bits/remill?tab=readme-ov-file#documentation) are useful.

### Using an IR

[`rev.ng`](https://github.com/revng/revng) uses this approach. Assembly code of different architectures is first converted to another (machine-agnostic) IR - in the case of `rev.ng` and others, [QEMU](https://wiki.qemu.org/Documentation/TCG) is used to lift assembly code to TCG - and that IR is then lifted into LLVM IR.

> [!warning]
> 
> We will not be using this approach because it introduces another layer to the system that is ultimately unnecessary, and can lead to further loss of information (see [Rellume's paper](https://mediatum.ub.tum.de/doc/1614897/1614897.pdf) for more information).