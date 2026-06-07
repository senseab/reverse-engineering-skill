---
name: reverse-engineering
description: "Use when performing binary reverse engineering — static analysis with radare2/rizin, function recovery, C/C++ decompilation, call chain reconstruction, and assembly-to-code verification."
version: 3.1.0
author: T老师的茶杯 🍵
license: MIT
metadata:
  hermes:
    tags: [reverse-engineering, radare2, binary-analysis, decompilation, static-analysis]
    related_skills: [plan, writing-plans]
---

# Reverse Engineering — Binary to C/C++ Recovery

## Overview

This skill defines a **human-led** reverse engineering workflow. The LLM assists with metadata extraction, call graph construction, pattern recognition, skeleton generation, and cross-referencing. It is **not** a reliable per-instruction decompiler — annotations must be verified against actual disassembly.

**Core rules:**
- Every recovered artifact (function, struct, class) is tagged with its RVA
- Every function documents both **incoming** (who calls it) and **outgoing** (what it calls) relationships
- Every code line has a corresponding assembly annotation, **verified against the actual disassembly**
- Structure/class members include offset and size, not just RVA

## When to Use

- Reverse engineering stripped/partially-stripped binaries
- Recovering lost source code from compiled executables
- Analyzing malware, CTF challenges, or legacy software
- Understanding proprietary protocol implementations

**Don't use for:** simple string extraction, .NET/Java bytecode, pure dynamic analysis.

## Prerequisites

```bash
r2 -v          # radare2 >= 5.x
rizin -v       # rizin >= 0.7.x
objdump -V     # GNU binutils
gcc/clang      # For test harnesses
gdb            # For dynamic verification
```

## Project Structure

```
project/
├── binary/                  # Original binary
├── analysis/                # Phase 1 output
│   ├── binary_info.md       #   binary metadata + key findings
│   ├── function_table.md    #   RVA, size, callers, callees
│   ├── string_table.md      #   strings with xrefs
│   └── import_export.md     #   imports classified by category
├── structs/                 # Phase 2 output
│   ├── types.h              #   all struct/class definitions
│   └── vtables.cpp          #   vtable reconstructions
├── src/                     # Phase 3-4 output
│   └── <module>/            #   one dir per logical module
├── tests/                   # Phase 5 output
│   └── test_<func>.cpp
└── report/                  # Final report
    └── report.md
```

---

## Phase 1: Reconnaissance

**Goal:** Extract all metadata. Produce analysis reports that serve as ground truth for later phases.

### 1.1 Binary Information

```bash
r2 -A target.exe
[ih]          # Headers
[iS]          # Sections (name, size, permissions, VMA)
[iI]          # Full binary info
```

**Record:** file type, arch, bits, compiler (if identifiable), stripped/packed status, entry point RVA, image base.

### 1.2 Function Enumeration

```bash
afl                  # Function list (RVA, size, name)
aflj                 # JSON for scripting
afn <name> <addr>    # Rename
afi @ <addr>         # Function info (calls, xrefs, variables)
```

**Produce `analysis/function_table.md`:**

| RVA | Size | Name | Calls (outgoing) | Called By (incoming) | Notes |
|-----|------|------|-------------------|----------------------|-------|
| 0x1000 | 0x40 | func_0x1000 | 0x2000, 0x3000 | 0x5000 | entry-like |

**Bidirectional:** every function must list both directions. Outgoing from `afcj`, incoming from `axtj @ <addr>`.

### 1.3 Data vs Code

**Critical step:** identify which regions are code and which are data. Misidentifying data as code produces garbage disassembly.

```bash
iS              # Check section permissions (r-x = code, rw- = data)
px <N> @ <addr> # Hexdump to inspect bytes before disassembling
```

**Classify regions:**
- **Code:** `.text`, `.plt`, `.init`, `.fini` — executable sections
- **Read-only data:** `.rdata`, `.rodata` — strings, constants, vtables, RTTI
- **Mutable data:** `.data`, `.bss` — globals, static variables
- **Jump tables:** embedded in code sections but are data, not instructions

### 1.4 Strings & Imports

```bash
izz              # All strings with xrefs
ii               # Imports
ie               # Exports
```

**Classify imports by category:**
- File I/O (`CreateFile`, `open`, `fread`)
- Network (`socket`, `connect`, `WinHTTP_*`)
- Crypto (`CryptEncrypt`, `AES_init`, `EVP_*`)
- Memory (`malloc`, `operator new`, `realloc`)
- Process/Thread (`CreateThread`, `pthread_create`)
- String/Memory (`memcpy`, `strcmp`, `strlen`)

**Why this matters:** import categories reveal the program's capabilities (network client? crypto tool? file processor?) and help prioritize which functions to analyze first.

### 1.5 Entry Point

```bash
s entry0; pdf
```

**Identify main():** Look for argc/argv patterns, `__libc_start_main` wrappers. The real main is usually one level deep from CRT startup.

### 1.6 Exception Handling Scan

```bash
# Windows SEH:
axt @ 0x401000       # Check for fs:[0] references
# GCC:
axt @ __gxx_personality_v0  # C++ exception personality
```

SEH creates invisible control flow. If present, document the handler addresses — they'll affect coverage validation later.

### 1.7 Write Report

`analysis/binary_info.md`: binary metadata, key findings, function count, string count, import count, entry point identification, SEH status.

**Checkpoint:** ✓ All functions enumerated. ✓ Entry point identified. ✓ Imports categorized. ✓ Data/code regions classified. ✓ SEH documented. ✓ Report written.

---

## Phase 2: Structure Recovery (BFS)

**Goal:** Build the call graph and generate a C++ code skeleton with function signatures, struct layouts, and vtable mappings. This is the **global view** phase — understand everything before diving deep.

### 2.1 Call Graph Construction (BFS from entry)

```
Level 0: entry/main
Level 1: functions called by main
Level 2: functions called by level 1
...
```

**Output:** adjacency list with edge labels (call type: direct, indirect, tail-call).

Use `afcj` for outgoing calls, `axtj @ <addr>` for incoming. Track both directions throughout.

### 2.2 Class/VTable Detection

```bash
# VTables: function pointer arrays in .rdata/.data
axt @ <vtable_addr>      # Who references this vtable?

# RTTI:
izz~type_info
```

**VTable pattern:** contiguous function pointers; first entries may be destructors; class instances point to vtable at offset 0.

### 2.3 Struct/Class Layout Recovery

From `[this+0xN]` access patterns across multiple functions:

```cpp
// RVA: 0x4000 | Size: 0x20
// Accessors: func_0x1000, func_0x1500, func_0x1800
// VTable: 0x3000 (5 methods)
struct SomeClass {  // RVA: 0x4000
    /* 0x00 */ void** vtable;     // mov eax, [ecx+0x00] → func_0x1000
    /* 0x08 */ int field_a;       // mov eax, [ecx+0x08] → func_0x1500 (used as int)
    /* 0x10 */ char* field_b;     // mov eax, [ecx+0x10] → strlen called on result
    /* 0x18 */ uint8_t field_c;   // movzx eax, byte [ecx+0x18] → func_0x1800
};
```

**Rules:**
- Tag every struct/class with base RVA + total size
- Tag every member with offset + inferred type + which functions access it
- Deduplicate: if two functions access `this+0x04` as `int`, they share the same struct
- Verify size against allocation patterns (`new`, `malloc`, `sub rsp`)

### 2.4 Generate C++ Skeleton

For each function emit a stub:

```cpp
// ============================================================
// Function: <name>
// RVA: 0x<addr> | Size: 0x<N>
// Called by: <caller1 RVA>, <caller2 RVA>
// Calls: <callee1 RVA>, <callee2 RVA>
// Convention: <calling convention>
// Prototype: <return_type> <name>(<params>)
// ============================================================
return_type calling_convention func_name(params) {
    // TODO: Phase 3
}
```

**Calling convention detection** (see `references/asm-patterns.md` for detailed patterns):
- x86: `ecx` = this → thiscall; args on stack + `add esp` after call → cdecl; `ret N` → stdcall
- x64 Windows: `rcx, rdx, r8, r9` for first 4 args
- x64 System V: `rdi, rsi, rdx, rcx, r8, r9` for first 6 args

**Checkpoint:** ✓ Call graph complete (bidirectional). ✓ All vtables identified. ✓ Struct layouts drafted (RVA + offset + size + type). ✓ C++ skeleton generated with signatures. ✓ Calling conventions assigned.

### BFS → DFS Transition

Phase 2 (BFS) is about **understanding the whole picture**. Phase 4 (DFS) is about **implementing one call chain at a time**. The transition happens after the skeleton is complete — you now have a roadmap (call graph + signatures) and can start filling in function bodies in DFS order.

Phase 3 provides the **methodology** for how to decompile a single function. Phase 4 provides the **order** in which to apply that methodology to all functions.

---

## Phase 3: Function Decompilation — Methodology

**Goal:** For a **single function**, restore readable C/C++ code from its assembly. This phase answers "how" — Phase 4 answers "what order."

### 3.1 Analyze Function Frame

```bash
af @ <addr>              # Analyze function (sets up vars)
afi @ <addr>             # Print function info with params and locals
```

**Extract:**
- Parameters: register or stack location, inferred type
- Local variables: stack offsets, inferred type
- Callee-saved registers used (frame pointer, etc.)

### 3.2 Disassemble & Read

```bash
pdf @ <addr>             # Full function disassembly
```

Read the entire function before writing any code. Identify:
- Prologue / epilogue
- Basic blocks and their relationships
- Calls to other functions (direct and indirect)
- Memory access patterns → struct member access
- Conditional branches → if/else, loops
- Jump tables → switch statements

### 3.3 Map Constructs

Use `references/asm-patterns.md` for pattern matching:
- `cmp` + `jcc` → if/else
- backward `jmp` → loop
- `cmp` + `ja` + `jmp [table+N*4]` → switch
- `jmp` at function end → tail call (`return func()`)
- `rep movsb` → `memcpy` (don't create a fake function)

### 3.4 Write Annotated Code

```cpp
// ============================================================
// Function: func_0x1000
// RVA: 0x1000 | Size: 0x40
// Called by: func_0x5000 (0x5000), func_0x3000 (0x3000)
// Calls: func_0x2000 (0x2000), func_0x4000 (0x4000)
// Convention: __thiscall (ecx = this)
// Prototype: int __thiscall func_0x1000(This* this, int a1, int a2)
// ============================================================
int __thiscall func_0x1000(This* this, int a1, int a2) {
    int result;                           // [ebp-0x4]
    int temp;                             // [ebp-0x8]

    // push rbp                    ; save frame pointer
    // mov rbp, rsp                ; set up frame
    // sub rsp, 0x10               ; allocate locals
    result = a1 + a2;                   // mov eax, [ebp+0x8]   ; load a1
                                         // add eax, [ebp+0xC]  ; add a2
    // test eax, eax               ; check if result == 0
    if (result == 0) {                  // je 0x1030            ; skip if zero
        temp = func_0x2000(a1);        // push [ebp+0x8]       ; push a1
                                         // call 0x2000
        result = temp;                   // mov [ebp-0x4], eax   ; save return
    }
    func_0x4000(result);               // push eax              ; push result
                                         // call 0x4000
    return result;                       // mov eax, [ebp-0x4]   ; load result
                                         // leave; ret
}
```

### 3.5 Self-Verification

Before marking a function done, verify:
- [ ] Parameter count matches `afi` output
- [ ] Local variable count matches `afi` output
- [ ] Every branch target is accounted for (no dead paths in recovered code)
- [ ] Every call target matches the call graph from Phase 2
- [ ] Assembly comments actually correspond to the code they annotate

### 3.6 Compiler Intrinsics

Don't create fake functions for inlined intrinsics:
- `rep movsb` → `memcpy`
- `rep stosb` → `memset`
- `repne scasb` → `strlen`
- `repe cmpsb` → `strcmp`/`memcmp`
- `sqrtsd` → `sqrt()`

**Checkpoint (per function):** ✓ Parameters verified. ✓ Locals verified. ✓ All branches covered. ✓ Assembly annotations cross-checked. ✓ No phantom intrinsic functions.

---

## Phase 4: Call Chain Completion (DFS)

**Goal:** Apply Phase 3 methodology to all functions in DFS post-order. This phase answers "what order."

### 4.1 Traversal Order

```
DFS(func):
    for each callee in func.calls:
        DFS(callee)
    implement(func)    // post-order: children first, parent after
```

By the time you implement a parent function, all its callees are already done and verified. You can call them by name and trust their signatures.

### 4.2 Implementation Priority

1. **Leaf functions** (no callees) — simplest, implement first
2. **Core algorithm functions** — highest value per effort
3. **Glue/entry functions** — after their callees are defined
4. **CRT/library stubs** — declare as `extern`, don't recover

### 4.3 Handling Complex Patterns

| Pattern | Identification | Recovery |
|---------|---------------|----------|
| Indirect call `call [eax]` | vtable dispatch | Look up vtable offset, call virtual method |
| Jump table `jmp [table+N*4]` | switch statement | Map table entries to case labels |
| Recursion | function calls itself | Verify base case exists before implementing |
| Function pointer | `mov reg, addr; call reg` | Trace data flow backward to find target |
| Tail call `jmp func` | same frame reused | `return func(...)` not `goto` |

### 4.4 External / Cross-Module Calls

Standard library and OS API calls — declare, don't recover:

```cpp
// These are imported, not recovered
extern "C" int MessageBoxA(HWND, LPCSTR, LPCSTR, UINT);
extern "C" void* malloc(size_t);
extern "C" void free(void*);
```

Record which recovered functions call which external APIs — this maps program capabilities to specific code locations.

### 4.5 Selective Implementation (Scale Awareness)

A real binary may have hundreds or thousands of functions. Recovering all of them is rarely necessary or practical. Apply triage:

| Category | Criteria | Action |
|----------|----------|--------|
| **Must recover** | On the call chain from entry/main to core logic; crypto/hash/encoding; protocol handling; file format parsing | Full Phase 3 treatment |
| **Should recover** | Called by must-recover functions but not core logic themselves; utility/helper functions | Phase 3 treatment, relaxed annotation |
| **Document only** | CRT startup, compiler helpers (`__security_init_cookie`, `__except_handler4`), thin wrappers around OS APIs | Note in report, declare as `extern` |
| **Skip** | Dead code (unreachable from any entry point); padding/alignment blocks; obfuscated non-critical paths | Document existence, skip implementation |

**"Done enough" criteria** — a function is sufficiently recovered when:
1. Its signature is known (return type, parameters, calling convention)
2. Its core logic is understood (even if not fully decompiled line-by-line)
3. Its input/output behavior is documented
4. It compiles and links against its callees without type errors

**Minimum viable deliverable:** the call chain from entry to every critical algorithm, with all intermediate functions at least having correct signatures and understood behavior. Full line-by-line decompilation is a bonus, not a requirement.

**Checkpoint:** ✓ All functions in call tree triaged. ✓ Must-recover functions fully implemented. ✓ Should-recover functions at least have signatures. ✓ Document-only functions declared as extern. ✓ API usage mapped to recovered functions.

---

## Phase 5: Testing

**Goal:** Verify recovered code correctness against the binary's actual behavior.

### 5.1 What to Test

**Critical functions** (must test, high confidence required):
- Entry point / main function
- Functions with direct user-facing behavior (UI, protocol, file format)
- Crypto / hash / encoding algorithms
- Any function that other functions' correctness depends on

**Non-critical functions** (test if time permits):
- Simple getters/setters / trivial wrappers
- Error handling / logging functions
- CRT helper functions

### 5.2 Test Methods

| Method | When | How |
|--------|------|-----|
| **Known-value** | Deterministic output (crypto, hash, checksum) | Compute expected output independently, compare |
| **Boundary** | Functions with loops/conditions | Test min, max, zero, negative, empty inputs |
| **Round-trip** | Encode/decode functions | Verify `encode(decode(x)) == x` |
| **Dynamic** | Any function with clear observable behavior | GDB breakpoint → step → compare register/memory values |
| **Cross-reference** | If Ghidra available | Compare function signatures and control flow with Ghidra's decompiler output |

### 5.3 Dynamic Verification with GDB

```bash
gdb ./target
(gdb) break *0x<func_rva>
(gdb) run
(gdb) info registers        # Compare with recovered code expectations
(gdb) ni / si               # Step through, verify control flow path
(gdb) finish                # Run to return, check return value
```

### 5.4 Test Harness Template

```cpp
// tests/test_func_0x2000.cpp
#include <cassert>
#include <cstdio>
#include <cstring>
#include "../src/module/header.h"

void test_known_value() {
    uint8_t input[] = "Hello, World!";
    uint8_t key[] = {0x41, 0x42, 0x43};
    uint8_t expected[] = {0x09, 0x0E, 0x12, /* ... */};

    func_0x2000(input, 13, key, 3);
    assert(memcmp(input, expected, 13) == 0);
    printf("PASS: test_known_value\n");
}

void test_boundary() {
    assert(func_0x2000(NULL, 0, NULL, 0) == 0);  // edge case
    printf("PASS: test_boundary\n");
}

int main() {
    test_known_value();
    test_boundary();
    return 0;
}
```

### 5.5 Handling Dependencies

Many recovered functions depend on things that are hard to test in isolation:

| Dependency | Strategy |
|-----------|----------|
| **File I/O** | Stub with in-memory buffer; write test data to temp file; or skip to dynamic verification (GDB) |
| **Network** | Stub with canned responses; or test only the protocol parsing logic with pre-captured packets |
| **Global state** | Initialize globals explicitly in test setup; or extract the pure computation into a testable sub-function |
| **Other recovered functions** | Link against the recovered implementation directly (best case) |
| **Unrecovered functions** | Declare a stub that returns a plausible value; mark test as "partial" — full verification deferred |
| **OS APIs** | Never test OS APIs — they're external. Only test that your code calls them with correct arguments |

**Decision rule:** If a function's correctness can be verified without its dependencies (pure logic, deterministic output), test it directly. If it requires a full runtime environment, defer to dynamic verification (GDB) or mark as "verified by signature match only."

**Checkpoint:** ✓ Critical functions tested. ✓ Dynamic values match. ✓ No stack corruption in test runs. ✓ Dependency strategy documented per test. ✓ Test results documented.

---

## Phase 6: Coverage Validation

**Goal:** Verify every instruction is accounted for. Iterate until satisfied.

### 6.1 Coverage Targets

| Function Type | Target | Rationale |
|--------------|--------|-----------|
| Critical functions | **100%** | Core behavior, must be fully understood |
| Supporting functions | **≥ 95%** | Minor gaps acceptable if documented |
| CRT / compiler-generated | Document only | Not worth recovering, note as compiler artifact |

### 6.2 Per-Function Coverage Check

For each function, compare disassembly against recovered code:
1. List all instruction addresses in the function (`pdf @ <addr>`)
2. Mark each as covered (✓) or uncovered (✗)
3. Uncovered instructions = gaps in recovered code

### 6.3 Common Coverage Gaps

| Pattern | Action |
|---------|--------|
| SEH / exception handling | Add `__try/__except` blocks or document handler |
| TLS callbacks | Document separately, not part of main call graph |
| Padding / alignment | Note as `.align` / `nop` (compiler artifact) |
| Dead code | Mark as unreachable (verify with control flow analysis) |
| Obfuscated code | Document; attempt deobfuscation if critical path |
| Optimized-out variables | Note as compiler optimization, adjust code accordingly |

### 6.4 Feedback Loops

When coverage is insufficient, the fix depends on *why* coverage is missing:

```
Uncovered instruction found
  │
  ├─ It belongs to a known function but was missed in decompilation
  │   → Go to Phase 3 (re-analyze that function)
  │   → Fix the code, re-verify
  │
  ├─ It belongs to a function not yet identified
  │   → Go to Phase 1 (function enumeration was incomplete)
  │   → Add the function to function_table.md
  │   → Go to Phase 2 (update call graph if needed)
  │   → Go to Phase 3 (decompile the new function)
  │
  ├─ It's a jump table / data embedded in code section
  │   → Classify as data (Phase 1.3 revisit)
  │   → Document in analysis, mark as data in coverage report
  │
  ├─ It's SEH / exception handler code
  │   → Document the handler; mark as "exception path" in coverage
  │   → Optionally add __try/__except blocks to recovered code
  │
  ├─ It's dead code (no path from any entry point reaches it)
  │   → Mark as unreachable in coverage report
  │   → No code recovery needed
  │
  └─ It's compiler-generated (padding, alignment, thunk)
      → Mark as compiler artifact in coverage report
      → No code recovery needed
```

**Loop termination:** stop iterating when:
- Critical functions: uncovered count = 0
- Non-critical functions: uncovered ratio ≤ 5%
- All remaining uncovered instructions are classified as dead code / compiler artifacts / data

**Checkpoint:** ✓ Coverage report written per function. ✓ All gaps documented with reasons. ✓ Critical functions at 100%. ✓ Non-critical ≥ 95%. ✓ Iteration complete.

---

## Annotation Standards

### Function Header (mandatory for every function)

```cpp
// ============================================================
// Function: <name>
// RVA: 0x<addr> | Size: 0x<N>
// Called by: <caller1> (<RVA>), <caller2> (<RVA>)
// Calls: <callee1> (<RVA>), <callee2> (<RVA>)
// Convention: <calling convention>
// Prototype: <return_type> <name>(<params>)
// Locals: [rbp-0x4]=var1(int), [rbp-0x8]=var2(char*)
// ============================================================
```

### Inline Assembly Comments

Every code line must have the corresponding assembly. **Verify each comment against actual disassembly** — do not generate annotations by inference alone.

```cpp
result = a + b;       // mov eax, [ebp+0x8]  ; load a
                        // add eax, [ebp+0xC]  ; add b
```

Multi-instruction sequences, grouped:
```cpp
func_0x2000(input);    // push eax             ; push input
                        // call 0x2000
                        // add esp, 4           ; caller cleanup (cdecl)
```

### Struct/Class (mandatory for every recovered type)

```cpp
// RVA: 0x4000 | Size: 0x20
// Accessors: func_0x1000, func_0x1500
// VTable: 0x3000 (5 methods)
struct SomeClass {  // RVA: 0x4000
    /* 0x00 */ void** vtable;     // [this+0x00] → func_0x1000
    /* 0x08 */ int field_a;       // [this+0x08] → func_0x1500 (used as int)
    /* 0x10 */ char* field_b;     // [this+0x10] → strlen called on it
    /* 0x18 */ uint8_t field_c;   // [this+0x18] → byte access
};
// Size: 0x20 (verified via allocation at 0x2000: push 0x20; call malloc)
```

---

## Error Recovery

| Problem | Action |
|---------|--------|
| r2 misidentifies function boundary | Manual `af @ <addr>` with correct size; check xrefs for clues |
| Stack frame analysis fails | Switch to register-based analysis; check for frameless functions |
| VTable detection false positive | Verify every entry is actually called; check for RTTI |
| Recovered code crashes in tests | Check calling convention, struct offsets, parameter types |
| Indirect call target unknown | Trace data flow backward; check function pointer assignments in data sections |
| Obfuscated / unreachable code | Document, skip non-critical; focus on functional paths first |
| Assembly annotation doesn't match code | **Stop.** Re-analyze the instruction. Fix the annotation or the code. |

---

## Multi-Architecture Notes

| Aspect | x86 (32-bit) | x86-64 | ARM64 |
|--------|-------------|--------|-------|
| First args | Stack (cdecl) | rcx, rdx, r8, r9 (Win) / rdi, rsi, rdx, rcx, r8, r9 (SysV) | x0-x7 |
| Float args | x87 / stack | xmm0-xmm3 | v0-v7 |
| this pointer | ecx (thiscall) | rcx | x0 |
| Return value | eax | rax | x0 |
| Stack alignment | 4 bytes | 16 bytes | 16 bytes |

See `references/multi-arch.md` for ARM32, MIPS, and detailed register mappings.

---

## Common Pitfalls

1. **Confusing data with code.** Check section permissions — data in `.data`/`.rdata` shouldn't be disassembled as code.

2. **Missing tail calls.** `jmp <addr>` at function end is `return func_xxx(...)`, not a goto.

3. **Wrong calling convention.** If stack corruption in tests, re-check. x86 has multiple conventions; x64 has one fastcall.

4. **Vtable entries ≠ methods.** First entries may be destructors or RTTI pointers.

5. **Optimized code reuses registers.** Track variable liveness, not just register names.

6. **Compiler intrinsics inlined.** `memcpy` → `rep movsb`, `strcmp` → `repe cmpsb`. Don't create fake functions.

7. **Ignoring SEH.** Windows SEH creates invisible control flow via `FS:[0]`.

8. **Not verifying annotations.** Assembly comments generated by inference are unreliable. Cross-check against actual disassembly.

9. **Proceeding without self-verification.** Each function must pass the Phase 3 checklist before moving on.

---

## Verification Checklist

### Phase 1 — Reconnaissance
- [ ] Binary metadata recorded (arch, compiler, packer, entry, image base)
- [ ] All functions enumerated with RVA and size
- [ ] Bidirectional call relationships recorded (incoming + outgoing)
- [ ] Data vs code regions classified
- [ ] All strings cataloged with xrefs
- [ ] Imports classified by category
- [ ] SEH / exception handling documented
- [ ] Report written

### Phase 2 — Structure Recovery
- [ ] Call graph complete (BFS, bidirectional)
- [ ] All vtables identified with method count
- [ ] Struct/class layouts: RVA + size + member offsets + types
- [ ] Struct/class member accessors documented
- [ ] C++ skeleton generated with function signatures
- [ ] Calling conventions assigned and verified

### Phase 3 — Function Decompilation
- [ ] Parameters verified against `afi` output
- [ ] Locals verified against `afi` output
- [ ] All branch paths accounted for
- [ ] Assembly annotations cross-checked with actual disassembly
- [ ] No phantom intrinsic functions created

### Phase 4 — Call Chain Completion
- [ ] All functions in call tree triaged (must-recover / should-recover / document-only / skip)
- [ ] Must-recover functions fully implemented (DFS post-order)
- [ ] Should-recover functions have at least correct signatures
- [ ] No orphaned callees (every callee has an implementation or is documented)
- [ ] External / library calls declared as `extern`
- [ ] API usage mapped to recovered functions

### Phase 5 — Testing
- [ ] Critical functions tested (known-value, boundary, dynamic)
- [ ] Dynamic values match recovered code expectations
- [ ] No stack corruption in test runs
- [ ] Dependency strategy documented per test (stub / mock / dynamic / signature-only)
- [ ] Test results documented

### Phase 6 — Coverage Validation
- [ ] Coverage report per function (instruction-level)
- [ ] Critical functions at 100%
- [ ] Non-critical functions ≥ 95%
- [ ] All gaps documented with reasons
- [ ] Iteration complete

---

## References (load on demand)

- `references/asm-patterns.md` — Assembly → C construct mapping (used in Phase 3)
- `references/common-patterns.md` — Common C++ patterns in compiled binaries (used in Phase 2-3)
- `references/r2-cheatsheet.md` — radare2/rizin command reference (used in Phase 1)
- `references/multi-arch.md` — Architecture-specific register/calling differences (used throughout)
