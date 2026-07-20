# RISC-V Assembler in C++ — Design Document

| Field | Value |
|-------|-------|
| **Title** | Educational RISC-V Assembler (`riscv-asm`) |
| **Author** | randomtiwary (design drafted with Grok assistance) |
| **Date** | 2026-07-20 |
| **Status** | Draft (revised after design review) |
| **Revision** | 2026-07-20 — addressed design-review issues 1–17 |
| **Proposed path** | `/home/personal/work/riscv-asm` |
| **Proposed GitHub** | `https://github.com/randomtiwary/riscv-asm` |
| **Audience** | Learners of compilers / systems (including the author); senior engineers reviewing progressive PRs |
| **Language / build** | C++20, CMake ≥ 3.20, Ninja preferred |
| **Primary ISA** | RV32I (+ selected pseudoinstructions + small directive dialect) |
| **Primary output** | ELF32 little-endian relocatable objects (`ET_REL`, `EM_RISCV`) |
| **Golden reference** | `llvm-mc` / `llvm-objdump` from `/home/personal/local/llvm21-assert` (riscv32 target available) |
| **Local references** | `Downloads/risc-v-asm-manual.pdf` (Shakti), `Downloads/rvalp.pdf` (Winans) |

---

## Overview

This document designs a **hand-written, educational RISC-V assembler** in modern C++. The assembler will read a deliberately small but non-trivial assembly dialect, tokenize and parse it, maintain a symbol table, resolve labels and immediates (including PC-relative branches and jumps), encode RV32I machine instructions across all six base formats (R/I/S/B/U/J), and emit either a raw binary / hex dump (early milestones) or a proper **ELF relocatable object file** (later milestones) that can be inspected with `llvm-objdump` / `llvm-readelf` and compared against `llvm-mc` golden output.

This is a **learning project**, not a production GNU `as` replacement. Scope is large enough to force real assembler concepts—multi-format encoding, two-pass layout, fixups/relocations, sections, symbol binding—while small enough that each concept can land in an independently reviewable PR. Implementation proceeds **slowly, PR by PR**: **PR 4** proves encodings via unit tests (optional CLI demo of a hard-coded word); **PR 6c** is the first end-to-end *source → hex/bin* milestone; later PRs add sections, pseudos, ELF, relocs, and golden tests.

The project is **greenfield**. There is no existing assembler codebase to extend. Code will live under `/home/personal/work/riscv-asm`. **Layout** (lib + CLI + tests + examples + CMake FetchContent) is inspired by the author's other educational C++ projects (`tinylsm`, `lsm-kv`, `gpuprof`, `edu-onnx-runtime`); those peers are primarily **C++17**, while this project intentionally chooses **C++20** (see A7). The assembler must **not** wrap LLVM MC; LLVM is used only as an optional **oracle** for golden tests and for object inspection.

---

## Background & Motivation

### What an assembler does

An assembler is a specialized translator:

```
assembly source  →  machine code bytes (+ symbols + relocations)
```

Unlike a high-level compiler, the mapping is mostly local and mechanical: each instruction mnemonic maps to a fixed encoding format; immediates and labels become bitfields or relocation records. The non-trivial parts are:

1. **Lexical / syntactic structure** of the dialect (registers, immediates, addressing modes, labels, directives).
2. **Symbol resolution** — labels defined later than their uses (forward references).
3. **Layout** — assigning addresses within sections (`.text`, `.data`, …).
4. **Encoding** — packing opcode / funct / register / immediate fields correctly (RISC-V immediates are scrambled for hardware decode friendliness).
5. **Object emission** — packaging bytes, symbols, and relocation entries so a linker (or a simple loader) can finish the job.

### Why RISC-V?

RISC-V is ideal for learning assemblers:

- **Fixed 32-bit base encodings** (until compressed `C` is added) — easy to dump and compare.
- **Only six instruction formats** for the integer base (R, I, S, B, U, J), each with a clear field layout.
- **Clean register file** (`x0`–`x31`) with well-known ABI aliases.
- **Excellent open documentation** and available reference tools (`llvm-mc -arch=riscv32` works on this machine).
- Local PDFs already on hand: Shakti *RISC-V Assembly Language Programmer Manual* and Winans *RISC-V Assembly Language Programming* (`rvalp`).

### Why build one (instead of only reading `gas` / LLVM MC)?

Production assemblers are optimized, multi-target, and dialect-heavy. Writing a tiny one teaches the pipeline end-to-end:

| Concept | Where it appears |
|---------|------------------|
| Lexing | comments, numbers (`0x`, `0b`), symbols, `%hi`/`%lo` (optional later) |
| Parsing | instruction operands, memory operands `imm(rs1)`, directives |
| Tables | mnemonic → format + opcode/funct fields |
| Two-pass / fixups | forward branches, `jal` to labels |
| Relocation | unresolved external symbols in ELF `.rela.text` |
| Object format | ELF headers, sections, symbol table, string table |

### Current state

| Resource | Detail |
|----------|--------|
| Workspace | Greenfield; create `/home/personal/work/riscv-asm` |
| Host | Ubuntu 22.04, g++ 12.3, CMake 4.3.1 (require ≥ 3.20), Ninja available via tooling |
| LLVM | System `llvm-mc` 14; local **LLVM 21.1.8 assert** build at `local/llvm21-assert/` with **riscv32/riscv64** targets — preferred golden/oracle path |
| GNU RISC-V binutils | `riscv64-unknown-elf-as` **not** installed; do not hard-depend on it |
| Specs / books | `Downloads/risc-v-asm-manual.pdf`, `Downloads/rvalp.pdf` |
| Prior art in workspace | CMake lib+tests+examples layout inspired by `tinylsm` / `lsm-kv` (those use C++17; we use C++20) |

### Pain points we accept by design

- Not full GAS / LLVM dialect compatibility.
- Not RV64, floating-point (F/D), vector (V), or compressed (C) in the initial track.
- Not a linker, debugger, or disassembler product (a tiny disassembler helper for tests is OK).
- Not macro assembler / `.rept` / full preprocessor.
- Not competitive performance; clarity wins over micro-optimization.

---

## Goals & Non-Goals

### Goals

1. **Correct RV32I encoding** for the full base integer instruction set (all R/I/S/B/U/J formats).
2. **Readable modular C++20** with clear module boundaries (lexer, parser, symbols, encode, object, diagnostics, CLI).
3. **Incremental PR plan** (**15 mergeable PRs**: 1–5, 6a, 6b, 6c, 7–13) where each PR is mergeable, tested, and teaches one concept.
4. **Visible early results**: by **PR 4**, unit tests (and optional hard-coded `--encode-demo`) prove known encodings (e.g. `addi x1,x0,42` → `0x02a00093`); by **PR 6c**, the CLI assembles real `.s` sources to raw hex/bin (`v0.1-raw`).
5. **Real object files**: emit ELF32 relocatable `.o` with `.text`/`.data`/`.bss`, symbol table, and a minimal relocation set.
6. **Testability**: unit tests per component; golden encoding tests vs `llvm-mc` when available; sample programs under `examples/`.
7. **Diagnostics**: file/line/column errors that are good enough to debug student-written assembly.
8. **Dialect documentation**: a short `docs/dialect.md` describing what we accept (so scope is explicit).

### Non-Goals

| Non-goal | Rationale |
|----------|-----------|
| Full GNU `as` / LLVM dialect compatibility | Infinite surface area; obscures learning |
| RV64I / multi-XLEN | Doubles edge cases (LWU, ADDIW, …); phase later if desired |
| RVC compressed 16-bit encodings | Variable-length stream + alignment complexity; optional late PR |
| F/D/V/A extensions (except optional M) | Out of initial challenge budget |
| Full linker | Separate project; we only emit `ET_REL` |
| Assembler macros, `.if`/`.macro`, C preprocessor | Pedagogy cost high; optional far future |
| Production hardening / fuzzing CI at scale | Lightweight threat model only (see Security) |
| Wrapping LLVM MC as the engine | Defeats the educational purpose |
| Capstone / Keystone as encode engines | Same educational issue as wrapping MC |
| `%hi` / `%lo` / `%pcrel_*` in v0.3 | Hard non-goal (K18); post-v0.3 stretch only |
| In-tree disassembler in v0.3 | Prefer `llvm-objdump` (K19) |

### Stretch (post-v0.3 only; not in core plan)

- RV32M (`mul`, `mulh*`, `div*`, `rem*`) — **PR 13**; reuses R-type encoder; high value / low cost.
- `%hi` / `%lo` / `%pcrel_hi` / `%pcrel_lo` reloc expression operators — **hard non-goal for v0.3**; post-v0.3 only.
- Tiny internal disassembler for round-trip tests — prefer `llvm-objdump` subprocess until then.
- Link with system `ld.lld` + run under `qemu-riscv32` if installed.

---

## Key Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| K1 | **ISA = RV32I base + curated pseudos + small directive set**; **RV32M in PR 13** | Full six formats + branches/labels without RV64/C complexity. Pseudos teach expansion. M is pure R-type table growth. |
| K2 | **Project root** = `/home/personal/work/riscv-asm` | Matches other educational worktrees under `work/`. |
| K3 | **C++20 + CMake ≥ 3.20 + static library `librvasm` + CLI `rvasm`** | `std::span`, designated initializers, `std::string_view`. **Layout** inspired by `tinylsm`/`lsm-kv` (those are C++17); C++20 is an intentional upgrade (A7), not peer parity. |
| K4 | **Pipeline: Source → Tokens → AST → lower_pseudos → Pass1 (layout + Fixup worklist) → Pass2 (encode) → Emit** | Teaching-oriented two-pass with an explicit fixup worklist for every relocatable/symbolic operand site (see Pass model). |
| K5 | **Early emit = raw `.bin` + hex dump; later emit = ELF32 LE relocatable** | Early dopamine + encoding confidence; ELF teaches sections/symbols/relocs without blocking first encodings. |
| K6 | **Dialect is "Rvasm"** — GNU-inspired but **documented subset**, not full GAS | Avoids unbounded compatibility work while remaining familiar (`addi a0, zero, 1`, `.text`, `.globl`). |
| K7 | **Two-pass with explicit Fixup worklist (model 3)** — Pass 1 assigns `stmt_offset`, defines all symbols, records a Fixup for **every** label/relocatable operand; Pass 2 encodes from symbol table + worklist | After Pass 1 completes, all *local* labels are defined, so Pass 2 never needs a residual "unresolved-only" queue for locals. Locals are patched in place; undefs become ELF relocs. |
| K8 | **Instruction table is data-driven** (`InstDesc`); free `ident` mnemonic + table lookup (not a table-driven parser) | Adding M or more ops is table rows, not new parsers per mnemonic. |
| K9 | **Golden tests optional** (`RVASM_GOLDEN_TESTS` auto-OFF if `llvm-mc` missing); compare **ordered LE words from `.text` only** | Available on author machine; fixture policy excludes `call`/undefs until PR 10+. |
| K10 | **No LLVM/MC linkage** into the assembler binary | Learning constraint; only subprocess oracle for tests. |
| K11 | **Little-endian host and target** | Host is x86_64 LE; RISC-V ELF we emit is LE; simplifies byte packing. |
| K12 | **GoogleTest via FetchContent** for unit tests | Consistent with modern educational CMake projects; no system package required. |
| K13 | **Single translation unit ownership per component** under `src/<component>/` with public headers in `include/rvasm/` | Clear PR boundaries. |
| K14 | **In-assembler resolve for defined locals; ELF relocs only for undefined symbols.** For `call`/`tail`: **defined same-section** → patch `auipc`+`jalr` immediates in-assembler (no reloc; see **call/tail resolution**); **undefined** → **`R_RISCV_CALL_PLT` (type 19)** at `auipc` (llvm-mc 21). For `.word ext`: **`R_RISCV_32` (type 1)**. | Dual path required for recursive `call fib` vs external `call foo`; `%pcrel_hi`/`%lo` source syntax still post-v0.3. |
| K15 | **ABI register names accepted** (`zero`, `ra`, `sp`, `a0`–`a7`, …) **and** `xN` | Usability without special-casing encodings (both map to 0–31). |
| K16 | **Alignment: implement `.p2align n` only; `.align n` is an alias of `.p2align n`** with a dialect note that this is *not* full GAS `.align` | Avoids arch-dependent GAS `.align` ambiguity (PR 7). |
| K17 | **`.bss`: support `.zero n` while current section is `.bss` only; no `.comm`/`.common` in v0.3** | Enough for BSS pedagogy without common-symbol rules. |
| K18 | **`%hi` / `%lo` / `%pcrel_*` are hard non-goals for v0.3** | Keep reloc PR focused on `CALL_PLT` + `R_RISCV_32`. |
| K19 | **Disassembly for tests = `llvm-objdump` subprocess**; no in-tree disassembler until stretch | Less code; oracle-aligned. |
| K20 | **License = MIT** | Personal learning repo; simple. |
| K21 | **Hand-rolled ELF writer** (no libelf/libbfd) | Pedagogy: learner writes headers, sh_link/sh_info, symtab sort. |
| K22 | **`lower_pseudos` runs after parse and before Pass 1**; every multi-instr pseudo has a **fixed size known before layout** (`call`/`tail` = 8 bytes; `li` = 4 or 8) | Pass 1 never re-expands; location counters stay stable. |
| K23 | **PC-relative formula**: `offset = target_address − pc_of_this_instruction` (not next-PC); cross-section local branches **and** cross-section local `call`/`tail` are **errors in v1** | Implementable rule for B/J and call pairs; prevents silent wrong encodings. |
| K25 | **`call`/`tail` dual resolution** (normative algorithm in ISA section): lower to fixed 8-byte `auipc`+`jalr`; local same-section → hi/lo patch; undef → `R_RISCV_CALL_PLT`; other-section defined → error | Closes recursive/`fibonacci.s` path without always emitting relocs |
| K24 | **Status is a simple ok/message type + `StatusOr<T>`** — inspired by, but **not** identical to, `lsm-kv` (which uses typed codes and has no `StatusOr`) | Avoid false parity claims; keep API tiny for learning. |


## ISA Subset Proposal

### In scope — RV32I base (encode all of these)

These cover every base format and are the minimum "real assembler" bar.

| Group | Mnemonics | Format |
|-------|-----------|--------|
| Upper immediate | `lui`, `auipc` | U |
| Jumps | `jal`, `jalr` | J, I |
| Branches | `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu` | B |
| Loads | `lb`, `lh`, `lw`, `lbu`, `lhu` | I |
| Stores | `sb`, `sh`, `sw` | S |
| Immediates | `addi`, `slti`, `sltiu`, `xori`, `ori`, `andi`, `slli`, `srli`, `srai` | I |
| Register-register | `add`, `sub`, `sll`, `slt`, `sltu`, `xor`, `srl`, `sra`, `or`, `and` | R |
| System | `ecall`, `ebreak`, `fence` | I / special |

**Count:** ~40 real instructions — enough challenge, still enumerable in one encoding table.

### In scope — curated pseudoinstructions (expand in parser/lowerer)

Pseudos are high learning value: students write them constantly; expansion shows that "assembly" is not 1:1 with machine ops.

| Pseudo | Expansion (illustrative) |
|--------|---------------------------|
| `nop` | `addi x0, x0, 0` |
| `mv rd, rs` | `addi rd, rs, 0` |
| `not rd, rs` | `xori rd, rs, -1` |
| `neg rd, rs` | `sub rd, x0, rs` |
| `seqz rd, rs` | `sltiu rd, rs, 1` |
| `snez rd, rs` | `sltu rd, x0, rs` |
| `beqz rs, off` | `beq rs, x0, off` |
| `bnez rs, off` | `bne rs, x0, off` |
| `j offset` | `jal x0, offset` |
| `jal offset` (1-operand) | `jal x1, offset` |
| `jr rs` | `jalr x0, 0(rs)` |
| `ret` | `jalr x0, 0(x1)` |
| `li rd, imm` | See **`li` expansion algorithm** below (1 or 2 real ops) |
| `call label` | fixed **8 bytes** `auipc`+`jalr`; **local or external** resolution — see below (**PR 10**) |
| `tail label` | like `call` but link/`rd` = `x0`; same size and dual resolution — **PR 10** |

**Phase note:**
- **PR 8:** simple single-instr pseudos (`nop`, `mv`, `j`, `jal` 1-op, `jr`, `ret`, `beqz`, `bnez`, …) **and** multi-instr `li` (no relocs).
- **PR 10:** `call` / `tail` (local in-assembler patch **and** external `R_RISCV_CALL_PLT`).
- Lowering always runs **before Pass 1** so sizes are fixed (K22).

### `li` expansion algorithm (normative)

Given a 32-bit signed/unsigned immediate `imm` (truncate to 32 bits first):

```
lo = sext_12(imm[11:0])           # sign-extended 12-bit low part
hi = (imm - lo) >> 12             # arithmetic such that lui_field*4096 + lo == imm
                                  # equivalently: hi = ((imm + 0x800) >> 12) & 0xFFFFF
```

Decision tree:

1. **If `imm ∈ [-2048, 2047]`** → single instruction:  
   `addi rd, x0, imm`  (size = **4**)
2. **Else if `imm[11:0] == 0`** (equivalently `lo == 0` when `lo = sext_12(imm[11:0])`) → single instruction:  
   `lui rd, imm[31:12]`  (size = **4**), where the source immediate is the 20-bit U-field (GAS/llvm-mc semantics).
3. **Else** → two instructions (size = **8**):  
   `lui rd, hi`  
   `addi rd, rd, lo`  
   with  
   `lo = sext_12(imm[11:0])`  (signed, in `[-2048, 2047]`)  
   `hi = ((uint32_t)imm + 0x800u) >> 12`  (then take low 20 bits as the U-field)  
   so that `(hi << 12) + lo == imm` (mod 2³²).  
   **Critical:** when `imm[11] == 1`, sign-extension makes `lo` negative, so `hi` is **one greater** than a naïve `imm[31:12]`.

`lui` always takes the **20-bit field** (not a full 32-bit constant), matching GAS/llvm-mc. Unit-test edge cases: `0x7ff`, `0x800`, `0x1000`, `0x12345678`, `-1`, `0x80000000`.

### `call` / `tail` resolution (normative — K14, K25)

`call` and `tail` always expand to a **fixed 8-byte** pair **before Pass 1**. They are **not** a single J-type; the range is a full 32-bit PC-relative delta split across U + I immediates (same `+0x800` adjustment spirit as `li`).

#### Lowering (always)

| Pseudo | Instruction 0 (`offset`) | Instruction 1 (`offset+4`) |
|--------|--------------------------|----------------------------|
| `call label` | `auipc ra, 0`  (placeholder) | `jalr ra, ra, 0`  (placeholder) |
| `tail label` | `auipc x6, 0` *or* `auipc t1, 0` — **v1 choice: `auipc t1, 0` (`x6`)** | `jalr x0, t1, 0` |

**v1 register policy (document in dialect.md):**
- `call` uses **`ra` (`x1`)** as both `auipc` rd and `jalr` rd/rs1 (standard).
- `tail` uses **`t1` (`x6`)** as temporary for `auipc`/`jalr` rs1 and **`x0`** as `jalr` rd (does not clobber `ra`). Match common GAS/llvm-mc tail sequence; if a golden diverges on temp reg, lock the fixture to `t1`.

Pass 1 records a single Fixup of kind **`Call`** at the **`auipc` offset** (covers the pair). Do **not** name the kind only `CallPlt` — the same site may resolve local or external.

#### Pass 2 resolution

```
pc    = address of auipc  (= stmt_offset of the first half of the pair, section-relative in ET_REL)
// target_addr = symbol.value in same address space (section offset when both in same section)

if symbol is undefined:
    encode auipc with immU = 0
    encode jalr  with immI = 0
    emit Relocation {
      offset = pc,   // auipc
      type   = R_RISCV_CALL_PLT,  // 19
      symbol = sym,
      addend = 0
    }
    // No second reloc on jalr (matches llvm-mc 21 behavior for call)

else if symbol.defined && symbol.section == current_section:
    // int32_t arithmetic; wrap at 32 bits for RV32
    int32_t delta = (int32_t)(target_addr - pc);

    // Split delta into auipc U-imm and jalr I-imm with sign-extension adjustment:
    int32_t lo = (delta << 20) >> 20;          // sext of low 12 bits  OR: sext_12(delta & 0xFFF)
    // Prefer portable form:
    uint32_t udelta = (uint32_t)delta;
    int32_t  lo12   = (int32_t)((udelta & 0xFFFu) << 20) >> 20;  // signed [-2048,2047]
    uint32_t hi20   = (uint32_t)(delta - lo12) >> 12;            // equals (udelta + 0x800) >> 12
    // hi20 is placed in auipc imm[31:12] (20 bits).

    encode: auipc rd, hi20
    encode: jalr  rlink, rd, lo12     // rlink=ra for call; rlink=x0 for tail; rd=temp/ra as above

    // NO ELF relocation

else if symbol.defined && symbol.section != current_section:
    error: "call/tail to defined symbol in another section not supported in v1"
    // consistent with K23 cross-section policy for B/J

// Optional sanity (not required by ISA if delta fits 32-bit wrap):
// if implementing strict range checks beyond 32-bit wrap, document; RV32 call is defined mod 2^32.
```

**Worked micro-example (same section):**  
`pc = 0x20`, target `fib` at `0x00` → `delta = -0x20 = 0xFFFFFFE0`.  
`lo12 = sext_12(0xFE0) = -32`, `hi20 = 0` → `auipc ra, 0` ; `jalr ra, ra, -32`.

**Forward local:** `pc = 0x00`, target at `0x1000` → `delta = 0x1000`, `lo12 = 0`, `hi20 = 1` → `auipc ra, 1` ; `jalr ra, ra, 0`.

#### Tests required (PR 10)

| Case | Expect |
|------|--------|
| Local backward `call` (e.g. recursive `call fib`) | both words patched; **no** reloc |
| Local forward `call` | both words patched; **no** reloc |
| `tail` local | same split; `jalr` rd = x0 |
| Undefined `call foo` | zeros + **one** `R_RISCV_CALL_PLT` at auipc |
| Defined other-section | diagnostic error |

Optional golden: local `call` word list vs llvm-mc (same-section).

### In scope — directives (minimal dialect)

| Directive | Purpose |
|-----------|---------|
| `.text`, `.data`, `.bss` | switch current section |
| `.section name` | named section (flags simplified) |
| `.globl` / `.global` | mark symbol global binding |
| `.local` | optional; mark local |
| `.byte`, `.half`, `.word` | emit data (comma-separated expressions) |
| `.ascii`, `.asciz` / `.string` | string data (`.asciz` adds NUL) |
| `.zero n` | emit `n` zero bytes |
| `.p2align n` | pad so location counter ≡ 0 (mod 2ⁿ); fill with zeros (or NOPs in `.text` optional—**v1: zeros**) |
| `.align n` | **alias of `.p2align n`** (K16; *not* full GAS `.align`) |
| `.equ name, expr` / `name = expr` | constant symbols (integer only in v1) |
| `.type` / `.size` | optional late; only if needed for prettier ELF |

**Not in v0.3:** `.comm` / `.common` (K17). Use `.zero` in `.bss` instead.

### Registers

Accept both:

- Absolute: `x0` … `x31`
- ABI: `zero`, `ra`, `sp`, `gp`, `tp`, `t0`–`t2`, `s0`/`fp`, `s1`, `a0`–`a7`, `s2`–`s11`, `t3`–`t6`

### Numbers & expressions (v1)

- Decimal, hex (`0x`), binary (`0b`), character (`'A'`)
- Unary `+`/`-`
- Binary `+` `-` `*` (simple, left-assoc); parentheses
- **Expression model:** recursive **`Expr` AST** produced by the parser (`Int | Unary | Binary | SymbolRef | Dot`); evaluated during Pass 2 (or when all operands of a data directive are constant). Not a single-pass fold-only evaluator—keeps binary ops teachable.
- **Label differences** (`L2 - L1`) allowed only when both symbols are **defined in the same section** after Pass 1; otherwise error (or reloc later—not v1).
- **`.` (location counter)** allowed in expressions as "current statement's section offset" known from Pass 1.
- **Not in v1:** full GAS expression machinery, bitwise ops, `%hi`/`%lo` (K18)

### Explicitly out of initial ISA subset

| Excluded | Why |
|----------|-----|
| RV64I | Extra widths/ops; revisit later |
| RVC | 16-bit variable length |
| F/D/Q | FP register file + formats |
| A (atomics) | Encoding ok but niche for learning path |
| Zicsr CSR ops (`csrrw`, `csrr`, …) | Explicitly rejected in v0.3 dialect—students often expect them; document in `docs/dialect.md` "explicitly rejected" list. Optional post-v0.3 table rows. |
| Privilege/system beyond `ecall`/`ebreak`/`fence` | Needs CSR/context |
| Compressed load/store sugar, `%gprel`, `%hi`/`%lo` | ABI sophistication; hard non-goal for v0.3 (K18) |
| RVC / RV64 / F/D/V | Complexity vs learning value (see Non-Goals) |

### Optional phase-in: RV32M

After core ELF works, add M as pure R-type:

`mul`, `mulh`, `mulhsu`, `mulhu`, `div`, `divu`, `rem`, `remu`

This is an excellent "extension PR": almost no parser change, table + tests only.

### Encoding reference (field layouts)

All instructions are **32-bit little-endian** in memory.

```
R-type:  funct7 | rs2 | rs1 | funct3 | rd | opcode
I-type:  imm[11:0] | rs1 | funct3 | rd | opcode
S-type:  imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode
B-type:  imm[12|10:5] | rs2 | rs1 | funct3 | imm[4:1|11] | opcode
U-type:  imm[31:12] | rd | opcode
J-type:  imm[20|10:1|11|19:12] | rd | opcode
```

**Critical learning point:** B- and J-type immediates are **not** contiguous in the instruction word. The encoder must slice and place bits explicitly. Document this next to `encode_b` / `encode_j` with a diagram in `docs/encoding.md`.

Opcode examples (hex, low 7 bits):

| Instr | opcode | funct3 | funct7 / notes |
|-------|--------|--------|----------------|
| `add` | `0x33` | `0x0` | `0x00` |
| `sub` | `0x33` | `0x0` | `0x20` |
| `addi` | `0x13` | `0x0` | imm |
| `lw` | `0x03` | `0x2` | imm |
| `sw` | `0x23` | `0x2` | imm split |
| `beq` | `0x63` | `0x0` | imm split |
| `jal` | `0x6F` | — | imm split |
| `jalr` | `0x67` | `0x0` | imm |
| `lui` | `0x37` | — | imm |
| `auipc` | `0x17` | — | imm |
| `ecall` | `0x73` | `0` | imm=0 |
| `ebreak` | `0x73` | `0` | imm=1 |
| `fence` (default) | `0x0F` | `0x0` | word **`0x0ff0000f`** (`pred=iorw`, `succ=iorw`, `fm=0`) |

### System / fence encoding (normative for v1)

| Form | Encoding |
|------|----------|
| `ecall` | I-type-like: opcode `0x73`, funct3=0, rd=0, rs1=0, imm=0 → `0x00000073` |
| `ebreak` | same with imm=1 → `0x00100073` |
| `fence` (bare) | opcode `0x0F`, funct3=0, rd=0, rs1=0, `fm\|pred\|succ` = `0x0ff` in imm field → **`0x0ff0000f`** (matches llvm-mc default) |
| `fence pred, succ` (optional v1) | same layout; `pred`/`succ` are sets of letters `i`,`o`,`r`,`w` mapped to the 4-bit predecessor/successor fields (bits imm[7:4] / imm[3:0]); `fm` = 0 |

**Bit layout of `fence`:**

```
31:28 fm | 27:24 pred | 23:20 succ | 19:15 rs1=0 | 14:12 funct3=0 | 11:7 rd=0 | 6:0 opcode=0001111
```

**Defer:** `fence.i` (Zifencei) unless added as an explicit optional row later. Do not accept CSR mnemonics.

---

## Proposed Design

### Repository layout

```
/home/personal/work/riscv-asm/
├── CMakeLists.txt
├── cmake/
│   └── rvasm_version.h.in
├── README.md
├── docs/
│   ├── dialect.md          # accepted syntax
│   ├── encoding.md         # format diagrams + bit packing
│   ├── pipeline.md         # assembler passes
│   └── elf.md              # what we emit
├── include/rvasm/
│   ├── version.h
│   ├── ids.h               # SymbolId, SectionId
│   ├── status.h            # Status / StatusOr
│   ├── source_loc.h        # file/line/col
│   ├── source_manager.h    # file buffers + line lookup for carets
│   ├── diagnostics.h
│   ├── token.h
│   ├── lexer.h
│   ├── ast.h
│   ├── parser.h
│   ├── symbol_table.h
│   ├── section.h
│   ├── inst_table.h
│   ├── encoder.h
│   ├── fixup.h
│   ├── assembler.h         # driver: assemble file → ObjectFile
│   ├── object_file.h
│   ├── raw_writer.h
│   ├── elf_writer.h
│   └── cli_support.h
├── src/
│   ├── version.cpp
│   ├── diagnostics/
│   │   ├── diagnostics.cpp
│   │   └── source_manager.cpp
│   ├── lex/
│   │   └── lexer.cpp
│   ├── parse/
│   │   ├── ast.cpp
│   │   └── parser.cpp
│   ├── sema/
│   │   ├── symbol_table.cpp
│   │   ├── section.cpp
│   │   └── lower_pseudos.cpp   # PR 8 / PR 10 expansions
│   ├── encode/
│   │   ├── inst_table.cpp
│   │   ├── encoder.cpp
│   │   └── fixup.cpp
│   ├── object/
│   │   ├── object_file.cpp
│   │   ├── raw_writer.cpp
│   │   └── elf_writer.cpp
│   ├── driver/
│   │   └── assembler.cpp
│   └── tools/
│       └── rvasm_main.cpp  # CLI
├── tests/
│   ├── CMakeLists.txt
│   ├── test_lexer.cpp
│   ├── test_parser.cpp
│   ├── test_encoder.cpp
│   ├── test_symbols.cpp
│   ├── test_assembler.cpp
│   ├── test_pseudos.cpp
│   ├── test_elf.cpp
│   ├── golden/             # optional: .s + .expected LE word lists
│   │   ├── CMakeLists.txt
│   │   └── ...
│   └── fixtures/
│       └── *.s
├── examples/
│   ├── hello_addi.s
│   ├── branch_loop.s
│   ├── load_store.s
│   ├── call_external.s
│   └── fibonacci.s
└── scripts/
    ├── golden_compare.sh   # compare ordered LE .text words vs llvm-mc
    └── smoke.sh
```

### High-level architecture

```mermaid
flowchart LR
  subgraph frontend
    SRC[".s source"] --> LEX[Lexer]
    LEX --> TOK[Token stream]
    TOK --> PAR[Parser]
    PAR --> AST[AST / Statement list]
  end

  subgraph middle
    AST --> LOW[lower_pseudos fixed sizes]
    LOW --> PASS1[Pass 1: layout + define symbols + Fixup worklist]
    PASS1 --> ST[Symbol table]
    PASS1 --> SEC[Section buffers + stmt_offset]
    PASS1 --> FX[Fixup worklist all symbolic sites]
    PASS1 --> PASS2[Pass 2: encode from offsets + symbols]
    ST --> PASS2
    SEC --> PASS2
    FX --> PASS2
    PASS2 --> OBJ[ObjectFile IR]
  end

  subgraph backend
    OBJ --> RAW[RawWriter hex/bin]
    OBJ --> ELF[ElfWriter .o]
  end

  RAW --> OUT1[".bin / stdout hex"]
  ELF --> OUT2[".o ELF32"]
```

### Assembler pipeline (detailed)

```mermaid
sequenceDiagram
  participant CLI as rvasm CLI
  participant A as Assembler
  participant L as Lexer
  participant P as Parser
  participant Low as lower_pseudos
  participant S as SymbolTable
  participant E as Encoder
  participant W as Writer

  CLI->>A: assemble(path, options)
  A->>L: tokenize(source)
  L-->>A: tokens
  A->>P: parse(tokens)
  P-->>A: Unit (statements)
  A->>Low: expand pseudos (fixed sizes)
  Low-->>A: real-instruction AST
  Note over A,S: Pass 1 — full scan (all labels become defined)
  loop each statement
    A->>S: define label at (section, location_counter)
    A->>A: record stmt_offset; grow section size
    A->>A: push Fixup for EVERY symbolic/relocatable operand
  end
  Note over A,E: Pass 2 — encode from offsets + symbol table
  loop each instruction / data item (by stmt_offset)
    A->>S: lookup symbols (locals now all defined)
    alt symbol defined (same section for B/J)
      A->>E: encode with resolved PC-relative/absolute imm
      E-->>A: u32 word
      A->>A: write LE bytes at stmt_offset
    else symbol undefined
      A->>E: encode placeholder (imm=0)
      A->>A: emit ELF Relocation
    end
  end
  A->>W: emit ObjectFile
  W-->>CLI: output path / diagnostics
```

### Pass model (normative — model 3)

We use **two-pass assembly with an explicit Fixup worklist**, not pure two-pass-without-fixups and not one-pass backpatching.

#### Pipeline order

1. **Lex** → **Parse** → AST  
2. **`lower_pseudos`** — expand all pseudos to real instructions with **fixed sizes** (K22). After this, every instruction is 4 bytes except multi-instr sequences already expanded into multiple 4-byte stmts (`li` → 1 or 2 stmts; `call`/`tail` → 2 stmts of 4).  
3. **Pass 1 (layout)** — single forward walk of the *lowered* AST:  
   - Maintain `current_section` and per-section `location_counter`.  
   - On **label**: `SymbolTable.define(name, section, location_counter)`.  
   - On **instruction / data**: store `stmt.offset = location_counter`, then grow the counter by the known size (4 for one RV32I word; data by directive size; alignment inserts padding).  
   - For **every** operand that is symbolic or otherwise relocatable (label target of B/J, symbol in `.word`, future call reloc site, etc.), append a **`Fixup`** `{section, offset, kind, symbol, addend, loc}` — **not only** forward/unresolved refs. After Pass 1 ends, **all local labels that appear in the unit are defined** (or diagnostics for never-defined uses wait until Pass 2).  
4. **Pass 2 (encode)** — walk statements using **stored `stmt_offset`** (do **not** re-derive by resetting a free-running counter alone; offsets from Pass 1 are authoritative, especially with alignment).  
   - Resolve each Fixup / operand via the symbol table.  
   - **Defined local, same section (B/J):**  
     `offset = target_address − pc_of_this_instruction`  
     where `pc_of_this_instruction = stmt_offset` within the section (relocatable objects use section-relative addresses; the difference is what matters). Encode into the instruction word; **no ELF reloc**.  
   - **Defined local, different section (B/J):** **hard error in v1** (K23).  
   - **Undefined symbol:** encode placeholder (usually 0) and add a **`Relocation`** for the ELF writer.  
   - **`call`/`tail` (FixupKind::Call):** follow the dual-path algorithm in **`call`/`tail` resolution** (local hi/lo patch vs `R_RISCV_CALL_PLT`).  
   - Range/alignment failures → diagnostics (see PC-relative rules below).

#### What "fixup" means here

- Fixups are a **worklist of every site that needed a symbol or PC-relative value**, recorded in Pass 1 for a clean Pass 2.  
- They are **not** "only forward references." After Pass 1, forward locals are already in the symbol table; Pass 2 still uses the worklist (or equivalently re-walks operands) to compute immediates.  
- **Local defined symbols never require ELF relocs under the v1 policy** (K14).

#### PC-relative rules (B-type / J-type) — implementable

1. **Formula:** `offset = target_address − pc_of_this_instruction`  
   - `pc_of_this_instruction` is the address (section offset in `ET_REL`) of the **instruction being encoded**, **not** PC+4 / "next instruction."  
2. **Alignment:** `offset` must be a multiple of 2 (bit 0 of the byte offset is always 0 and is not stored). Odd offsets or misaligned *targets* → **hard error** with a diagnostic.  
3. **Range:** after alignment check, B-type must fit signed 13-bit (`[-4096, 4094]`); J-type signed 21-bit (`[-1048576, 1048574]`). Out of range → **hard error**.  
4. **Cross-section:** local branch/jump to a label in another section → **error in v1** (suggest absolute addressing / linker later). External (undefined) symbols for B/J are out of scope for early PRs; after ELF, prefer error unless a reloc type is explicitly supported (v1 does not emit `R_RISCV_BRANCH` for cross-section convenience—keep it simple).

### Core data structures

#### Core type aliases and SourceManager

```cpp
// include/rvasm/ids.h
namespace rvasm {
  using SymbolId  = uint32_t;  // index into SymbolTable; 0 = invalid/none
  using SectionId = uint32_t;  // index into ObjectFile::sections; 0 = null/undef section
  constexpr SymbolId  kInvalidSymbol  = 0;
  constexpr SectionId kInvalidSection = 0;
}

// include/rvasm/source_manager.h
// Owns source file buffers, interns paths, maps SourceLoc → line text for carets.
class SourceManager {
public:
  // Load file or adopt string; returns file id used in SourceLoc.
  uint32_t add_file(std::string path, std::string contents);
  std::string_view path(uint32_t file_id) const;
  std::string_view line_text(uint32_t file_id, uint32_t line) const; // 1-based
  std::string_view contents(uint32_t file_id) const;
private:
  struct File { std::string path, text; std::vector<size_t> line_offs; };
  std::vector<File> files_;
};

struct SourceLoc {
  uint32_t file_id = 0;
  uint32_t line = 1;
  uint32_t col = 1;
};
```

`DiagEngine::print_all` uses `SourceManager` to print the source line and caret under `col`.

#### Status / StatusOr (not lsm-kv parity)

```cpp
// Simple ok/message Status + StatusOr<T>. Inspired by educational Status
// patterns (including lsm-kv's idea of explicit Status returns) but **not**
// the same API: lsm-kv uses typed codes (NotFound, IOError, …) and has no StatusOr.
class Status {
public:
  bool ok() const;
  std::string_view message() const;
  static Status OK();
  static Status Error(std::string msg);
};
template<typename T>
class StatusOr { /* ok → T; else Status */ };
```

Decision: **exceptions off for expected failures**; use Status. OOM may still terminate.

#### Tokens

```cpp
enum class TokenKind {
  Eof, Newline,
  Ident,       // includes register names; resolved later
  Directive,   // ".text" → text without leading dot stored in `text`
  Int, String, Char,
  Comma, LParen, RParen, Colon,
  Plus, Minus, Star,
  Percent,     // reserved; %hi/%lo rejected until post-v0.3
};

struct Token {
  TokenKind kind;
  std::string_view text;   // into SourceManager buffer
  int64_t int_value = 0;   // valid if Int
  SourceLoc loc;
};
```

#### Expressions and operands

```cpp
// Recursive expression AST (v1)
struct Expr {
  enum class Kind { Int, Symbol, Dot, Unary, Binary } kind;
  int64_t int_value = 0;
  SymbolId symbol = kInvalidSymbol; // or name interned pre-symbol-table
  std::string symbol_name;          // until interned
  char unary_op = 0;               // '+' / '-'
  char binary_op = 0;              // '+' / '-' / '*'
  std::unique_ptr<Expr> lhs, rhs;
  SourceLoc loc;
};

struct Operand {
  enum class Kind { Reg, ImmExpr, Mem, LabelTarget } kind;
  uint8_t reg = 0;                 // Reg, or Mem base
  std::unique_ptr<Expr> expr;      // ImmExpr displacement / data expr
  // Mem: expr (optional, default 0) + reg base — never bare label alone
  // LabelTarget: for B/J/jal targets — name in expr as Symbol or dedicated field
  std::string label;               // LabelTarget convenience
  SourceLoc loc;
};
```

#### Statements (`std::variant` — preferred)

```cpp
struct LabelOnlyStmt { std::string name; SourceLoc loc; }; // rare; usually prefix
struct InstructionStmt {
  std::string mnemonic;            // lowercased
  std::vector<Operand> operands;
  uint32_t offset = 0;             // filled in Pass 1
  SectionId section = kInvalidSection;
  SourceLoc loc;
};
struct DirectiveStmt {
  std::string name;                // without leading dot, lowercased
  std::vector<Operand> args;
  uint32_t offset = 0;
  SectionId section = kInvalidSection;
  SourceLoc loc;
};
struct EmptyStmt { SourceLoc loc; };

// Prefer variant over a wide tagged struct with unused fields.
using Statement = std::variant<LabelOnlyStmt, InstructionStmt, DirectiveStmt, EmptyStmt>;

// Label-at-start-of-line is handled by the parser as: define label, then
// parse optional instruction/directive on the same line as a separate Statement.
// Do **not** dual-encode "label prefix field + kind" on every statement.

struct TranslationUnit {
  uint32_t file_id;
  std::vector<Statement> stmts;
};
```

#### Instruction table, ResolvedOps, encoder

```cpp
enum class InstFormat { R, I, S, B, U, J, IShift, System, Fence };

struct InstDesc {
  std::string_view name;
  InstFormat format;
  uint8_t opcode;
  uint8_t funct3;
  uint8_t funct7;
  enum class Ops {
    None,          // ecall, ebreak
    RdImm,         // lui, auipc
    RdRs1Imm,      // addi, loads (imm is mem disp for loads via separate path)
    RdRs1Rs2,      // add, ...
    Rs1Rs2Off,     // branches
    RdOff,         // jal
    Rs2Rs1Imm,     // stores
    RdRs1Shamt,    // slli/srli/srai
    FenceOps,      // bare or pred,succ
    Jalr,          // see jalr forms below
  } ops;
};

// Values ready for bit packing after resolution / range checks.
struct ResolvedOps {
  uint8_t rd = 0, rs1 = 0, rs2 = 0;
  int32_t imm = 0;       // already PC-relative for B/J; field value for U (20-bit)
  uint8_t pred = 0xF;    // fence defaults iorw
  uint8_t succ = 0xF;
  uint8_t fm = 0;
};

class Encoder {
public:
  static StatusOr<uint32_t> encode(const InstDesc& desc, const ResolvedOps& ops);
  static uint32_t encode_r(uint8_t opc, uint8_t f3, uint8_t f7,
                           uint8_t rd, uint8_t rs1, uint8_t rs2);
  static StatusOr<uint32_t> encode_i(const InstDesc&, const ResolvedOps&);
  static StatusOr<uint32_t> encode_s(const InstDesc&, const ResolvedOps&);
  static StatusOr<uint32_t> encode_b(const InstDesc&, const ResolvedOps&);
  static StatusOr<uint32_t> encode_u(const InstDesc&, const ResolvedOps&);
  static StatusOr<uint32_t> encode_j(const InstDesc&, const ResolvedOps&);
  static StatusOr<uint32_t> encode_fence(const ResolvedOps&);
};
```

#### Fixups, sections, object

```cpp
enum class FixupKind {
  Branch12,   // B-type PC-relative
  Jump20,     // J-type PC-relative
  Abs32,      // .word symbol
  Call,       // auipc+jalr pair; offset = auipc. Pass2: local patch or R_RISCV_CALL_PLT
};

struct Fixup {
  SectionId section;
  uint32_t offset;       // instruction or data start
  FixupKind kind;
  SymbolId symbol;
  int64_t addend = 0;
  SourceLoc loc;
};

enum class SectionKind { Text, Data, Bss, Other };

struct Section {
  std::string name;
  SectionKind kind;
  uint32_t flags = 0;
  uint32_t align = 4;
  std::vector<uint8_t> bytes; // PROGBITS payload; empty for SHT_NOBITS
  uint32_t bss_size = 0;      // only for .bss; sh_size = bss_size; no file bytes
};

struct Symbol {
  std::string name;
  SectionId section = kInvalidSection;
  uint32_t value = 0;
  enum class Binding { Local, Global } binding = Binding::Local;
  enum class Type { Notype, Func, Object, Section } type = Type::Notype;
  bool defined = false;
};

struct Relocation {
  SectionId section;
  uint32_t offset;
  uint32_t type;         // ELF R_RISCV_* number
  SymbolId symbol;
  int64_t addend;
};

struct ObjectFile {
  std::vector<Section> sections; // [0] unused/null
  std::vector<Symbol> symbols;   // [0] empty symbol
  std::vector<Relocation> relocs;
};
```

### Lexer design

**Responsibilities**

- Map source `string_view` to tokens.
- Track line/column (handle `\n`, and `\` line continuation? **no** in v1).
- Skip whitespace; comments: `# ...` EOL and optional `//` / `/* */` — pick **`#` and `//`** for v1 (document it).
- Numbers: decimal, `0x`/`0X`, `0b`/`0B`; optional trailing width not needed.
- Strings: `"..."` with simple escapes (`\\`, `\n`, `\t`, `\0`, `\"`).
- Directives: `.ident` tokenized as `Directive` with text including or excluding the dot (pick excluding; store `text`).
- Registers are **not** special tokens — they are `Ident` resolved later (keeps lexer dumb).

**Error recovery:** on unknown char, emit diagnostic and skip one char so batch errors are possible.

### Parser design

**Strategy:** recursive-descent, statement-oriented. Mnemonics are free `ident` tokens validated against `InstDesc` / pseudo tables (not a separate keyword lexer).

```
unit       := { statement }
statement  := [ label ':' ] ( instruction | directive | /*empty*/ ) newline
instruction:= ident operand { ',' operand }
operand    := reg | expr '(' reg ')' | expr | label_ref
directive  := directive_tok [ operand { ',' operand } ]
expr       := term { ('+'|'-'|'*') term }
term       := ['+'|'-'] primary
primary    := Int | Char | Ident | '.' | '(' expr ')'
```

**Label forms:** `foo:` alone, or `foo: addi ...` on one line (two logical events: define label, then instruction).

#### Accepted operand shapes by mnemonic class (normative)

| Class | Mnemonics | Accepted forms | Reject |
|-------|-----------|----------------|--------|
| R | `add`, `sub`, … | `rd, rs1, rs2` | immediates, mem |
| I-arith | `addi`, `andi`, … | `rd, rs1, imm_expr` | mem, bare label as "address" |
| I-shift | `slli`, `srli`, `srai` | `rd, rs1, shamt` (0..31) | |
| Load | `lb`..`lhu` | `rd, imm(rs1)` or `rd, (rs1)` (imm=0) | **`rd, bare_label`** — error: "memory operand must be imm(rs1)" |
| Store | `sb`..`sw` | `rs2, imm(rs1)` or `rs2, (rs1)` | bare label |
| Branch | `beq`… | `rs1, rs2, target` where `target` is a **label** or a **numeric PC-relative byte offset** (GAS-like constant offset from *this* instruction; must be even and in B-range). **Not** an absolute virtual address. | mem; absolute addresses |
| `jal` | | `rd, target` or pseudo 1-op `target` — same target rules as branch but J-range | absolute addresses |
| `jalr` | | **(1)** `rd, rs1, imm` **(2)** `rd, imm(rs1)` **(3)** pseudo `jalr rs` → `jalr x1, 0(rs)` | bare label without base |
| U | `lui`, `auipc` | `rd, uimm20` | |
| System | `ecall`, `ebreak` | no operands | |
| Fence | `fence` | bare **or** `pred, succ` letter sets | |
| Pseudos | `li`, `mv`, … | per pseudo | |

**Bare-label loads/stores (`lw a0, foo`)** are **rejected in v1** with a clear diagnostic. No silent lowering to `auipc`+load (that needs `%pcrel_*`, post-v0.3).

#### Pseudo expansion

Dedicated `lower_pseudos(TranslationUnit&)` **after parse, before Pass 1** (K22):

- Single-instr: `nop`, `mv`, `not`, `neg`, `seqz`, `snez`, `beqz`, `bnez`, `j`, 1-op `jal`, `jr`, `ret`
- Multi-instr fixed size: `li` (4 or 8 bytes → 1–2 stmts), `call`/`tail` (always 8 → 2 stmts, PR 10)

### Symbol table


```cpp
class SymbolTable {
public:
  SymbolId intern(std::string_view name);
  Status define(SymbolId, SectionId, uint32_t value, SourceLoc);
  Status set_global(SymbolId);
  const Symbol* find(SymbolId) const;
  Symbol* find_mut(SymbolId);
  // Pass-1 forward refs: symbol may exist as undefined until define()
};
```

Rules:

- Redefinition of a defined label → error.
- Use of never-defined symbol at end of Pass 2 → either **error** (if no reloc support yet) or **undefined global** + relocation (after ELF PR).
- `.globl foo` before definition: create undefined global, then define fills value.

### Instruction encoder

Implement format packers with explicit masks/shifts — **no** reliance on compiler bitfields for wire layout (bitfield order is implementation-defined).

```cpp
inline uint32_t encode_r(uint8_t opc, uint8_t f3, uint8_t f7,
                         uint8_t rd, uint8_t rs1, uint8_t rs2) {
  return (uint32_t{f7} << 25) | (uint32_t{rs2} << 20) | (uint32_t{rs1} << 15) |
         (uint32_t{f3} << 12) | (uint32_t{rd} << 7) | opc;
}
```

For B-type, given signed `imm` (byte offset, must be even):

```
imm[12]   → bit 31
imm[10:5] → bits 30:25
imm[4:1]  → bits 11:8
imm[11]   → bit 7
```

For J-type:

```
imm[20]    → bit 31
imm[10:1]  → bits 30:21
imm[11]    → bit 20
imm[19:12] → bits 19:12
```

Range checks:

| Kind | Constraint |
|------|------------|
| I/S imm | `imm ∈ [-2048, 2047]` |
| B offset | even, `∈ [-4096, 4094]` |
| J offset | even, `∈ [-1048576, 1048574]` |
| U imm | `imm` fits bits [31:12] after alignment to 4K page chunk — typically user passes already-shifted or we accept both conventions; **document: `lui rd, imm` takes the upper 20 bits value as assemblers do** (GAS: `lui` immediate is the 20-bit field, not the full 32-bit constant). Match `llvm-mc` / GAS semantics for golden tests. |
| shamt | `0..31` for RV32 |

**GAS/LLVM `lui` semantics:** the immediate in source is the value placed in imm[31:12], not the full constant. `li` pseudo handles full constants. Mirror this.

**B/J encoding entry point (must implement):**

```cpp
// Before packing bits:
//   int32_t offset = (int32_t)target_value - (int32_t)pc_of_this_instruction;
//   if (offset & 1) return Error("misaligned branch/jump offset");
//   if (!fits_b(offset) /* or fits_j */) return Error("offset out of range");
//   then scramble bits per Appendix B
```

See Pass model §PC-relative rules for cross-section policy (error in v1).

### Object writers

#### RawWriter (early — through PR 7)

- **Single-section era (PR 6c):** write `.text` bytes only to `.bin` or stdout hex (`--hex`, default layout like `xxd -g 4` little-endian words).
- **Multi-section era (PR 7):** write a **section map file** (text) listing each section's name, size, and file offset, then concatenate **PROGBITS** payloads in order `.text` then `.data` into the `.bin`. **`.bss` is not written** (size only appears in the map). CLI: `-o out.bin`, `--hex`, `--section .text` to dump one section's bytes only.
- No symbols in raw mode. All local fixups must be resolved; undefined symbols → error until ELF+reloc PRs.

#### ElfWriter (PR 9+) — ELF v1 checklist (normative)

Emit **ELF32 little-endian**, `e_machine = EM_RISCV (243)`, `e_type = ET_REL (1)`. Hand-rolled (K21); no libelf.

##### Fixed `Elf32_Ehdr` values

| Field | Value |
|-------|-------|
| `e_ident[EI_MAG0..3]` | `0x7F 'E' 'L' 'F'` |
| `EI_CLASS` | `ELFCLASS32` (1) |
| `EI_DATA` | `ELFDATA2LSB` (1) |
| `EI_VERSION` | `EV_CURRENT` (1) |
| `EI_OSABI` | `ELFOSABI_NONE` (0) |
| `e_type` | `ET_REL` (1) |
| `e_machine` | `EM_RISCV` (243) |
| `e_version` | 1 |
| `e_entry` | 0 |
| `e_phoff` / `e_phnum` / `e_phentsize` | 0 (no program headers) |
| `e_flags` | **0** (pure RV32I, soft-float; document in `docs/elf.md`) |
| `e_ehsize` | 52 |
| `e_shentsize` | 40 |
| `e_shnum` | number of section headers including null |
| `e_shstrndx` | index of `.shstrtab` |

##### Minimum section list and suggested indices

| Index | Name | `sh_type` | `sh_flags` | Notes |
|------:|------|-----------|------------|-------|
| 0 | (null) | `SHT_NULL` | 0 | required |
| 1 | `.text` | `SHT_PROGBITS` | `ALLOC\|EXECINSTR` | |
| 2 | `.data` | `SHT_PROGBITS` | `ALLOC\|WRITE` | |
| 3 | `.bss` | `SHT_NOBITS` | `ALLOC\|WRITE` | **`sh_size = bss_size`; `sh_offset` any aligned; occupies no file bytes** |
| 4 | `.shstrtab` | `SHT_STRTAB` | 0 | section names |
| 5 | `.symtab` | `SHT_SYMTAB` | 0 | see links below |
| 6 | `.strtab` | `SHT_STRTAB` | 0 | symbol names |
| 7 | `.rela.text` | `SHT_RELA` | `INFO_LINK` optional | only if relocs exist (PR 10); omit section entirely if empty |
| 8 | `.rela.data` | `SHT_RELA` | | optional |

Indices may differ if empty sections are omitted; code should look up by name. Always keep null at 0.

##### Section layout algorithm (file image)

1. Write `Elf32_Ehdr` at offset 0.  
2. Append **section payloads** for each `SHT_PROGBITS` / `SHT_STRTAB` / `SHT_SYMTAB` / `SHT_RELA` section, each starting at an offset aligned to **max(4, sh_addralign)** (v1: align all to 4 is fine).  
3. **Do not** append bytes for `SHT_NOBITS` (`.bss`).  
4. Append the **section header table**; set `e_shoff` to its file offset.  
5. Fill each `sh_offset` / `sh_size` / `sh_addralign` / `sh_name` (index into `.shstrtab`).

##### String tables

- Contents are a sequence of **NUL-terminated** strings.  
- **Index 0 must be the empty string** (leading `'\0'`).  
- Section/symbol names are offsets into the appropriate table.

##### Symbol table rules (critical)

1. Symbol index 0 is the **empty symbol** (all zeros).  
2. **All `STB_LOCAL` symbols must appear before the first non-local (`STB_GLOBAL` / `STB_WEAK`).**  
3. `.symtab.sh_info` = **index of the first non-local symbol** (or `symtab_count` if all local).  
4. `.symtab.sh_link` = section index of `.strtab`.  
5. `.symtab.sh_entsize` = **16** (`sizeof(Elf32_Sym)`).  
6. Optional but recommended: emit **`STT_SECTION`** symbols for `.text`/`.data`/`.bss` (locals) to match common practice.  
7. `st_shndx` = section index; `st_value` = offset within section; undefined globals: `SHN_UNDEF`, value 0.

##### Relocations (`SHT_RELA` only — RISC-V psABI)

RISC-V uses **RELA** (addend in reloc record), not REL.

| Field | Meaning |
|-------|---------|
| `r_offset` | offset within the section being relocated |
| `r_info` | `ELF32_R_INFO(sym_index, type)` = `(sym << 8) | type` for ELF32 |
| `r_addend` | signed addend |

`.rela.text.sh_link` = `.symtab` index; `.rela.text.sh_info` = **index of `.text`** (section to which relocs apply).  
`.rela.*.sh_entsize` = **12** (`sizeof(Elf32_Rela)`).

##### Reloc type numbers (subset we use)

| Name | Value | When |
|------|------:|------|
| `R_RISCV_32` | 1 | `.word ext` / absolute 32-bit data |
| `R_RISCV_BRANCH` | 16 | optional; v1 prefers resolve locals in-assembler |
| `R_RISCV_JAL` | 17 | optional; same |
| `R_RISCV_CALL` | 18 | **not** our default (older combined) |
| **`R_RISCV_CALL_PLT`** | **19** | **`call`/`tail` — match llvm-mc 21** (K14) |
| `R_RISCV_PCREL_HI20` | 23 | post-v0.3 `%pcrel_hi` only |
| `R_RISCV_PCREL_LO12_I` | 24 | post-v0.3 |

**Pragmatic v1 ELF policy:** resolve all **defined local** symbols in the assembler (patch instruction/data bytes); emit relocations **only for undefined symbols**. `call foo` with `foo` undefined → `auipc`+`jalr` with **`R_RISCV_CALL_PLT`** at the `auipc` offset (as llvm-mc does).

##### Golden validation commands

```bash
llvm-readelf -h -S -s -r out.o
llvm-objdump -d out.o
# Expect: ELF32, RISC-V, relocatable; locals before globals in symtab;
# call external → R_RISCV_CALL_PLT
```

### CLI

```
rvasm [options] <input.s>
  -o <file>          output path (default: input with .o / .bin)
  --format elf|raw   output format (default: elf after ELF PR; raw before)
  --hex              dump hex to stdout (raw path)
  --syntax-only      stop after parse
  --dump-symbols     print symbol table
  --dump-relocs      print relocations
  -v, --version
  -h, --help
```

Exit codes: `0` success, `1` usage, `2` assembly errors.

### Diagnostics

```cpp
enum class DiagSeverity { Note, Warning, Error };

struct Diagnostic {
  DiagSeverity severity;
  SourceLoc loc;
  std::string message;
};

class DiagEngine {
  void error(SourceLoc, std::string);
  void warn(SourceLoc, std::string);
  void note(SourceLoc, std::string);
  bool has_error() const;
  void print_all(std::ostream&, const SourceManager&) const;
};
```

Print format (clang-like, simple):

```
examples/branch_loop.s:12:5: error: branch offset out of range
  beq a0, zero, far_label
    ^
```

No color required in v1; optional `RVASM_COLOR=1` later.

### Status / error handling

Prefer a small `Status` / `StatusOr<T>` rather than exceptions for expected failure paths (see Core data structures). **Layout inspiration** from educational projects; **not** API-identical to `lsm-kv` (K24). Decision: exceptions off for expected failures; use Status.

```cpp
class Status {
  bool ok() const;
  std::string_view message() const;
  static Status OK();
  static Status Error(std::string);
};
template<typename T> class StatusOr { /* ... */ };
```

---

## API / Interface Changes

Greenfield — no prior public API. The stable-ish library API intended for tests:

```cpp
namespace rvasm {

struct AssembleOptions {
  enum class Format { Raw, Elf } format = Format::Elf;
  bool syntax_only = false;
  size_t max_source_bytes = 16 * 1024 * 1024; // enforced in assemble_* (library)
};

struct AssembleResult {
  ObjectFile object;
  std::vector<Diagnostic> diags;
  bool ok() const;
};

// Primary entry point used by CLI and tests.
AssembleResult assemble_file(const std::string& path, const AssembleOptions& opt);
AssembleResult assemble_string(std::string_view filename,
                               std::string_view source,
                               const AssembleOptions& opt);

// Component-level (unit tests):
std::vector<Token> lex(std::string_view src, DiagEngine&);
TranslationUnit parse(const std::vector<Token>&, DiagEngine&);
StatusOr<uint32_t> encode_mnemonic(std::string_view mnem,
                                   std::initializer_list</*ops*/>);

}  // namespace rvasm
```

CLI is a thin wrapper around `assemble_file` + writers.

---

## Data Model Changes

N/A for databases. Object-file "schema" is the ELF layout described above.

### In-memory → on-disk mapping

```mermaid
flowchart TB
  subgraph memory
    SEC["Section.bytes"]
    SYM["Symbol table"]
    REL["Relocation list"]
  end
  subgraph elf
    EH[Elf32_Ehdr]
    SH[Elf32_Shdr table]
    ST[.symtab]
    RT[.rela.text]
    RAW[.text / .data bytes]
  end
  SEC --> RAW
  SYM --> ST
  REL --> RT
  SEC --> SH
  SYM --> SH
```

### Migration strategy

Not applicable. Format versioning: if ELF emission evolves, document in `docs/elf.md`; no ABI stability promise until v1.0 tag.

---

## Alternatives Considered

### A1. Single-pass assembler with back-patching only

- **Idea:** encode as you go; patch forward refs when labels are defined.
- **Pros:** one walk; less state.
- **Cons:** awkward for alignment directives changing later offsets; harder to reason about; data-before-code section switches messy.
- **Verdict:** reject for teaching clarity; **two-pass with fixup list** wins.

### A2. Full GAS compatibility / use libopcodes

- **Pros:** instant dialect familiarity.
- **Cons:** defeats learning; huge surface; heavy deps.
- **Verdict:** reject. Documented small dialect instead.

### A3. Wrap LLVM MC (driver only)

- **Pros:** correct encodings quickly.
- **Cons:** zero learning of encoding/relocs; user constraint forbids it as engine.
- **Verdict:** reject as implementation; **accept as golden oracle**.

### A4. Output only raw binary forever (no ELF)

- **Pros:** simpler.
- **Cons:** misses sections/symbols/relocs — core educational goals.
- **Verdict:** raw is **early milestone only**; ELF is required by end of plan.

### A5. RV64GC "real world" subset from day one

- **Pros:** closer to Linux userland.
- **Cons:** compressed + 64-bit + many ops explode scope; harder first PR hex dumps.
- **Verdict:** reject for v1; RV32I first. Optional later track.

### A6. Parser generator (yacc/peglib) vs hand parser

- **Pros of generator:** grammar clarity.
- **Cons:** another tool; assembly grammar is small; hand RD parser teaches more.
- **Verdict:** **hand-written recursive descent**.

### A7. C++17 vs C++20

- **C++17:** matches peer educational projects (`tinylsm`, `lsm-kv`); slightly more portable.
- **C++20:** `std::span`, better `string_view` ergonomics, designated init — supported by author toolchain (g++ 12). This is a **project decision**, not parity with existing repos.
- **Verdict:** **C++20**.

### A8. Hand-rolled ELF writer vs libelf / libbfd

- **Idea:** call `libelf` (or LLVM object writers) to emit `.o`.
- **Pros:** fewer header bugs; less boilerplate.
- **Cons:** hides the educational payload of PR 9 (section headers, `sh_link`/`sh_info`, local-before-global symtab); extra dependency.
- **Verdict:** **hand-roll ELF** (K21). Use `llvm-readelf` only as a validator.

### A9. Table-driven parser vs free-ident + InstDesc lookup

- **Idea:** generated/table-driven parse tables per mnemonic.
- **Pros:** uniform operand checking.
- **Cons:** heavier machinery for a tiny grammar.
- **Verdict:** **recursive descent + free `ident`**, then `lookup_inst` / pseudo table (K8). Operand-shape validation is a switch on `InstDesc::ops`.

### A10. Capstone / Keystone as encode/decode engines

- **Verdict:** **non-goals**. External engines defeat hand-written encoding learning; Keystone would be another wrapper trap like LLVM MC.

---

## Security & Privacy Considerations

This is a **local desktop learning tool**, not a networked service. Adapt the threat model accordingly.

### Threat model

| Threat | Severity | Mitigation |
|--------|----------|------------|
| Maliciously huge source file → memory exhaustion | Medium | Cap input size (**16 MiB default**) enforced in **`assemble_file` / `assemble_string`** (library), not only CLI |
| Pathological line length / token flood | Low–Med | Cap line length / token count; error out clearly |
| Path traversal in `-o` / inputs | Low | Do not interpret remote paths; write only user-specified output path; no web fetch |
| Shell injection via `scripts/golden_compare.sh` | Low | Quote variables; prefer CMake `execute_process` lists over shell where possible |
| Running produced binaries | N/A to assembler | Document that assembled code is untrusted; do not auto-execute in tests without explicit qemu harness |

### Privacy

- No telemetry.
- No network I/O in the assembler library.
- Golden tests may invoke local `llvm-mc` only.

### Input validation

- Reject non-UTF8? **Treat source as bytes/ASCII subset**; non-ASCII identifiers optional reject.
- Diagnostics must not assume unbounded strings when printing carets (truncate long lines).
- **`AssembleOptions::max_source_bytes` (default 16 MiB)** enforced inside `assemble_file` / `assemble_string` before lexing; CLI uses the same path.

---

## Observability (learning-tool edition)

Not metrics/Prometheus — **debuggability and diagnostics quality**.

| Mechanism | Purpose |
|-----------|---------|
| Structured diagnostics (file:line:col) | Primary UX |
| `--dump-symbols` / `--dump-relocs` | Inspect assembler state |
| `--syntax-only` | Fast parse check |
| Verbose flag `-v` (optional) | Log pass boundaries, section switches |
| Unit test coverage of encoder edge cases | Catch bit-packing bugs |
| Golden compare script | Diff against llvm-mc encodings |
| `compile_commands.json` via CMake | IDE navigation |

**"Alerting":** CI (optional later) fails on test regression; locally `scripts/smoke.sh` runs examples.

**Logging:** prefer explicit dumps over spdlog dependency in v1 (`stderr` diagnostics only).

**Sanitizers (recommended for Debug):** CMake option `RVASM_ENABLE_SANITIZERS` adds `-fsanitize=address,undefined` when the compiler supports them. High value for bit-packing and buffer bugs in encoder/ELF writer. Default OFF for Release; ON suggested for local Debug developer builds.

---

## Rollout Plan (PR landing strategy)

This is **not** feature-flag rollout to production traffic. "Rollout" means how PRs land on `main` while keeping the tree buildable and educational.

### Principles

1. **`main` always builds** (`cmake --build` + `ctest` green).
2. Each PR includes **tests for the new concept** and a short **doc blurb** when behavior is user-visible.
3. Prefer **vertical slices** that produce observable output early over large horizontal "all parsers then all encoders."
4. CLI may grow flags gradually; unsupported flags must error clearly.
5. Tag optional milestones: `v0.1-raw` (PR 6c), `v0.2-elf` (PR 9), **`v0.3`** (PR 12 polish — not “v0.3-pseudos”; pseudos land in PR 8).

### Rollback

- Git revert of the PR; no data migrations.
- If ELF writer is buggy, keep `--format=raw` working as fallback once both exist.

### Feature flags

Use **CMake options**, not runtime remote flags:

```cmake
option(RVASM_BUILD_TESTS "Build unit tests" ON)
option(RVASM_BUILD_EXAMPLES "Copy/build example assembly fixtures" ON)
option(RVASM_ENABLE_SANITIZERS "ASan+UBSan in Debug-ish builds" OFF)

# Prefer -DLLVM_MC=/path if set; else search PATH then known local prefix.
find_program(LLVM_MC NAMES llvm-mc
  HINTS ENV PATH
  PATHS /home/personal/local/llvm21-assert/bin /usr/bin)

# Default OFF; user opts in with -DRVASM_GOLDEN_TESTS=ON.
# Force OFF if llvm-mc is not found (never silently enable).
option(RVASM_GOLDEN_TESTS "Enable llvm-mc golden tests" OFF)
if(RVASM_GOLDEN_TESTS AND NOT LLVM_MC)
  message(WARNING "RVASM_GOLDEN_TESTS=ON but llvm-mc not found; disabling")
  set(RVASM_GOLDEN_TESTS OFF CACHE BOOL "" FORCE)
endif()
```

Also discover `LLVM_OBJDUMP` / `LLVM_READELF` the same way for ELF tests.

---

## Testing Strategy

### Unit tests (GoogleTest)

| Suite | What |
|-------|------|
| `test_lexer` | numbers, comments, strings, directives, locations |
| `test_parser` | instructions, mem operands, labels, directives |
| `test_encoder` | each format with known hex words; range errors |
| `test_symbols` | define/redefine/global/forward |
| `test_assembler` | multi-statement programs; branch fixups |
| `test_elf` | parse emitted ELF with a minimal reader or `llvm-readobj` subprocess |
| `test_pseudos` | expansion tables |

### Known encoding fixtures (examples)

| Assembly | Expected word (LE bytes / hex) |
|----------|--------------------------------|
| `addi x1, x0, 42` | `0x02a00093` (matches llvm-mc on this machine) |
| `add x3, x1, x2` | `0x002081b3` |
| `beq x0, x0, 0` | `0x00000063` |
| `lui x5, 0x12345` | `0x123452b7` |
| `ecall` | `0x00000073` |
| `ebreak` | `0x00100073` |
| `fence` (bare) | `0x0ff0000f` |

### Golden tests (optional) — contract (normative)

**Comparison unit:** ordered list of **32-bit little-endian words from `.text` only**. Do **not** require full ELF byte-identity.

**Fixture rules:**

1. **Default set:** real RV32I instructions only (no `li`/`call`/undef symbols).  
2. **Optional pseudo set** (after PR 8): documented expansions only (`nop`, `mv`, `li` cases with known size); still compare final `.text` words.  
3. **Exclude until PR 10+:** `call`/`tail`, undefined symbols, reloc-dependent programs (reloc *types* may differ until policy is locked; encodings of `auipc`/`jalr` bodies can be checked separately).  
4. **Source hygiene:** fixtures end with a trailing newline; start with `.text` when multi-section exists so section placement matches.  
5. Prefer extracting words via `llvm-objdump -d` hex column or `llvm-mc -show-encoding`, **not** ABI-name-only disassembly text.

**Sample expected file** (`tests/golden/addi.expected`):

```
# one word per line, 0x-prefixed, lowercase, in program order
0x02a00093
```

**Sample fixture** (`tests/golden/addi.s`):

```
.text
addi x1, x0, 42
```

**Script algorithm** (`scripts/golden_compare.sh` or CTest harness):

```bash
# 1. rvasm --format raw -o ours.bin addi.s   # or ELF + extract .text
# 2. llvm-mc -triple=riscv32 -filetype=obj -o ref.o addi.s
# 3. extract LE u32 list from ours .text and from ref.o .text
# 4. diff lists; fail on mismatch
```

CMake: `find_program(LLVM_MC ...)` honors `PATH` and `-DLLVM_MC=...`; `RVASM_GOLDEN_TESTS` auto-disables if missing (see Rollout).

### Sample programs

- `hello_addi.s` — few instructions, no branches  
- `branch_loop.s` — labels + `beq`/`j`  
- `load_store.s` — `.data` + `lw`/`sw`  
- `fibonacci.s` — realistic small function with `.globl fib`

### Manual verification commands (author machine)

```bash
/home/personal/local/llvm21-assert/bin/llvm-mc -arch=riscv32 -filetype=obj -o t.o t.s
/home/personal/local/llvm21-assert/bin/llvm-objdump -d t.o
/home/personal/local/llvm21-assert/bin/llvm-readelf -s -r t.o
```

---

## Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Immediate bit-packing bugs (B/J especially) | **High** | Table-driven tests; golden compare; diagrams in docs |
| Dialect accidentally diverges from llvm-mc enough that goldens are painful | Medium | Document differences; match GAS on `lui`/`li`/abi regs; narrow golden set |
| ELF correctness rabbit hole | Medium | Minimal section set; validate with `llvm-readelf`; resolve locals in-assembler first |
| Scope creep (macros, RV64, C) | Medium | Enforce non-goals; park ideas under stretch |
| Over-abstracted C++ ("enterprise" visitor forests) | Medium | Prefer simple structs + switches; review for pedagogy |
| Forward ref + alignment interaction | Medium | Pass 1 records sizes carefully; tests with `.p2align` between labels |
| `call` / multi-instr pseudo + mid-function labels | Medium | Implement `call` only after fixups solid; expand to fixed 8-byte sequence |

---

## Open Questions

**None blocking PR 1.** Former open questions resolved into Key Decisions:

| Former OQ | Resolution | Decision |
|-----------|------------|----------|
| `.align` vs `.p2align` | `.p2align` only; `.align` aliases it | K16 |
| `call` reloc form | **`R_RISCV_CALL_PLT` (19)** to match llvm-mc 21 | K14 |
| `%hi`/`%lo` | Hard non-goal for v0.3 | K18 |
| `.bss` / `.comm` | `.zero` in `.bss` only | K17 |
| Disassembler | `llvm-objdump` subprocess | K19 |
| License | **MIT** | K20 |

### Remaining non-blocking preferences (implementer may choose without design revision)

1. Whether optional `fence pred, succ` letter parsing ships in the same PR as bare `fence` or immediately after.  
2. Whether to emit `STT_SECTION` symbols in PR 9 or defer to polish.  
3. Exact text format of the PR 7 multi-section raw map file (must list name/size/offset; style free).

---

## References

1. RISC-V Unprivileged ISA specification (base integer ISA, instruction encodings) — https://riscv.org/technical/specifications/
2. RISC-V ELF psABI — https://github.com/riscv-non-isa/riscv-elf-psabi-manual
3. John Winans, *RISC-V Assembly Language Programming* (`Downloads/rvalp.pdf`) — formats & teaching presentation
4. SHAKTI, *RISC-V Assembly Language Programmer Manual* (`Downloads/risc-v-asm-manual.pdf`) — mnemonics & directives overview
5. System V ABI ELF (generic) — section/symbol/reloc structures
6. LLVM MC RISC-V backend (oracle only) — local `local/llvm21-assert`
7. Prior educational project layout inspiration — `/home/personal/tinylsm`, `/home/personal/work/lsm-kv`

---

## Build System Sketch

Top-level `CMakeLists.txt` (PR 1 source of truth — expand sources per PR):

```cmake
cmake_minimum_required(VERSION 3.20)
project(riscv-asm VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "" FORCE)
endif()

# Version header (pattern from tinylsm)
configure_file(
  ${CMAKE_CURRENT_SOURCE_DIR}/cmake/rvasm_version.h.in
  ${CMAKE_CURRENT_BINARY_DIR}/generated/rvasm_version.h
  @ONLY)

add_library(rvasm
  src/version.cpp
  # PR2+: src/diagnostics/diagnostics.cpp
  # PR3+: src/lex/lexer.cpp
  # ... grow per PR
)
target_include_directories(rvasm PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  PRIVATE
  ${CMAKE_CURRENT_BINARY_DIR}/generated
)
target_compile_options(rvasm PRIVATE -Wall -Wextra -Wpedantic)

option(RVASM_ENABLE_SANITIZERS "Enable ASan+UBSan" OFF)
if(RVASM_ENABLE_SANITIZERS)
  target_compile_options(rvasm PUBLIC -fsanitize=address,undefined)
  target_link_options(rvasm PUBLIC -fsanitize=address,undefined)
endif()

add_executable(rvasm_tool src/tools/rvasm_main.cpp)
target_link_libraries(rvasm_tool PRIVATE rvasm)
set_target_properties(rvasm_tool PROPERTIES OUTPUT_NAME rvasm)

option(RVASM_BUILD_TESTS "Build tests" ON)
if(RVASM_BUILD_TESTS)
  enable_testing()
  add_subdirectory(tests)
endif()
```

`tests/CMakeLists.txt` (FetchContent GoogleTest — single binary):

```cmake
include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG v1.14.0
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

add_executable(rvasm_tests
  test_status.cpp
  # grow per PR: test_lexer.cpp, test_encoder.cpp, ...
)
target_link_libraries(rvasm_tests PRIVATE rvasm GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(rvasm_tests)
```

`cmake/rvasm_version.h.in`:

```cpp
#pragma once
#define RVASM_VERSION_MAJOR @PROJECT_VERSION_MAJOR@
#define RVASM_VERSION_MINOR @PROJECT_VERSION_MINOR@
#define RVASM_VERSION_PATCH @PROJECT_VERSION_PATCH@
#define RVASM_VERSION_STRING "@PROJECT_VERSION@"
```

Prefer **one** `rvasm_tests` binary for faster linking in a small project.

---

## Learning-Oriented Pedagogy Notes

Each major directory should begin with a short comment block:

```cpp
// encode/encoder.cpp
// Learning goals:
// - Pack RISC-V instruction fields without bitfield UB
// - Understand why B/J immediates are "scrambled"
// - Validate immediate ranges and alignment
```

Suggested reading order for a newcomer to the finished codebase:

1. `docs/encoding.md` + `encoder.cpp`  
2. `lexer.cpp` → `parser.cpp`  
3. `assembler.cpp` (passes)  
4. `elf_writer.cpp`  
5. examples + golden tests  

PRs should mention **what concept they teach** in the PR description (template below).

### PR description template

```markdown
## Concept
What assembler idea does this teach?

## Changes
- ...

## Test plan
- [ ] unit tests
- [ ] manual hex / llvm-objdump (if applicable)

## Docs
- dialect/encoding/pipeline updated? yes/no
```

---

## PR Plan

Ordered, mergeable increments. Each PR keeps `main` buildable and teaches **one primary concept**. Dependencies are hard unless noted.

**Count:** **15** mergeable PRs — numbered **1–5**, **6a**, **6b**, **6c**, **7–13** (6a/6b/6c are separate PRs, not one mega-PR). Do not renumber mid-stream; refer to “PR 6c” etc. in commits.

---

### PR 1 — Repository skeleton and build

- **Title:** `Initial CMake project skeleton for rvasm`
- **Files/components:** `CMakeLists.txt`, `cmake/rvasm_version.h.in`, `include/rvasm/version.h`, `src/version.cpp`, `src/tools/rvasm_main.cpp` (prints version/help), `README.md`, `.gitignore`, `LICENSE` (MIT, K20), tests stub optional
- **Dependencies:** none
- **Description:** Create `/home/personal/work/riscv-asm` with C++20 library target `rvasm`, CLI stub `rvasm`, `configure_file` version header, FetchContent-ready tests layout. No assembly yet. Establishes conventions **inspired by** `tinylsm`/`lsm-kv` layout (not C++ standard parity).

---

### PR 2 — Diagnostics, SourceManager, Status

- **Title:** `Add diagnostics engine, SourceManager, and Status types`
- **Files/components:** `include/rvasm/source_loc.h`, `source_manager.h`, `status.h`, `diagnostics.h`, `src/diagnostics/*`, unit tests `test_status.cpp` / `test_diagnostics.cpp`, GoogleTest FetchContent wiring
- **Dependencies:** PR 1
- **Description:** Introduce `SourceLoc`, `SourceManager` (file buffers + line lookup), simple `Status`/`StatusOr`, and `DiagEngine` with clang-like printing. Teaches structured error handling for compilers/assemblers.

---

### PR 3 — Lexer

- **Title:** `Implement assembly lexer`
- **Files/components:** `include/rvasm/token.h`, `lexer.h`, `src/lex/lexer.cpp`, `tests/test_lexer.cpp`, fixtures under `tests/fixtures/`, optional `examples/hello_addi.s`
- **Dependencies:** PR 2
- **Description:** Tokenize identifiers, directives (`.text`), integers (dec/hex/bin), strings, punctuation, comments (`#`, `//`), track line/col. Optional CLI `--dump-tokens`. **Visible result:** dump tokens of a sample `.s` file.

---

### PR 4 — Instruction table + R/I encoder (test-only deliverable)

- **Title:** `Encode R- and I-type instructions (unit-tested)`
- **Files/components:** `include/rvasm/inst_table.h`, `encoder.h`, `ids.h` (if needed), `src/encode/inst_table.cpp`, `encoder.cpp`, `tests/test_encoder.cpp`, `docs/encoding.md` (start)
- **Dependencies:** PR 2 only (**not** PR 3)
- **Description:** Data-driven `InstDesc` for a subset (`add`, `sub`, `addi`, `and`, `or`, `xor`, and at least one load encoding path for I-type imm). Implement `encode_r` / `encode_i` + `ResolvedOps` with range checks. **No assembly CLI path required** — deliverable is **unit tests only**, including `addi x1, x0, 42 → 0x02a00093`. Optional hard-coded `rvasm --encode-demo` that prints that one word is allowed; **do not** invent a second mini-parser here (that is PR 5's job).

---

### PR 5 — Recursive-descent parser (AST)

- **Title:** `Parse instructions, labels, and basic operands into AST`
- **Files/components:** `include/rvasm/ast.h`, `parser.h`, `src/parse/*`, `tests/test_parser.cpp`
- **Dependencies:** PR 3
- **Description:** Parse statements: labels, instructions with register/imm/mem operands (`imm(rs1)`), newlines. Reject bare-label memory operands with a clear error. No full directive set yet (optional no-op `.text`). Produces `TranslationUnit` with `std::variant` statements. Teaches RD parsing and operand-shape tables.

---

### PR 6a — Symbol table + single-section layout (sizes only)

- **Title:** `Symbol table and single-section location counter`
- **Files/components:** `include/rvasm/symbol_table.h`, `section.h`, `src/sema/symbol_table.cpp`, `section.cpp`, `tests/test_symbols.cpp`
- **Dependencies:** PR 5 (needs AST labels) — may stub AST if needed; **preferred:** PR 5
- **Description:** Implement symbol interning, define/redefine/global rules, and a single implicit `.text` section location counter that records `stmt_offset` and sizes **without encoding**. Tests: forward label definitions, redefinition errors, location counter growth by 4 per instruction statement. **Concept:** symbols + layout, not machine code yet.

---

### PR 6b — Complete encoder formats S/B/U/J + system/fence

- **Title:** `Complete RV32I encoder: S/B/U/J, ecall/ebreak/fence`
- **Files/components:** extend `inst_table.cpp` / `encoder.cpp`, `tests/test_encoder.cpp` (all formats), `docs/encoding.md` B/J diagrams, fence default `0x0ff0000f`
- **Dependencies:** PR 4
- **Description:** Finish the encoding table for **all remaining RV32I** formats. Unit-test known words (`lui`, `sw`, `beq` offset 0, `jal`, `ecall`, `ebreak`, bare `fence`). Include range/alignment failure tests for B/J. **Still no full assembler driver.** Natural continuation of PR 4.

---

### PR 6c — Two-pass driver + fixup worklist + raw emit (`v0.1-raw`)

- **Title:** `Two-pass assembler driver, fixups, raw binary/hex emit`
- **Files/components:** `include/rvasm/assembler.h`, `fixup.h`, `src/driver/assembler.cpp`, `src/encode/fixup.cpp`, `raw_writer.*`, CLI `-o` / `--format raw` / `--hex`, `tests/test_assembler.cpp`, `examples/hello_addi.s`, `examples/branch_loop.s`
- **Dependencies:** PR 5, PR 6a, PR 6b
- **Description:** Wire `lower_pseudos` stub (identity or minimal) → Pass 1 (layout + Fixup worklist for every symbolic operand) → Pass 2 (resolve locals with PC-relative formula, encode, write bytes). Emit raw `.bin` + hex. Local branches/jumps fully resolved. Undefined symbols → error. **Milestone `v0.1-raw`:** assemble a loop with forward/backward branches. **Concept:** full pipeline for one section.

---

### PR 7 — Directives: sections and data emission

- **Title:** `Support .text/.data/.bss and data directives`
- **Files/components:** parser directive handling, multi-section in assembler, tests for `.word`/`.byte`/`.asciz`/`.zero`/`.p2align` (and `.align` alias), `examples/load_store.s`, `docs/dialect.md`
- **Dependencies:** PR 6c
- **Description:** Multi-section layout; data emission into `.data`; `.bss` size via `.zero` only (no `.comm`); alignment padding. **Raw multi-section emit (normative):** write a **text map file** (or stdout section summary) listing `{name, size, file_offset}` for each section, and a `.bin` that concatenates **`.text` then `.data`** PROGBITS only (`.bss` size in map, not in bin). CLI `--section .text` still dumps one section. Teaches location counters and section state.

---

### PR 8 — Pseudoinstructions (simple + `li`)

- **Title:** `Lower common pseudoinstructions including li`
- **Files/components:** `src/sema/lower_pseudos.cpp` (or `src/parse/pseudos.cpp`), `tests/test_pseudos.cpp`, dialect doc update
- **Dependencies:** PR 6c (PR 7 preferred for realistic examples)
- **Description:** Expand `nop`, `mv`, `not`, `neg`, `j`, 1-op `jal`, `jr`, `ret`, `beqz`, `bnez`, `seqz`, `snez`, and multi-instr **`li`** per the normative expansion algorithm (sign-extended low 12 + adjusted `lui`). Lowering **before** Pass 1; fixed sizes. **Keep `call`/`tail` for PR 10.**

---

### PR 9 — ELF32 relocatable writer (locals resolved)

- **Title:** `Emit ELF32 little-endian relocatable objects`
- **Files/components:** `include/rvasm/elf_writer.h`, `src/object/elf_writer.cpp`, `object_file.cpp`, CLI default `--format elf`, `tests/test_elf.cpp`, `docs/elf.md` (implement the ELF v1 checklist)
- **Dependencies:** PR 7
- **Description:** Hand-rolled `ET_REL` objects per checklist: headers, PROGBITS/NOBITS, string tables with leading NUL, **local-before-global symtab** + `sh_info`, `sh_link`/`sh_entsize`. Symbols for labels. Reloc sections omitted if empty. Verify with `llvm-readelf` / `llvm-objdump -d`. **Milestone `v0.2-elf`.**

---

### PR 10 — `call`/`tail` (local + external) + ELF relocations

- **Title:** `Add call/tail resolution and ELF relocations (CALL_PLT)`
- **Files/components:** `lower_pseudos` for `call`/`tail`, FixupKind `Call`, Pass 2 local hi/lo patch + reloc emission, `tests` for local forward/backward `call`, undefined `foo`, other-section error; `docs/elf.md` / dialect call section; `examples/call_external.s`; recursive paths toward `fibonacci.s`
- **Dependencies:** PR 8, PR 9
- **Description:** Implement the normative **`call`/`tail` resolution** algorithm: always lower to 8-byte `auipc`+`jalr`; **defined same-section** → compute `delta = target − pc_auipc`, split with `+0x800`-style lo12/hi20, patch both words, **no reloc**; **undefined** → zeros + **`R_RISCV_CALL_PLT` (19)** at auipc; **defined other section** → error. `.word ext` → `R_RISCV_32`. Teaches both in-assembler far call and the linker contract. No `%hi`/`%lo` source syntax (K18).

---

### PR 11 — Golden tests vs llvm-mc

- **Title:** `Optional golden encoding tests using llvm-mc`
- **Files/components:** `scripts/golden_compare.sh` or CTest harness, `tests/golden/*` (`.s` + `.expected` word lists), CMake `RVASM_GOLDEN_TESTS` + `find_program(LLVM_MC)`
- **Dependencies:** PR 6c minimum; best after PR 9 for ELF extract path
- **Description:** Compare **ordered LE `.text` words** to llvm-mc. Default fixtures = real RV32I only; optional pseudo fixtures after PR 8. **Exclude `call`/undef until PR 10+.** Gracefully skip if `llvm-mc` missing. Locks encoding compatibility for the supported dialect subset.

---

### PR 12 — Polish: richer CLI, examples, docs

- **Title:** `Polish CLI, examples, and documentation`
- **Files/components:** `--dump-symbols`, `--dump-relocs`, `examples/fibonacci.s`, finish `docs/pipeline.md` / README tutorials, input size cap enforcement review, sanitizer docs
- **Dependencies:** PR 10
- **Description:** End-user friendliness only. Tag **`v0.3`** when complete. **Does not** include RV32M.

---

### PR 13 — RV32M extension

- **Title:** `Add RV32M multiply/divide instructions`
- **Files/components:** `inst_table` rows for `mul`/`mulh*`/`div*`/`rem*`, `tests/test_rv32m.cpp`, dialect/encoding docs
- **Dependencies:** PR 6b minimum (encoder); ideally after PR 12 so v0.3 stays focused
- **Description:** Pure R-type table growth + tests. Demonstrates how extensions land as data. Tag **`v0.3.1-m`** or fold into post-v0.3 notes.

---

### PR dependency graph

```mermaid
flowchart TD
  P1[PR1 Skeleton] --> P2[PR2 Diagnostics]
  P2 --> P3[PR3 Lexer]
  P2 --> P4[PR4 Encoder R/I]
  P3 --> P5[PR5 Parser]
  P5 --> P6a[PR6a Symbols + layout]
  P4 --> P6b[PR6b Encoder S/B/U/J/sys]
  P5 --> P6c[PR6c Two-pass + raw]
  P6a --> P6c
  P6b --> P6c
  P6c --> P7[PR7 Directives/sections]
  P6c --> P8[PR8 Pseudos + li]
  P7 --> P9[PR9 ELF writer]
  P8 --> P10[PR10 Relocs + CALL_PLT]
  P9 --> P10
  P6c --> P11[PR11 Golden tests]
  P9 --> P11
  P10 --> P12[PR12 Polish v0.3]
  P6b --> P13[PR13 RV32M]
  P12 --> P13
```

**Golden note:** PR 11 may merge as soon as PR 6c exists; fixtures remain encoding-only (no `call`/undef) until after PR 10 if those cases are added later.

### Suggested pacing

| Week | PRs | Learning focus |
|------|-----|----------------|
| 1 | 1–3 | Project layout, errors, lexing |
| 2 | 4–5 | Encoding theory (R/I), parsing |
| 3 | 6a–6b | Symbols/layout; finish all formats |
| 4 | 6c–7 | Full pipeline raw; sections/data |
| 5 | 8–9 | Pseudos/`li`; ELF |
| 6 | 10–12 | Relocs/`call`; goldens; polish |
| 7 | 13 | Optional M extension |

---

## Success Criteria

The project is "done" for learning goals when:

1. All RV32I base instructions encode correctly (unit + golden tests).  
2. A non-trivial example with labels, branches, and data assembles to ELF and disassembles sensibly under `llvm-objdump`.  
3. Undefined `call foo` produces a relocation visible in `llvm-readelf -r`.  
4. A newcomer can read all **15** mergeable PRs (1–5, 6a–6c, 7–13) in order and understand each concept.  
5. Code remains readable without LLVM/MC as a library dependency.

---

## Appendix A — Example assembly (target dialect)

```asm
# examples/fibonacci.s — illustrative target dialect
.text
.globl fib
fib:
    addi sp, sp, -16
    sw   ra, 12(sp)
    sw   s0, 8(sp)
    mv   s0, a0
    li   t0, 2
    blt  s0, t0, .Lbase
    addi a0, s0, -1
    call fib
    mv   t1, a0
    addi a0, s0, -2
    call fib
    add  a0, a0, t1
    j    .Lepilogue
.Lbase:
    mv   a0, s0
.Lepilogue:
    lw   ra, 12(sp)
    lw   s0, 8(sp)
    addi sp, sp, 16
    ret
```

Early PRs will not support all constructs above; `call`/`tail` (including recursive local `call fib`) land in **PR 10**; polish and `fibonacci.s` polish path in **PR 12** (`v0.3`); optional **RV32M in PR 13**. Total **15** mergeable PRs.

---

## Appendix B — Immediate packing cheat sheet

**Semantic input:** `imm` below is the **byte offset**  
`offset = target_address - pc_of_this_instruction`  
(not PC+4). Bit 0 of `offset` must be 0.

```
B-imm (13-bit signed, bit0=0):
  inst[31]    = imm[12]
  inst[30:25] = imm[10:5]
  inst[11:8]  = imm[4:1]
  inst[7]     = imm[11]

J-imm (21-bit signed, bit0=0):
  inst[31]    = imm[20]
  inst[30:21] = imm[10:1]
  inst[20]    = imm[11]
  inst[19:12] = imm[19:12]
```

Always mask after shifting; always check range + alignment before packing (Pass model §PC-relative rules).

---

## Appendix C — Toolchain commands (author environment)

```bash
# Configure & build
cmake -S /home/personal/work/riscv-asm -B /home/personal/work/riscv-asm/build -G Ninja
cmake --build /home/personal/work/riscv-asm/build
ctest --test-dir /home/personal/work/riscv-asm/build --output-on-failure

# Oracle
export PATH="/home/personal/local/llvm21-assert/bin:$PATH"
llvm-mc -arch=riscv32 -filetype=obj -o /tmp/t.o examples/hello_addi.s
llvm-objdump -d /tmp/t.o
llvm-readelf -a /tmp/t.o
```

---

---

## Revision History

| Date | Change |
|------|--------|
| 2026-07-20 | Initial draft |
| 2026-07-20 | Design-review revision: Pass model 3, ELF checklist, CALL_PLT, PR 6 split (6a/6b/6c), `li` algorithm, PC-relative rules, fence encoding, operand shapes, core types, golden contract, resolved OQs → K16–K24, PR 13 for M, sanitizers, build sketch expansion |
| 2026-07-20 | Re-review revision: local `call`/`tail` hi/lo resolution (K25); Goal 4/PR timeline; PR count = 15; `li` step-2 wording; repo layout; duplicate heading; golden CMake; numeric branch = PC-relative offset |

*End of design document.*
