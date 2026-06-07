# Architecture-Specific Differences

Quick reference for handling different CPU architectures during reverse engineering.

---

## x86 (32-bit) vs x86-64

### Register Usage

| Purpose | x86 (cdecl) | x86-64 (System V) | x86-64 (Windows) |
|---------|-------------|-------------------|-------------------|
| Return value | eax | rax | rax |
| Arg 1 | [esp+4] | rdi | rcx |
| Arg 2 | [esp+8] | rsi | rdx |
| Arg 3 | [esp+0xC] | rdx | r8 |
| Arg 4 | [esp+0x10] | rcx | r9 |
| Arg 5+ | [esp+...] | r8, r9 | stack |
| Float args | x87 FPU stack | xmm0-xmm3 | xmm0-xmm3 |
| Callee-saved | ebx, esi, edi, ebp | rbx, r12-r15 | rbx, rbp, rdi, rsi, r12-r15 |
| this pointer | ecx (MSVC) | — | rcx |

### Stack

| Aspect | x86 | x86-64 |
|--------|-----|--------|
| Alignment | 4 bytes | 16 bytes (before `call`) |
| Direction | Arguments pushed right-to-left | Registers first, then stack |
| Shadow space | N/A | 32 bytes mandatory on Windows |
| Red zone | N/A | 128 bytes below rsp (System V only) |

### Key Differences to Watch

- **x86 `__stdcall`:** callee cleans stack (`ret N`). x64 has no stdcall — always callee-managed.
- **x86 `__cdecl`:** caller cleans stack (`add esp, N` after call). Still exists on x64 but rare.
- **x86 `__fastcall`:** first 2 args in ecx/edx. x64 is always fastcall (4+ args in registers).
- **x87 vs SSE:** x86 code uses x87 FPU (`fld`/`fstp`). x64 code uses SSE (`movsd`/`addsd`).

---

## ARM64 (AArch64)

### Register Usage

| Purpose | Register |
|---------|----------|
| Return value | x0 |
| Args 1-8 | x0-x7 |
| Float args 1-8 | v0-v7 |
| this pointer | x0 |
| Callee-saved | x19-x28 |
| Frame pointer | x29 (fp) |
| Link register | x30 (lr) |
| Stack pointer | sp |

### Calling Convention (AAPCS64)

```asm
; Function call
mov x0, arg1             ; first arg in x0
mov x1, arg2             ; second arg in x1
bl func                  ; branch with link (call)
; return value in x0
```

### Function Prologue
```asm
; Standard prologue
stp x29, x30, [sp, #-0x20]!   ; save frame pointer and link register
mov x29, sp                     ; set frame pointer
stp x19, x20, [sp, #0x10]     ; save callee-saved registers
```

### Key Patterns

- **No conditional move (like cmov):** ARM uses conditional instructions directly
  ```asm
  cmp x0, x1
  csel x2, x3, x4, gt         ; x2 = (x0 > x1) ? x3 : x4
  ```
- **PC-relative addressing:** `adrp` + `add` for data access
  ```asm
  adrp x0, #page              ; load page address
  add x0, x0, #offset          ; add offset within page
  ```
- **Literal pool:** `ldr x0, =constant` loads from nearby constant pool

---

## ARM (32-bit, Thumb/ARM mode)

### Register Usage

| Purpose | ARM mode | Thumb mode |
|---------|----------|------------|
| Return value | r0 | r0 |
| Args 1-4 | r0-r3 | r0-r3 |
| this pointer | r0 | r0 |
| Callee-saved | r4-r11 | r4-r11 |
| Stack pointer | sp (r13) | sp |
| Link register | lr (r14) | lr |
| PC | pc (r15) | pc |

### Thumb Mode Detection

- Instructions at **odd addresses** (bit 0 set) → Thumb mode
- `bx lr` or `pop {pc}` return from Thumb functions
- `bl` (32-bit) vs `bl` (16-bit in Thumb)

### Conditional Execution

ARM (not Thumb) supports predicated instructions:
```asm
cmp r0, #0
moveq r1, #1            ; r1 = 1 only if r0 == 0 (EQ condition)
addne r1, r1, #1        ; r1 += 1 only if r0 != 0
```

Map to C: `r1 = (r0 == 0) ? 1 : r1 + 1;` or nested ternary.

---

## MIPS

### Register Usage

| Purpose | Register |
|---------|----------|
| Return value | $v0, $v1 |
| Args 1-4 | $a0-$a3 |
| Callee-saved | $s0-$s7 |
| Temp (caller-saved) | $t0-$t9 |
| Frame pointer | $fp ($s8) |
| Stack pointer | $sp |
| Return address | $ra |

### Calling Convention

```asm
; Function call
move $a0, $t0            ; arg1 = $t0
move $a1, $t1            ; arg2 = $t1
jal func                 ; jump and link (call)
nop                      ; branch delay slot (always!)
; return in $v0
```

### Key Patterns

- **Branch delay slot:** instruction after `j`/`jal`/`beq` always executes
  ```asm
  beq $t0, $zero, label   ; if ($t0 == 0) goto label
  addi $t1, $t1, 1        ; THIS ALWAYS EXECUTES (delay slot!)
  ```
- **No condition codes:** comparisons are explicit `beq`/`bne`/`bgtz`/`blez`
- **Load delay:** value not available immediately after `lw` (1 cycle gap)

---

## Common Multi-Arch Gotchas

1. **Endianness:** ARM can be big-endian (rare). MIPS can be big or little. x86 is always little-endian.
2. **Alignment faults:** ARM/MIPS may fault on unaligned access. x86 handles it (slowly).
3. **PIC/PIE:** On ARM/MIPS, PC-relative addressing is the norm. On x86, it's optional.
4. **Position-independent code:** `lea rax, [rip+offset]` (x64), `adr` (ARM), `lui+addiu` (MIPS).
5. **Instruction width:** x86 has variable-length instructions (1-15 bytes). ARM/Thumb have fixed 4/2-byte. MIPS fixed 4-byte.
