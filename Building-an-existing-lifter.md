Goal: to build [McSema's `dyninst` disassembler](https://github.com/lifting-bits/mcsema/tree/master/tools/mcsema_disass/dyninst)
- McSema uses IDA Pro by default, which is unfeasible to get - `dyninst` is open-source alternative

Purpose: to investigate the way data longer than register lengths (e.g. strings, arrays) are "translated" into LLVM

### Remill, Anvill

- Remill (commit `22b3d4b2`) confirmed to work on LLVM 15, GCC 11 with existing patches
- Anvill (commit `1b2b4c4c`) confirmed to work with small patch

### `dyninst`

- Confirmed working with `dyninst` 10.1
- Requires the following installations:
  - `libelf-dev` using `apt`
  - `libdw-dev` (and its dependency `liblzma-dev`) by download of latest version and manually installing using `dpkg`, though this could change as Ubuntu updates package list