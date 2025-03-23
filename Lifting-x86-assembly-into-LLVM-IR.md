After investigating existing tools, we have discovered that there are two main ways to lift x86 assembly into LLVM IR:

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

### Simulating the processor

[Remill](https://github.com/lifting-bits/remill) takes this approach. As with the more idiomatic approach, x86 functions are separated into basic blocks, but the lifted functions are now of the form:

```llvm
define %struct.Memory* @__remill_basic_block_804b7a3(%struct.State* dereferenceable(2688) %state2, i32 %pc, %struct.Memory* %memory1) #0 {
    %1 = getelementptr inbounds %struct.State, %struct.State* %state2, i64 0, i32 6, i32 33, i32 0, i32 0
    ; ...
}
```

Instead of representing registers as SSA local variables and storing their mappings to actual values, we pass in a `State` struct which contains the data of each register, and use that to "simulate" the processor itself. Similarly, the `Memory` struct is whatever the program needs to store - any writes to local memory are done to the struct instead.