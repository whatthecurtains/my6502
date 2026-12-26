# instruction_verify Target

## Purpose

`instruction_verify` is an Automake target that builds a 6502 opcode verification executable. It combines the emulator's real instruction decode table and instruction implementations with a mock 64 KiB memory bus, then compares instruction behavior against entries in `opcodes_verify/op3.json`.

The intended result is to detect two kinds of defects:

- An opcode is not present in or has the wrong function in `inst_decode`.
- An implemented opcode does not produce the register, status, memory, or control-flow effects described in the verification JSON.

The target is experimental and is not currently buildable. The source-level problems and disabled or incomplete verification paths are described below.

## Building and running

The target is declared in `Makefile.am`, not in the generated `build/Makefile`:

```make
bin_PROGRAMS=c2_4p instruction_verify

instruction_verify_CFLAGS=-I${top_srcdir}/include -I${top_srcdir}/instr
AM_CFLAGS=-Wall --std=c11

instruction_verify_SOURCES= \
${top_srcdir}/src/opcode_verify.c \
${top_srcdir}/src/bus_verify.c \
${top_srcdir}/include/regs.h \
${top_srcdir}/include/instruction.h \
${top_srcdir}/src/instruction.c \
${top_srcdir}/include/address_mode.h \
...
${top_srcdir}/instr/TYA.c \
${top_srcdir}/instr/TYA_def.h

instruction_verify_LDADD=-lcjson
```

The source list includes `opcode_verify.c`, `bus_verify.c`, the shared register/decode declarations, `src/instruction.c`, and every instruction implementation and definition header. The same instruction sources are compiled into this target as are compiled into `c2_4p`, but with target-specific CFLAGS and no debug or hardware-emulation dependencies.

After configuring the repository, build and run from the build directory:

```bash
cd build
make instruction_verify
./instruction_verify
./instruction_verify 12345
```

The optional decimal argument is a random seed. It makes register and operand values reproducible. Without one, `time(NULL)` supplies the seed.

The executable expects its working directory to contain `../opcodes_verify/op3.json`. Therefore it is normally run from `build/`, as in the command above.

The target links against libcjson through `instruction_verify_LDADD = -lcjson`. It also requires the repository's instruction headers and sources to be available to the compiler.

## Build graph

The verification target has these main object groups:

| Group | Files | Role |
|---|---|---|
| Test driver | `src/opcode_verify.c` | Parses JSON, builds the emulator decode table, creates state, executes instructions, and reports results |
| Mock bus | `src/bus_verify.c` | Implements `memrd()` and `memwr()` over a private 64 KiB array |
| Decode table | `src/instruction.c`, `include/instruction.h` | Initializes opcode dispatch entries from the instruction macros |
| CPU definitions | `include/regs.h`, `include/address_mode.h` | Defines CPU state, opcode function types, and addressing-mode macros |
| Instruction implementations | `instr/*.c` and `instr/*_def.h` | The 6502 implementations under test |

The `Makefile.am` target includes the complete instruction family, so this is a source-level unit verification executable rather than a separate simulator binary.

## Verification data

The executable loads `../opcodes_verify/op3.json` and iterates the `OPCODES` array.

`op3.json` is the corrected instruction-information source. Both `op2.json` and `op3.json` contain 256 opcode entries, including 106 entries marked illegal and 93 entries with structured `execution` metadata. However, `op3.json` contains 149 non-empty `inst_action` entries, while `op2.json` contains 159.

The 10 entries whose `inst_action` differs are `0x03`, `0x07`, `0x0B`, `0x0F`, `0x13`, `0x17`, `0x1B`, `0x1F`, `0x2B`, and `0xEB`. The first nine are undocumented illegal opcode actions that `op3.json` has cleared, and `0xEB` is an SBC immediate action also cleared in `op3.json`. Consequently, the executable will count these entries as not-yet-implemented when using `op3.json`, rather than attempting the verification actions present in `op2.json`.

Relevant fields include:

- `opcode`: Hexadecimal opcode key, such as `"0xA9"`.
- `mnemonic`: Instruction name used in output.
- `addressing mode`: Documentation metadata.
- `bytes`: Instruction encoding length, used to place operand bytes at `PC+1` and `PC+2`.
- `cycles`: Documentation metadata in the JSON; it is not currently used to compare cycle counts.
- `illegal`: Opcodes marked true are skipped and not counted.
- `inst_action`: Machine-readable assignment/update description from `opcodes_verify/README.md`.
- `execution`: Optional structured metadata containing the operation type and status flags for some opcodes.

For a typical action, semicolon-separated assignments describe all state changes:

```text
A <- A | M(M(PC+1)); SR.Z <- (A==0) ? 1 : 0; SR.N <- ((A&0x80)!=0) ? 1 : 0
```

The syntax and effective-address conventions are documented in `opcodes_verify/README.md`.

## Mock memory bus

`src/bus_verify.c` replaces the emulator's normal memory interface for the test executable.

It provides:

- A private `uint8_t test_memory[0x10000]` array.
- `bus_verify_init()` to clear memory and access records.
- `bus_verify_reset_tracking()` to clear last-read, last-write, and write-history state.
- `bus_verify_set_memory()` and `bus_verify_get_memory()` for test setup and assertions.
- `memrd()` and `memwr()` implementations used by instruction code.
- Tracking for the last read and write.
- A 16-entry write history used for instructions that perform multiple writes, such as `BRK`.

The write history is exposed through `bus_verify_get_write_history()` and `bus_verify_get_write_history_count()`. The implementation does not model bus timing or page-crossing read sequences; it models the 64 KiB address space and records accesses.

`memrd()` and `memwr()` are specifically mock implementations. They have no hardware side effects and do not use the simulator's real bus or OSI hardware model.

## opcode_verify.c

### Includes and types

`src/opcode_verify.c` includes cJSON, standard C headers, and the emulator's `regs.h`, `instruction.h`, and `bus.h` interfaces.

It defines two fatal error categories:

```c
typedef enum { NONE, ILLEGAL_ACTION } FATAL_ERRORS;
```

`fatal()` prints the numeric category and description and exits with status `-1`. It is mainly used to reject an unrecognized `inst_action` destination in the incomplete action parser.

The global statistics structure tracks:

- `total`: Legal or otherwise testable opcode entries.
- `passed`: Opcodes that pass or are counted as needing implementation.
- `failed`: Missing decode entries, missing functions, or behavior failures.
- `not_implemented`: Entries whose opcode has no `inst_action`.

### JSON loading

`load_json_file()` opens a file in binary mode, determines its size with `fseek`/`ftell`, allocates a NUL-terminated buffer, and reads the complete file. It returns `NULL` on an open or allocation failure. The caller is responsible for freeing the buffer after cJSON parsing.

The main routine uses cJSON to find the top-level `OPCODES` array.

### Status flag helpers

`flag_name_to_bit()` maps JSON flag names to 6502 status-bit positions:

| Name | Position |
|---|---:|
| CARRY or C | 0 |
| ZERO or Z | 1 |
| INTERRUPT or I | 2 |
| DECIMAL or D | 3 |
| BREAK or B | 4 |
| OVERFLOW or V | 6 |
| NEGATIVE or N | 7 |

Bit 5 is unused by the emulator status representation.

`get_sr_bit()` reads the corresponding bit field from `status_reg_t`. `check_status_flags()` is designed to inspect an `execution.flags` cJSON array and verify that each named flag is set. It is not the main active path in `test_opcode()` and currently has no call site in this file.

### Effective-address resolver

`resolve_effective_address()` recognizes common `inst_action` address expressions and converts them to a `uint16_t` address:

- Absolute: `M(M(PC+2)<<8|M(PC+1))`
- Absolute plus X or Y
- Zero page: `M(M(PC+1))`
- Zero-page plus X or Y with `& 0xFF`
- Indirect Y: `M(M(M(PC+1)) + Y)`
- Direct hex addresses

Indirect-Y resolution reads the zero-page pointer low/high bytes from the mock bus and adds Y. Absolute, zero-page, and indexed operands use the random low/high bytes supplied to `test_opcode()`.

The resolver is primarily a pattern recognizer; it is not a general parser for the `inst_action` language.

### inst_action parser

`verify_instr_action()` is an initial destination parser for semicolon-separated actions. It recognizes A, X, Y, SP, memory, status-register, PC, and temporary destinations such as `orig`, `oldC`, `res`, and `val`.

This function is incomplete:

- It parses destinations but does not evaluate or compare sources.
- It calls `strtok(action, ';')`, but the second argument is currently a character literal instead of a string literal, so it is not a valid C call.
- It declares `char* start` and `char dst[256]` without using them for verification.
- It never returns a `bool` value, despite its `bool` return type.
- The long list of `sscanf()` branches is intended to validate destination syntax only.

The similarly named call `verify_instruction_action(copy)` in `test_opcode()` has no definition in the repository. This is an incomplete work-in-progress call and prevents the target from linking/building until an action evaluator is defined or the call is replaced.

### Single-opcode test flow

`test_opcode()` processes one cJSON object:

1. Read `opcode`, `mnemonic`, and `inst_action`.
2. Parse the opcode from hex.
3. Skip and uncount entries marked `"illegal": true`.
4. Increment the total test count.
5. If `inst_action` is absent, count the entry as passed and `not_implemented`. This is not a full behavioral pass.
6. Verify that `inst_decode[opcode_byte].hex` matches the opcode.
7. Verify that the decode entry has a non-NULL function pointer.
8. Create randomized PC, A, X, Y, SP, and status-register values.
9. Reset bus tracking.
10. Determine the instruction length from the JSON `bytes` field.
11. Generate random low and optional high operand bytes.
12. Store the opcode and operand bytes at `PC`, `PC+1`, and `PC+2` in mock memory.
13. Scan `inst_action` for common address patterns and initialize effective-address memory.
14. Call the instruction function through `inst_decode`.
15. Verify the action and update pass/fail statistics.

The initial register copy is retained as `initial_regs` so verification code can compute expected values and stack/vector addresses.

For absolute and zero-page-like actions, the test initializes random memory data at the resolved effective address. For indirect-Y actions it initializes a random pointer in the zero page and random target memory. BRK-related actions initialize random interrupt vectors at `0xFFFE` and `0xFFFF`.

### Instruction execution

The dispatch function has this signature:

```c
typedef all_regs_t* (*opcode_fn)(
    all_regs_t*,
    uint8_t low_byte,
    uint8_t high_byte,
    uint64_t* cycles
);
```

The opcode function receives a pointer to the shared register state, random operand bytes, and a cycle-count pointer. The code sets the cycle result to a dummy zero value and currently does not compare JSON cycle counts.

`test_opcode()` calls the instruction function with:

```c
instruction_func(&reg_state, low_byte, high_byte, &cycles);
```

The real addressing-mode macros and instruction implementations perform reads and writes through `memrd()`/`memwr()`, allowing mock bus tracking to observe them.

### Verification implementation status

The active call to `verify_instruction_action(copy)` is intended to evaluate the complete JSON action. It is incomplete and currently undefined, so no action semantics are actually evaluated by the active build path.

A large `#if 0` block in `test_opcode()` contains older, hand-coded verification logic for:

- Logic operations with memory operands.
- Register loads.
- Memory stores.
- Z and N flags.
- Carry calculation for arithmetic instructions.
- BRK stack pushes.
- BRK status and interrupt-vector behavior.

This block is disabled and must not be treated as active verification behavior.

The disabled logic also contains rough, opcode-specific checks rather than a complete expression interpreter. Examples include checking A loads, stores, Z/N derived from A, BRK's three writes, and BRK PC loading. Several cases are explicitly marked with "not implemented fully" or skip strict source verification.

The target therefore has work remaining in at least these areas:

1. Fix the C include typo: `#includ <stdbool.h>`.
2. Add or replace the undefined `verify_instruction_action()` implementation.
3. Complete `verify_instr_action()` so it returns a real result and evaluates expressions rather than only recognizing destinations.
4. Decide whether to re-enable and modernize the `#if 0` checks or replace them with a general `inst_action` evaluator.
5. Implement a parser for arithmetic, logical, shift/rotate, branch, stack, jump, and status expressions.
6. Compare and report memory state, register state, status flags, PC, SP, and bus accesses.
7. Use the JSON `cycles` and `execution` fields when implementing the final evaluator.
8. Correct semicolon handling in action strings and remove or implement the incomplete destination-extraction code.

Other visible current issues include a character-literal misuse in `strtok(action, ';')`, the typo in the bool include, and `fread`'s returned value being unchecked.

### Opcode dispatch table

`src/instruction.c` creates `inst_tab[]` from `all_instr.c` with the macro expansion:

```c
#define INSTR(inst, mode, cc, hex, bytes) \
    { inst##_##mode, #inst, #mode, hex, bytes },
```

`build_decode()` initializes all 256 entries to `hex = 0xFF` and `bytes = 1`, then replaces entries for opcodes listed in `all_instr.c`. This is important for the verification check:

```c
if (inst_decode[opcode_byte].hex != opcode_byte)
```

The comparison distinguishes an unimplemented opcode from one whose decode table entry is valid.

For a valid entry, `inst_decode[opcode_byte].opcf` is the function pointer executed by the test.

## Main program

`main()` does the following:

1. Prints a title.
2. Selects a user seed or a time-based seed.
3. Calls `bus_verify_init()`.
4. Calls `build_decode()`.
5. Loads `../opcodes_verify/op3.json`.
6. Parses the JSON and requires an `OPCODES` array.
7. Calls `test_opcode()` for every array entry.
8. Prints totals for passed, failed, and not-yet-implemented opcodes.
9. Deletes the cJSON tree.
10. Returns exit status `1` if any opcode failed and `0` otherwise.

A missing JSON file or malformed top-level JSON structure is fatal to startup and returns `1`.

## Output and exit status

Each opcode can print one of these active result categories:

- `SKIP (illegal)` for an entry marked illegal.
- `PASS (needs implementation)` for an entry with no `inst_action`.
- `FAIL (not in inst_decode table)` if the opcode lacks a matching decode entry.
- `FAIL (no instruction function)` if the entry exists but has no function pointer.
- `PASS` or `FAIL` after the eventual action verification.

At the end, the executable prints:

```text
=== Test Summary ===
Total opcodes tested: ...
Passed: ...
Failed: ...
Not yet implemented: ...
```

The summary is intended as a simple CI-style result. Illegal opcodes are excluded, and entries missing `inst_action` are counted as passed-but-not-implemented.

## Running and interpreting the current state

As of the current source state, `make instruction_verify` fails during compilation. The build report identifies:

- `#includ <stdbool.h>` in `opcode_verify.c`, which is an invalid preprocessing directive.
- `strtok(action, ';')`, where `';'` is a multi-character/character issue rather than the required string delimiter.
- The undefined `verify_instruction_action()` call.

These are work-in-progress errors. They are not emulator failures in the 6502 instruction implementations. A meaningful verification run will become possible after the source and action evaluator are completed.
