# Common C++ Patterns in Reverse Engineering

Reference for recognizing compiled C++ patterns. Load on demand during Phase 2 (structure recovery) and Phase 3 (decompilation).

For assembly→C construct mapping, see `asm-patterns.md`.
For architecture-specific details, see `multi-arch.md`.

---

## 1. Object Construction / Destruction

### Constructor (x64 MSVC)
```asm
mov [rcx], offset vtable        ; set vtable pointer
mov dword [rcx+0x08], 0         ; zero member
mov qword [rcx+0x10], 0         ; zero pointer member
mov rax, rcx                     ; return this
ret
```

### Scalar Deleting Destructor
```asm
mov [rcx], offset RTTI           ; restore RTTI
call virtual_destructor           ; call dtor
jmp operator_delete               ; free memory
```

### new / delete
```asm
; new: allocate → construct
push 0x20                         ; size
call operator_new
call SomeClass::SomeClass         ; constructor

; delete: destruct → free
call SomeClass::~SomeClass        ; destructor
jmp operator_delete
```

---

## 2. String Implementations

### MSVC std::string (SSO, threshold ~22 bytes)
```cpp
struct MSVCString {
    union {
        char sso_buf[22];         // small string buffer
        char* heap_ptr;           // heap when length >= 22
    };
    char length_or_flag;
    size_t capacity;
    size_t size;
};
```

### GCC libstdc++ std::string (32 bytes)
```cpp
struct GCCString {
    char* _M_dataplus;            // pointer to data
    size_t _M_string_length;
    union {
        char _M_local_buf[16];    // SSO buffer
        size_t _M_allocated_capacity;
    };
};
```

---

## 3. Virtual Function Calls

### Direct Virtual Call
```asm
mov rcx, [rbp-0x08]               ; load this
mov rax, [rcx]                     ; load vtable
call qword [rax+0x10]             ; call vtable[2] (offset 0x10 = 8-byte ptrs × index 2)
```

### VTable Layout Recovery
- First entries: often destructor(s) (scalar + array variants)
- Remaining: virtual methods in declaration order
- RTTI pointer may precede the vtable at offset -8

```cpp
// VTable at RVA: 0x3000 (recovered from usage)
void* SomeClass_vtable[] = {
    (void*)dtor_scalar,            // [0x00]
    (void*)dtor_array,             // [0x08]
    (void*)method1,                // [0x10]
    (void*)method2,                // [0x18]
};
```

---

## 4. Smart Pointers

### shared_ptr
```asm
; Copy construction — atomic ref count increment
lock inc dword [rcx+0x08]         ; ref count++
```

### unique_ptr
```asm
; Move — pointer swap (no ref counting)
xchg [rcx], rdx                    ; swap ptr with null (release)
```

---

## 5. RTTI (Runtime Type Information)

### MSVC RTTI structures
```cpp
// In .rdata section
struct TypeDescriptor {
    void* pVFTable;               // RTTICompleteObjectLocator vtable
    void* spare;
    char name[];                  // ".?AVSomeClass@@"
};

// dynamic_cast recovery:
// __RTDynamicCast(ptr, 0, &Type_A, &Type_B, 0)
// → equivalent to: dynamic_cast<B*>(A_ptr)
```

### GCC typeinfo
```cpp
// _ZTI10SomeClass — typeinfo for SomeClass
// _ZTS10SomeClass — type name string
// _ZTV10SomeClass — vtable with top_offset and RTTI references
```

---

## 6. STL Container Patterns

### map / set (Red-Black Tree)
```asm
; Tree traversal — find leftmost (minimum)
mov rcx, [rcx+0x08]               ; _M_left
test rcx, rcx
jne .loop                          ; while (left != null) go left
```

### vector access
```asm
mov rax, [rcx]                     ; _M_data pointer
movsxd rdx, dword [rbp-0x08]     ; sign-extend index
mov eax, [rax+rdx*4]              ; element access (4-byte elements)
```

### list traversal
```asm
mov rcx, [rcx+0x08]               ; node->_M_next
cmp rcx, sentinel                  ; compare with end node
je .done
; dereference: node+0x10 = data
```

### shared_ptr control block
```asm
; lock inc dword [rcx+0x08]       ; weak count
; lock inc dword [rcx+0x0C]       ; strong count
```

---

## 7. Lambda / Function Pointers

### Lambda with captures
```asm
; Load captured values from stack, call body
lea rax, [rbp-0x18]               ; address of captures
mov [rsp+0x08], rax                ; pass as hidden param
call lambda_body                   ; operator()
```

### Recovery pattern
```cpp
struct Lambda_0x6000 {             // stack-local
    int captured_x;                // [rbp-0x18]
    char* captured_s;              // [rbp-0x10]
};
void lambda_body(Lambda_0x6000* cap) {  // separate function
    printf("%s: %d\n", cap->captured_s, cap->captured_x);
}
```

---

## 8. Template Instantiations

Templates generate separate code per type. Common patterns:

| Template | Observable Pattern |
|----------|--------------------|
| `vector<int>` | `mov eax, [rax+rdx*4]` (4-byte elements) |
| `vector<double>` | `movsd xmm0, [rax+rdx*8]` (8-byte elements) |
| `vector<shared_ptr<T>>` | Element size = 16 bytes, ref count ops |
| `map<K,V>` | RB-tree traversal, `cmp` on key type |
| `function<R(Args)>` | Indirect call through function object wrapper |
| `unique_ptr<T>` | Raw pointer, no ref count, xchg on move |

---

## 9. Obfuscation Patterns

### Opaque Predicates
```asm
; Dead branch — condition always evaluates the same way:
xor eax, eax
test eax, eax
jz .real_code                      ; always taken
; ... dead code ...
```

### Control Flow Flattening
```asm
; switch(state) dispatch loop:
jmp .dispatcher
.case1: <body>; jmp .dispatcher
.case2: <body>; jmp .dispatcher
.dispatcher:
    mov eax, [ebp-0x04]           ; load state variable
    cmp eax, 1; je .case1
    cmp eax, 2; je .case2
```
**Recovery:** Map state values to original blocks, reconstruct control flow.

### String Encryption
```asm
push offset encrypted_data
call decrypt_function              ; XOR / AES / custom
; plaintext now in register or memory
```
**Recovery:** Break at decrypt return, read plaintext. Or: if XOR, derive key from known plaintext.

---

## 10. Compiler Intrinsics (Don't Create Fake Functions)

| Intrinsic | Assembly | Don't Recover As |
|-----------|---------|------------------|
| `memcpy` | `rep movsb` / `rep movsd` | `void memcpy()` |
| `memset` | `rep stosb` / `rep stosd` | `void memset()` |
| `strlen` | `xor eax,eax; repne scasb; not eax` | `strlen()` |
| `strcmp` | `repe cmpsb` | `strcmp()` |
| `memcmp` | `repe cmpsb` | `memcmp()` |
| `sqrt` | `sqrtsd xmm0, xmm0` | `sqrt()` |
| `abs` | `cdq; xor eax,edx; sub eax,edx` | `abs()` |
| `bswap` | `bswap eax` | `byteswap()` |
| `popcnt` | `popcnt eax, ecx` | `__popcnt()` |
| `tzcnt` | `tzcnt eax, ecx` | `__tzcnt()` |
