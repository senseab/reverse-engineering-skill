# Assembly → C/C++ Pattern Mapping

Quick reference for recognizing C constructs in disassembly. Use during Phase 3 function decompilation.

---

## 1. Function Prologue/Epilogue

### x86-64 (typical)
```asm
; Prologue
push rbp                 ; save frame pointer
mov rbp, rsp             ; set up frame
sub rsp, 0x20            ; allocate locals (0x20 = 32 bytes, 16-byte aligned)

; Epilogue
leave                    ; mov rsp, rbp; pop rbp
ret
```

### x86-32
```asm
; Prologue
push ebp
mov ebp, esp
sub esp, 0x10

; Epilogue
mov esp, ebp
pop ebp
ret
```

### Frameless functions (leaf / optimized)
```asm
; No frame setup — uses stack directly
sub rsp, 0x28            ; allocate space (includes 32-byte shadow space on x64)
; ... body ...
add rsp, 0x28
ret
```

---

## 2. Control Flow

### if-else
```asm
; if (a > b)
cmp edi, esi             ; compare a, b
jle .else_branch         ; jump if NOT greater
; ... then body ...
jmp .end_if
.else_branch:
; ... else body ...
.end_if:
```

### if (boolean check)
```asm
; if (ptr != NULL)
test rdi, rdi            ; test ptr against zero
je .null_case             ; jump if zero (NULL)
; ... not-null body ...
```

### Ternary / conditional move
```asm
; result = (cond) ? a : b
cmp edi, 0
mov eax, esi             ; assume b
mov edx, edi             ; assume a
cmovne eax, edx          ; if cond, use a
```

### Switch (jump table)
```asm
cmp eax, 5               ; bounds check
ja .default               ; jump if > 5 (unsigned)
jmp [rip + rax*8 + table] ; jump through table
```

### Switch (compare chain — small cases)
```asm
cmp eax, 0; je .case0
cmp eax, 1; je .case1
cmp eax, 2; je .case2
jmp .default
```

---

## 3. Loops

### while loop
```asm
.loop:
; ... body ...
cmp eax, 0               ; condition
jne .loop                ; loop while != 0

; Alternative: condition-first
jmp .check
.loop:
; ... body ...
.check:
cmp eax, 0
jne .loop
```

### for loop
```asm
xor ecx, ecx             ; i = 0
.loop:
cmp ecx, 10              ; i < 10
jge .done                ; exit if i >= 10
; ... body using ecx ...
inc ecx                  ; i++
jmp .loop
.done:
```

### do-while
```asm
.loop:
; ... body ...
cmp eax, 0               ; condition
jne .loop                ; loop while != 0
```

### Loop with break/continue
```asm
.loop:
; ... body ...
cmp eax, -1              ; break condition
je .loop_exit            ; break
cmp eax, 0               ; continue condition
je .loop_next            ; continue
; ... more body ...
.loop_next:
jmp .loop
.loop_exit:
```

---

## 4. Function Calls

### cdecl (caller cleanup)
```bash
push arg2                ; push args right-to-left
push arg1
call func                ; call
add esp, 8               ; caller cleans stack (2 args × 4 bytes)
```

### stdcall (callee cleanup, Windows x86)
```asm
push arg2
push arg1
call func                ; callee does: ret 8
; no cleanup needed by caller
```

### thiscall (MSVC x86 — ecx = this)
```asm
mov ecx, this_ptr        ; this in ecx
push arg2
push arg1
call method
```

### fastcall (first 2 args in registers)
```asm
mov ecx, arg1            ; first arg in ecx
mov edx, arg2            ; second arg in edx
push arg3                ; remaining on stack
call func
```

### System V AMD64 (Linux/Mac x64)
```asm
mov edi, arg1            ; rdi = arg1
mov esi, arg2            ; rsi = arg2
mov edx, arg3            ; rdx = arg3
mov ecx, arg4            ; rcx = arg4
mov r8d, arg5            ; r8 = arg5
mov r9d, arg6            ; r9 = arg6
; args 7+ on stack
call func
```

### Tail call optimization
```asm
; Instead of:
;   call func
;   ret
; Compiler emits:
jmp func                 ; tail call — reuse current stack frame
```

---

## 5. Common Operations

### Assignment
```asm
mov eax, value           ; eax = value
xor eax, eax             ; eax = 0
mov eax, 1               ; eax = 1
```

### Arithmetic
```asm
add eax, ecx             ; eax += ecx
sub eax, ecx             ; eax -= ecx
imul eax, ecx            ; eax *= ecx
; Division: compiler often calls __divdi3 / __moddi3 on 64-bit
cdq                      ; sign-extend eax into edx:eax (for idiv)
idiv ecx                 ; edx:eax / ecx → eax (quotient), edx (remainder)
```

### Bitwise
```asm
and eax, 0xFF            ; mask low byte
or eax, 0x10             ; set bit 4
xor eax, ecx             ; toggle bits
not eax                  ; bitwise NOT
shl eax, 2               ; eax <<= 2
shr eax, 2               ; eax >>= 2 (logical)
sar eax, 2               ; eax >>= 2 (arithmetic, sign-extend)
rol eax, cl              ; rotate left
ror eax, cl              ; rotate right
```

### Comparisons / branches
```asm
cmp eax, ecx             ; compare (sets flags)
test eax, eax            ; test against self (check zero/sign)
sete al                  ; al = 1 if equal, 0 otherwise (setcc)
movzx eax, al            ; zero-extend al to eax
```

### Memory access patterns
```asm
mov eax, [rbp-0x08]      ; load local variable
mov [rbp-0x08], ecx      ; store to local
mov eax, [rdi+0x10]      ; load struct member at offset 0x10
lea rax, [rdi+0x10]      ; get address of member (for passing)
lea rax, [rip+offset]    ; load address of RIP-relative data (string, table)
```

### String operations
```asm
rep movsb                ; memcpy (ecx = count, rsi = src, rdi = dst)
rep stosb                ; memset (ecx = count, al = value, rdi = dst)
repne scasb              ; strlen / memchr (ecx = max, al = target, rdi = str)
repe cmpsb               ; strcmp / memcmp
```

### x87 FPU (legacy float)
```asm
fld qword [rbp-0x08]     ; load double onto FPU stack
fadd qword [rbp-0x10]    ; add double
fstp qword [rbp-0x18]    ; store and pop
```

### SSE/AVX (modern float)
```asm
movsd xmm0, [rbp-0x08]   ; load double
addsd xmm0, [rbp-0x10]   ; add double
movsd [rbp-0x18], xmm0   ; store double
; Float versions: movss, addss, mulss, etc.
```

---

## 6. Calling Convention Quick ID

To determine calling convention from disassembly, check:
1. **First argument location:** `ecx` → thiscall (x86) or fastcall; `rcx` → x64; stack → cdecl/stdcall
2. **Stack cleanup:** after `ret` + `add esp, N` → cdecl; no cleanup → stdcall or callee-managed
3. **Frame pointer usage:** `ebp/rbp`-based frame vs frameless (`sub rsp` only)
4. **Shadow space:** 32 bytes reserved before `call` on x64 → always present in Windows x64

---

## 7. SEH / Exception Handling (Windows)

```asm
; SEH frame setup
push offset handler      ; push handler address
push dword fs:[0]        ; push previous handler chain
mov dword fs:[0], esp    ; install new handler

; In handler:
mov eax, [ebp+0x08]      ; exception code
cmp eax, 0xC0000005      ; STATUS_ACCESS_VIOLATION
je .handle_violation
```

Map to C: `__try { ... } __except(filter) { ... }`
