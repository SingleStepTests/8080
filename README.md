# Intel 8080 V1

This is a set of Intel 8080 CPU single-step tests produced by [Daniel Balsom](https://github.com/dbalsom) as part of the [SingleStepTests](https://github.com/SingleStepTests) collection.

Both suites cover **all 256 Intel 8080 opcode bytes**, including the [12 undocumented aliases](#undefined-opcodes-on-the-8080). Tests were validated against the [vm80a](https://github.com/1801BM1/vm80a/tree/323535a13340c0211dae44a4b81debec8e61ad05) Verilog 8080 RTL core using [Icarus Verilog](https://github.com/steveicarus/iverilog) (`iverilog`).

## Directory Index

| Directory                             | Description                                                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| [v1/full/core](./v1/full/core/)       | 5,000 tests per opcode, including the 12 undefined encodings.                                                                 |
| [v1/minimal/core](./v1/minimal/core/) | 3 to 1,024 directed tests per opcode for quick regression runs and flag coverage.                                             |
| [schemas/v1](./schemas/v1/)           | Draft [2020-12 JSON Schemas](https://json-schema.org/draft/2020-12/schema) for decompressed opcode files and `metadata.json`. |
| [tools](./tools/)                     | [Compress](./tools/compress.py) or [decompress](./tools/decompress.py) a test directory.                                      |
| [other_tests](./other_tests/)         | Third-party 8080 diagnostic source (`8080EXM.MAC.asm`, GPLv2+; see [COPYING](./other_tests/COPYING)).                         |

## Current version: 1.0

## Test Suite Statistics

| Directory                             | Test files |         Tests |        Cycles |            JSON |          Gzip |
| ------------------------------------- | ---------: | ------------: | ------------: | --------------: | ------------: |
| [v1/full/core](./v1/full/core/)       |        256 |     1,280,000 |     8,505,000 |     1,053.22 MB |     189.96 MB |
| [v1/minimal/core](./v1/minimal/core/) |        256 |        33,207 |       187,609 |        25.67 MB |       2.22 MB |
| **Total**                             |    **512** | **1,313,207** | **8,692,609** | **1,078.89 MB** | **192.18 MB** |

The Cycles column counts only the T-states in `cycles`, ignoring `next_cycles` (see [Test Format](#test-format)).

## About the Tests

Each test stores complete initial and final snapshots of the registers, control state, and RAM used by the test. The last entry in both RAM arrays is a `NOP` (`00h`) at `final.regs.pc`, even when a branch occurs.

Every test assumes a flat, writable **64 KiB address space** (`0000h`–`FFFFh`) with 16-bit wraparound, plus 256 8-bit I/O ports (`00h`–`FFh`). No external wait states occur during execution (`READY` stays high), and `INT`, `HOLD`, and `RESET` stay low throughout.

Each test executes a single instruction from start to retirement, or up to the first halt wait state for `HLT`.

The generator rejects any test that writes to its own opcode or operand bytes, even if the write preserves the original value. It also reserves the trailing `NOP` address exclusively for the next fetch.

Each `core` directory has its own `metadata.json` catalog and one gzip-compressed JSON file per tested opcode. To run only documented instructions in either suite, check an opcode's `"status"` catalog entry for `"defined"`.

### v1/full/core

The full suite contains **5,000 tests per opcode**. Byte registers, `PC`, and `SP` are sampled from a `Beta(0.65, 0.65)` distribution that favors values near the ends of the range, with occasional `00h`, all-ones (`FFh` or `FFFFh`), and other interesting bit patterns mixed in. Immediates and port inputs are drawn uniformly with the same special-value mix, and data memory is occasionally filled with all `00h` or `FFh` to exercise carry and borrow edge cases.

Directed cases are also included to cover 16-bit address wraparound, reads from instruction bytes, sign and nibble transitions, carry inputs, and the `EI` delay. Conditional jumps, calls, and returns are split evenly with 2,500 taken and 2,500 untaken tests each. For `DAA`, the first 1,024 tests cover every `(A, AC, CY)` combination.

### v1/minimal/core

This deterministic suite uses directed inputs for regression tests and CI. The [12 undocumented aliases](#undefined-opcodes-on-the-8080) use the same inputs as their documented equivalents. Each `NOP` alias gets three cases, and each `JMP`, `RET`, or `CALL` alias gets eight.

| Instruction group                                                                                         | Cases per opcode | Inputs covered                                                                                                 |
| --------------------------------------------------------------------------------------------------------- | ---------------: | -------------------------------------------------------------------------------------------------------------- |
| `NOP`, `HLT`, `EI`, `DI`, `STC`, `CMC`                                                                    |                3 | Disabled, enabled, and pending `EI` states.                                                                    |
| 16-bit operations, branches, stack operations other than `PSW`                                            |                8 | Boundary values, wraparound, and stack overlap where relevant. Conditional branches take each path four times. |
| `PUSH PSW`                                                                                                |               32 | Every legal 8080 flags byte.                                                                                   |
| Two-input ALU ops (register, memory, or immediate source)                                                 |         33 or 66 | 33 operand pairs. `ADC`, `ACI`, `SBB`, and `SBI` run each pair with both carry inputs.                         |
| `MOV`, `MVI`, byte loads/stores, `INR`, `DCR`, `CMA`, `RLC`, `RRC`, and ALU ops with `A` as both operands |              256 | Every source byte, including memory operands.                                                                  |
| `IN`, `OUT`, `POP PSW`                                                                                    |              256 | Every port and data byte, or every raw flags byte for `POP PSW`.                                               |
| `RAL`, `RAR`, `ADC A`, `SBB A`                                                                            |              512 | Every accumulator value with both carry inputs.                                                                |
| `DAA`                                                                                                     |            1,024 | Every accumulator value with each `AC` and `CY` combination.                                                   |

## Validation and Accuracy

No physical CPU was used to generate or verify these tests, however we have the next best thing: a highly accurate Verilog implementation.

### Verilog RTL Validation (vm80a + iverilog)

These tests were validated against [vm80a](https://github.com/1801BM1/vm80a/tree/323535a13340c0211dae44a4b81debec8e61ad05)'s `vm80a_core`, a model of the KR580VM80A. `vm80a_core` was run under **[Icarus Verilog](https://github.com/steveicarus/iverilog) (`iverilog` / `vvp`)**.

For each test, the Verilog testbench resets the core, runs a short bootstrap sequence on the bus to load the initial registers, flags, `SP`, interrupt-enable state, and `PC`, and then feeds the recorded bus reads while checking every T-state:

  - All six output control pins (`SYNC`, `DBIN`, `WR_N`, `WAIT`, `INTE`, `HLDA`) sampled at phase 2.
  - `SYNC` status words, address and data bus values and output enables, full 16-bit I/O addresses, and the internal `WZ` pair.
  - Written data bytes and total T-state counts.
  - The next-fetch address and retired architectural registers (`AF`, `BC`, `DE`, `HL`, `SP`, `PC`, and `INTE`).

The `vm80a` comparisons include both `cycles` and `next_cycles`. Separate probes assert `INT` during `EI` with interrupts disabled, enabled, or pending after a previous `EI`. In all three cases, the core fetches and executes the following `NOP` before acknowledging the interrupt.

  - **All 33,207 cases** in `v1/minimal/core` matched across **287,221 sampled T-states**.
  - **All 60,000 cases** for the 12 undefined opcodes in `v1/full/core` matched across **675,000 sampled T-states**.
  - **15,616 cases** from `v1/full/core` (64 per documented opcode) matched across **149,184 sampled T-states**.

### Additional Cross-Checks

  - The documented instruction timings were cross-checked with the T-state tables in the [Intel 8080 Microcomputer Systems User's Manual](https://bitsavers.trailing-edge.com/components/intel/MCS80/98-153B_Intel_8080_Microcomputer_Systems_Users_Manual_197509.pdf) starting on page 30.
  - All **1,313,207 cases** across both suites matched [amelliyaa/intel8080](https://github.com/amelliyaa/intel8080/tree/5245ebb328d6eb9b8d4c838ce8ea66dfd91037d2) for architectural registers, flags, memory writes, transfer status, and instruction timing.
  - The test generator also passed the classic CP/M 8080 diagnostics (`TST8080.COM`, `TEST.COM`, `8080PRE.COM`, `CPUTEST.COM`, `8080EX1.COM`, and `8080EXM.COM`), plus exhaustive checks over all 1,048,576 ALU `(operation, A, B, CY)` combinations and all 1,024 `DAA` inputs.

If you ever find a suspect vector or have a question about a specific behavior, please [open an issue](https://github.com/SingleStepTests/8080/issues/new) and include the filename, test index (`idx`), and SHA-1 `hash`.

## Using the Tests

To run a test vector:

1. Load every `[address, byte]` pair from `initial.ram` into your flat 64 KiB memory. This includes the instruction bytes and the trailing `NOP`.
2. Set your CPU registers from `initial.regs` and interrupt/halt state from `initial.control`.
3. If `ports` is non-empty for an `IN` instruction, return its byte when the port is read.
4. Execute exactly one instruction without interrupts, `HOLD`, or external wait states. Stop at retirement (or at the first halt wait state for `HLT`).
5. Compare all fields in `final.regs` and `final.control`, every address in `final.ram`, and any I/O event in `ports`.
6. Compare the elapsed T-state count against `len(cycles)`. Exclude `next_cycles` from the instruction time.

`final.regs`, `final.control`, and `final.ram` always store the **complete** post-instruction state, including unchanged values.

### Cycle-Accurate Emulators and Overlapped Retirement

An instruction-stepped emulator can compare `final` immediately after executing the instruction. A pipelined core may still be updating registers during the next opcode fetch. For example, `vm80a` can apply `EI` or `DI` to the `INTE` pin at T1, finish ALU writeback at T2, and settle the `DE` and `HL` mapping after `XCHG` at T3.

1. Check the bus and pins for every T-state in `cycles`.
2. For `HLT`, stop at the first halt `TW` and compare `final` there. `WAIT` is high, `SYNC` is low, and `next_cycles` is empty. The trailing `NOP` remains in RAM.
3. For all other instructions, follow `next_cycles` through T3 of the next fetch. Compare the **T1 address** with `final.regs.pc`. A jump, call, or restart can put the target on the address bus from `WZ` before the core updates its internal `PC`.
4. Supply the `00h` byte from RAM and compare the remaining registers, flags, and control state at the end of T3. At this point `vm80a` has advanced its internal `PC` to `(final.regs.pc + 1) & 0xFFFF`. Stop before T4 so the `NOP` never executes.

## Undefined Opcodes on the 8080

The 8080 instruction decoding PLA appears to ignore some opcode bits. As a result, all 12 undocumented 8080 opcodes execute as aliases of four documented instructions. All preserve the flags and the `A`, `B`, `C`, `D`, `E`, `H`, and `L` registers.

| Opcode bytes (hex)     | Alias          | Bytes | T-states | Effect                                                                                                                                                   |
| ---------------------- | -------------- | ----: | -------: | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `08 10 18 20 28 30 38` | `NOP` (`00h`)  |     1 |        4 | Advance PC by one.                                                                                                                                       |
| `CB`                   | `JMP` (`C3h`)  |     3 |       10 | Load PC from the following two bytes, low byte first.                                                                                                    |
| `D9`                   | `RET` (`C9h`)  |     1 |       10 | Read the low byte at SP and the high byte at SP + 1 into PC, then advance SP by two.                                                                     |
| `DD ED FD`             | `CALL` (`CDh`) |     3 |       17 | Push the return address (original PC + 3) high byte first at SP - 1 and low byte at SP - 2.<br>Decrease SP by two and jump to the little-endian operand. |

### Evidence and Support

  - The [vm80a implementation](https://github.com/1801BM1/vm80a/blob/323535a13340c0211dae44a4b81debec8e61ad05/org/rtl/vm80a.v#L673-L708) defines a standard PLA match decoder without gaps, similar to what Intel would later do with the 8086. The 8086 also has no true undefined instructions; all undefined opcodes are aliases.
  - [Pastraiser's 8080 table](https://www.pastraiser.com/cpu/i8080/i8080_opcodes.html) lists the same aliases and timings.
  - A post on `classiccmp` by [Chuck Guzis](https://marc.info/?l=classiccmp&m=129330052104334) recalls finding aliases and NOPs.

## Test Format

Each `.json.gz` file decompresses to a JSON array of test objects. This is `ADC B` at index 41 in [v1/full/core/88.json.gz](./v1/full/core/88.json.gz).

```json
{
  "name": "ADC B",
  "bytes": [136],
  "initial": {
    "regs": {
      "a": 128,
      "b": 1,
      "c": 1,
      "d": 1,
      "e": 1,
      "h": 1,
      "l": 1,
      "flags": 23,
      "pc": 0,
      "sp": 22700
    },
    "control": {
      "inte": 0,
      "ei_pending": 0,
      "halted": 0
    },
    "ram": [
      [0, 136],
      [1, 0]
    ]
  },
  "final": {
    "regs": {
      "a": 130,
      "b": 1,
      "c": 1,
      "d": 1,
      "e": 1,
      "h": 1,
      "l": 1,
      "flags": 134,
      "pc": 1,
      "sp": 22700
    },
    "control": {
      "inte": 0,
      "ei_pending": 0,
      "halted": 0
    },
    "ram": [
      [0, 136],
      [1, 0]
    ]
  },
  "ports": [],
  "cycles": [
    [1, "T1", "FETCH", 0, 162, 5, 0],
    [1, "T2", "FETCH", 0, null, 6, 0],
    [1, "T3", "FETCH", 0, 136, 4, 0],
    [1, "T4", "FETCH", 257, null, 4, 0]
  ],
  "next_cycles": [
    [1, "T1", "FETCH", 1, 162, 5, 0],
    [1, "T2", "FETCH", 1, null, 6, 0],
    [1, "T3", "FETCH", 1, 0, 4, 0]
  ],
  "idx": 41,
  "hash": "04625ed9c0b36ebeb49aa267eac795883f025e80"
}
```

`ADC B` takes four T-states. At T4, the address bus shows `BC` (`0101h`, or 257) without a memory read. The three rows in `next_cycles` show the fetch of the `NOP` at address 1.

### Fields

| Field             | Meaning                                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`, `bytes`   | Intel-style disassembly and instruction bytes in fetch order (low byte first for 16-bit operands).                                         |
| `initial.regs`    | `a`, `b`, `c`, `d`, `e`, `h`, `l`, and `flags` are 8-bit values; `pc` and `sp` are 16-bit values.                                          |
| `initial.control` | `inte`, `ei_pending`, and `halted` (each `0` or `1`). Every test starts with `halted` set to `0`.                                          |
| `initial.ram`     | Unique `[address, byte]` pairs in first-access order, including original write destinations. The last pair is always `[final.regs.pc, 0]`. |
| `final.regs`      | All ten register fields after execution, including unchanged registers.                                                                    |
| `final.control`   | All three control fields after execution, including unchanged fields.                                                                      |
| `final.ram`       | Every address from `initial.ram` in the same order, with writes applied in place.                                                          |
| `ports`           | Either `[]`, or a single `[port, value, "r"]` for `IN` / `[port, value, "w"]` for `OUT`. Port numbers are 8-bit.                           |
| `cycles`          | One row per T-state of the instruction under test. `len(cycles)` gives the instruction timing.                                             |
| `next_cycles`     | T1 through T3 of the trailing `NOP` fetch, or `[]` for `HLT`. Machine cycle numbering restarts at 1.                                       |
| `idx`             | Zero-based index of the test inside its opcode file.                                                                                       |
| `hash`            | SHA-1 hash identifying the test (computed over the compact ASCII JSON object in field order, including `idx` and excluding `hash`).        |

### Flags and Control State

From bit 7 down to bit 0, the 8080 flags byte is laid out as `S Z 0 AC 0 P 1 CY`. 

  - Parity is even. 
  - On subtraction, `CY` is set on borrow and `AC` is set when there is **no** borrow out of the low nibble. 
  - For `ANA` and `ANI`, `AC` is set to bit 3 of `A | operand`.
  - `POP PSW` normalizes the reserved bits (`bit 1 = 1`, `bits 3` and `5 = 0`).

In `control`, `inte` means an interrupt can be accepted at the current instruction boundary. **Every `EI` starts a one-instruction delay**, even if interrupts were already enabled. Its final state is `inte = 0` and `ei_pending = 1`. The `INTE` pin is already high on the following fetch.

The next instruction sets `inte = 1` and clears `ei_pending`, with two exceptions. `DI` clears both fields, and another `EI` restarts the delay. In `EI; EI; NOP`, the CPU can first accept an interrupt after the `NOP`.

### Cycle Trace Format

Even if you are not writing a pin-level emulator, checking the bus operations in `cycles` is a good way to catch subtle bugs like extra reads or writes that happen to store the same byte already in memory.

Both `cycles` and `next_cycles` use `[machine_cycle, t_state, kind, address, data, pins, wz]`. The first number counts machine cycles starting at `1` for the opcode fetch. Each machine cycle starts at `T1`.

Each test samples the address bus, output data, pins, and `WZ` at the end of clock phase 2. A `null` address means the CPU released the address bus. A `null` data value means the CPU neither drove nor sampled a byte on that T-state.

- When `SYNC` is high at `T1`, `data` holds the status byte shown below.
- Reads show the sampled input byte in `T3`. Writes show the driven byte in `T2` and `T3`.
- At `T4` and `T5` the address bus can show `WZ`, a register pair, the opcode address, or zero without a memory access. For example, `XTHL` exposes the word read from the stack during its final `T4` and `T5`.
- During the two `INTERNAL` cycles of `DAD`, the address stays at the opcode address. The data bus shows the source low byte followed by `L` twice, then the source high byte followed by `H` twice.

| Kind       | Status byte (hex) |
| ---------- | :---------------: |
| `FETCH`    |       `A2`        |
| `MEMR`     |       `82`        |
| `MEMW`     |       `00`        |
| `STACKR`   |       `86`        |
| `STACKW`   |       `04`        |
| `IN`       |       `42`        |
| `OUT`      |       `10`        |
| `HALT`     |       `8A`        |
| `INTERNAL` |   *(no `SYNC`)*   |

### Internal WZ

The seventh field holds the 16-bit temporary register pair `(W << 8) | Z`, modeled on [`vm80a`'s `r16_wz`](https://github.com/1801BM1/vm80a/blob/323535a13340c0211dae44a4b81debec8e61ad05/org/rtl/vm80a.v#L329-L425). The RTL testbench bootstrap ends with a `JMP` to `initial.regs.pc`, so the first row has `wz == initial.regs.pc`. If your core exposes `WZ`, initialize it to this value. Runners that only check external pins can skip the seventh field. Because these tests were not captured from silicon, internal `WZ` values and idle-cycle bus activity reflect the software and RTL models rather than hardware measurements.

### Pin Bitfield

The sixth field, `pins`, packs the six control outputs sampled at the end of clock phase 2. Each bit stores the raw logic level.

| Bit | Mask  | Pin    | Meaning                                                                                          |
| --- | :---: | ------ | ------------------------------------------------------------------------------------------------ |
| 0   | `01h` | `SYNC` | High at `T1` of an external machine cycle.                                                       |
| 1   | `02h` | `DBIN` | High during read `T2`. The `data` column records the byte consumed in `T3`.                      |
| 2   | `04h` | `WR_N` | Active-**low**: low at write `T3`, high otherwise.                                               |
| 3   | `08h` | `WAIT` | High in the first halt `TW`.                                                                     |
| 4   | `10h` | `INTE` | High when initial `inte` or `ei_pending` is set. `EI` and `DI` update the pin on the next fetch. |
| 5   | `20h` | `HLDA` | Always low here, since no `HOLD` is requested.                                                   |

With `INTE` low, a typical three-state read produces pin values `[5, 6, 4]` for `T1`–`T3`, while a write produces `[5, 4, 0]`. To check the write strobe, test `(pins & 0x04) == 0`.

## Per-Instruction Notes

| Opcode(s)                                          | Notes                                                                                                                                                                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **08, 10, 18, 20, 28, 30, 38, CB, D9, DD, ED, FD** | See [undefined opcode behavior](#undefined-opcodes-on-the-8080) for the aliases in both suites.                                                                                                            |
| **09, 19, 29, 39** (`DAD`)                         | Includes two three-state `INTERNAL` machine cycles without `SYNC`.                                                                                                                                         |
| **27** (`DAA`)                                     | `v1/minimal/core` (and the first 1,024 entries of `v1/full/core`) covers every `(A, AC, CY)` input combination.                                                                                            |
| **76** (`HLT`)                                     | Runs for 7 T-states and stops at the first halt `TW` with `WAIT` high. The opcode address stays on the bus at halt `T1` before the bus is released, while architectural `PC` points to the following byte. |
| **A0–A7, E6** (`ANA`, `ANI`)                       | Set `AC` to bit 3 of `A \| operand`, unlike the Z80, which always sets `AC`.                                                                                                                               |
| **DB, D3** (`IN`, `OUT`)                           | Duplicate the 8-bit port number onto both halves of the 16-bit address bus during the I/O machine cycle.                                                                                                   |
| **E3** (`XTHL`)                                    | Takes 18 T-states: reads low then high, writes high then low, with a five-state final write cycle.                                                                                                         |
| **F1** (`POP PSW`)                                 | Normalizes reserved flag bits: bit 1 is always `1` and bits 3 and 5 are always `0`.                                                                                                                        |
| **FB, F3** (`EI`, `DI`)                            | Every `EI` starts or restarts the one-instruction delay. `DI` clears both `inte` and `ei_pending`. The `INTE` pin updates on the following fetch.                                                          |
| **ALU ops**                                        | On a pipelined 8080, some internal register/flag updates finish during the next opcode fetch. `final` records the retired architectural result, while `cycles` stops before that next fetch begins.        |

## JSON Schemas and metadata.json

Draft [2020-12 JSON Schemas](https://json-schema.org/draft/2020-12/schema) live under [schemas/v1](./schemas/v1/):

  - [8080.schema.json](./schemas/v1/8080.schema.json) validates a decompressed opcode test file (use `#/$defs/test` for a single case or `#/$defs/cycle` for a single T-state).
  - [metadata.schema.json](./schemas/v1/metadata.schema.json) validates `metadata.json`.

The [full catalog](./v1/full/core/metadata.json) and [minimal catalog](./v1/minimal/core/metadata.json) reference the shared schemas relative to their own directories (`../../../schemas/v1/`). This full catalog excerpt shows the documented `NOP` and one alias.

```json
{
  "$schema": "../../../schemas/v1/metadata.schema.json",
  "test_schema": "../../../schemas/v1/8080.schema.json",
  "version": "1.0",
  "syntax_version": 5,
  "cpu": "8080",
  "cpu_detail": "Intel 8080, all 256 opcodes including 12 undocumented aliases",
  "source": "software",
  "hardware_verified": false,
  "profile": "full",
  "subset": "core",
  "tests_per_opcode": 5000,
  "total_tests": 1280000,
  "cycle_fields": ["machine_cycle", "t_state", "kind", "address", "data", "pins", "wz"],
  "wz_model": "vm80a r16_wz after phase 2, initialized by JMP to initial PC",
  "register_sample": "Next fetch T3, or first halt TW. PC is the next fetch address.",
  "pin_masks": {
    "SYNC": 1,
    "DBIN": 2,
    "WR_N": 4,
    "WAIT": 8,
    "INTE": 16,
    "HLDA": 32
  },
  "opcodes": {
    "00": {
      "status": "defined",
      "mnemonic": "NOP",
      "bytes": 1,
      "sha256": "3b75b1e3726dab0ae9641e81184fca5a82ac1e563dd74e6cc6b4b59a3b0878a5"
    },
    "08": {
      "status": "undefined",
      "alias_of": "00",
      "mnemonic": "NOP",
      "bytes": 1,
      "sha256": "7e40678748ed2ece4c770c15b889f51a7ff6b264c3c980075609f0dc01ad6bb6"
    }
  }
}
```

- Both catalogs list all 256 bytes. The 244 documented entries have `"status": "defined"`. The 12 aliases have `"status": "undefined"` and an `alias_of` field containing the documented opcode in hex.
- Each `sha256` digest covers the corresponding compressed `XX.json.gz` file.
- The full profile includes all 256 files, a uniform `tests_per_opcode` of 5,000, `seed`, and `randomization`. The minimal profile lists the case counts for all 256 opcodes in `tests_per_opcode`.

## References

  - [Pastraiser's Intel 8080 Opcode Table](https://www.pastraiser.com/cpu/i8080/i8080_opcodes.html)
  - [Optables' 8080 Opcode Table](https://tobiasvl.github.io/optable/intel-8080/classic)
  - [Intel 8080 Microcomputer Systems User's Manual (Sep 1975)](https://bitsavers.trailing-edge.com/components/intel/MCS80/98-153B_Intel_8080_Microcomputer_Systems_Users_Manual_197509.pdf)
  - [Intel MCS-80 User's Manual (Oct 1977)](https://bitsavers.trailing-edge.com/components/intel/MCS80/98-153D__MCS-80_Users_Manual_Oct77.pdf)
  - [Intel 8080/8085 Assembly Language Programming Manual (May 1981)](https://bitsavers.trailing-edge.com/components/intel/MCS80/9800301D_8080_8085_Assembly_Language_Programming_Manual_May81.pdf)
  - [Intel Component Data Catalog (1978, includes 8080A datasheets)](https://bitsavers.trailing-edge.com/components/intel/_dataBooks/1978_Intel_Component_Data_Catalog.pdf)
  - [vm80a (KR580VM80A Verilog RTL core)](https://github.com/1801BM1/vm80a)
  - [KR580VM80A Die Reverse Engineering (ZeptoBars)](https://zeptobars.com/en/read/KR580VM80A-intel-i8080-verilog-reverse-engineering)
  - [KR580VM80A Die Photography](https://zeptobars.com/en/read/kr580vm80a2)
  - [50 Years Ago: Celebrating the Influential Intel 8080](https://www.intel.com/content/www/us/en/newsroom/news/50-years-ago-the-influential-intel-8080.html)

## Reference Emulators

  - [amelliyaa/intel8080](https://github.com/amelliyaa/intel8080/) - Passes with 100% accuracy, architecturally and cycle-accurately
  - [superzazu/8080](https://github.com/superzazu/8080) - Passes with 100% accuracy, architecturally (See [Issue #9](https://github.com/superzazu/8080/issues/9))

## Related Test Suites

  - [Z80 Test Suite](https://github.com/SingleStepTests/z80)
  - [Classic CP/M 8080 CPU Diagnostics (`TST8080`, `CPUTEST`, `8080PRE`, `8080EXM`)](https://altairclone.com/downloads/cpu_tests/)

## Other Intel Test Suites

  - [Intel 8088](https://github.com/SingleStepTests/8088)
  - [Intel 8086](https://github.com/SingleStepTests/8086)
  - [NEC V20](https://github.com/SingleStepTests/v20)
  - [NEC V30](https://github.com/SingleStepTests/v30)
  - [Intel 80186](https://github.com/SingleStepTests/80186)
  - [Intel 80286](https://github.com/SingleStepTests/80286)
  - [Intel 80386](https://github.com/SingleStepTests/80386)

## Special Thanks To
 
  - Federico Faggin, Masatoshi Shima, and Stanley Mazor for designing the 8080
  - [Vslav](1801ВМ1@gmail.com) for reverse-engineering the KR580VM80A
  - [ArkoSammy12](https://github.com/ArkoSammy12/jemu/) for pepetually requesting 8080 SSTs (and beta-testing!)
  - [/r/EmuDev](https://old.reddit.com/r/emudev) and the [r/EmuDev Discord](https://discord.gg/dkmJAes)
  - Thomas Harte for starting the SingleStepTests project
