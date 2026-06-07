# Reverse Engineering — Binary to C/C++ Recovery

> 🇬🇧 English | [🇨🇳 中文](README-zh.md)

A structured skill for **human-led binary reverse engineering** using radare2/rizin. The LLM assists with metadata extraction, call graph construction, pattern recognition, skeleton generation, and cross-referencing — but annotations must always be verified against actual disassembly.

**Version:** 3.1.0 · **License:** MIT · **Author:** T老师的茶杯 🍵

---

## Quick Start

```bash
# Prerequisites
r2 -v          # radare2 >= 5.x
rizin -v       # rizin >= 0.7.x
objdump -V     # GNU binutils
gcc/clang      # For test harnesses
gdb            # For dynamic verification
```

Load the skill in Hermes Agent:

```bash
# From workspace tarball
tar xzf reverse-engineering.tgz
# Skill is now available via skill_view(name='reverse-engineering')
```

---

## What's Inside

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Full workflow — 6 phases from reconnaissance to coverage validation |
| [references/asm-patterns.md](references/asm-patterns.md) | Assembly → C construct mapping (Phase 3) |
| [references/common-patterns.md](references/common-patterns.md) | Common C++ patterns in compiled binaries (Phase 2–3) |
| [references/r2-cheatsheet.md](references/r2-cheatsheet.md) | radare2/rizin command reference (Phase 1) |
| [references/multi-arch.md](references/multi-arch.md) | Architecture-specific register & calling conventions |

---

## Workflow Overview

The skill defines a **6-phase** pipeline:

### Phase 1: Reconnaissance
Extract all binary metadata — function list, strings, imports, entry point, data vs code regions, SEH. Produces ground-truth analysis reports.

**Key step:** §1.2.1 [Naming Unknown Functions & Variables](SKILL.md#121-naming-unknown-functions--variables) — investigate via assembly + call chains, never leave generic names.

### Phase 2: Structure Recovery (BFS)
Build the call graph from entry point using BFS. Detect vtables, recover struct/class layouts from `[this+0xN]` access patterns. Generate a C++ skeleton with function signatures.

### Phase 3: Function Decompilation — Methodology
For a **single function**: analyze the frame, disassemble, map constructs (if/else, loops, switch), write annotated C++ code with inline assembly comments. Self-verify against `afi` output.

### Phase 4: Call Chain Completion (DFS)
Apply Phase 3 methodology to all functions in **DFS post-order** (leaves first). Includes triage: must-recover / should-recover / document-only / skip.

### Phase 5: Testing
Verify recovered code with known-value tests, boundary tests, round-trip tests, and GDB dynamic verification. Handles dependency strategies for file I/O, network, globals, and OS APIs.

### Phase 6: Coverage Validation
Per-function instruction-level coverage check. Critical functions target 100%; non-critical ≥ 95%. Feedback loops for gap resolution.

---

## Core Rules

1. Every recovered artifact tagged with its RVA
2. Bidirectional call relationships (incoming + outgoing)
3. Assembly annotations verified against actual disassembly
4. **Unknown functions/variables → analyze via assembly + call chains → rename meaningfully**
5. Struct/class members include offset and size

---

## Project Structure

```
project/
├── binary/                  # Original binary
├── analysis/                # Phase 1 output
├── structs/                 # Phase 2 output
├── src/                     # Phase 3–4 output
├── tests/                   # Phase 5 output
└── report/                  # Final report
```

---

## When to Use

- ✅ Reverse engineering stripped/partially-stripped binaries
- ✅ Recovering lost source code from compiled executables
- ✅ Analyzing malware, CTF challenges, or legacy software
- ✅ Understanding proprietary protocol implementations

**Don't use for:** simple string extraction, .NET/Java bytecode, pure dynamic analysis.

---

## License

MIT
