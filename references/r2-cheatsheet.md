# radare2 / rizin Quick Reference for Reverse Engineering

## Launch & Basic

```bash
r2 -A <binary>              # Open with auto-analysis
r2 -d <binary>              # Debug mode (dynamic analysis)
r2 -D <binary>              # Debug with r_debug
r2 -qc 'aaa; aflj' <bin>   # Batch: analyze + JSON function list
rizin -A <binary>           # Same with rizin (newer fork)
```

## Navigation

| Command | Description |
|---------|-------------|
| `s <addr>` | Seek to address (hex, decimal, or symbol) |
| `s+ <offset>` | Seek relative (+/-) |
| `s++ <addr>` | Push current seek, go to addr |
| `so <N>` | Seek to Nth opcode forward |
| `sr <addr>` | Seek to relative address |

## Analysis

| Command | Description |
|---------|-------------|
| `aa` | Basic analysis |
| `aaa` | Full auto-analysis |
| `aaaa` | Even more aggressive analysis |
| `afr` | Analyze function recursively |
| `af @ <addr>` | Analyze function at address |
| `afn <name> <addr>` | Rename function |
| `afi @ <addr>` | Function info |
| `afi~bp` | Show base pointer frame |
| `afi~call` | Show function calls |

## Disassembly

| Command | Description |
|---------|-------------|
| `pd <N>` | Print N disassembled instructions |
| `pdN` | Print N instructions (newline-separated) |
| `pdf` | Print current function disassembly |
| `pdf @ <addr>` | Print function at address |
| `pdr` | Recursive disassembly |
| `pdrj` | Recursive disassembly (JSON) |
| `pdr~call` | Filter recursive disassembly for calls |

## Data Types

| Command | Description |
|---------|-------------|
| `px <N>` | Hex dump N bytes |
| `pxw <N>` | Hex dump as 32-bit words |
| `pxq <N>` | Hex dump as 64-bit words |
| `ps` | Print string at current address |
| `ps @ <addr>` | Print string at address |
| `psx` | Print string with escape sequences |
| `pf <fmt>` | Print data with format (e.g., `pf .iiQ`) |
| `C` | List comments |
| `CC <text>` | Add comment at current address |

## Cross-References

| Command | Description |
|---------|-------------|
| `axt @ <addr>` | Xrefs TO address (who calls this?) |
| `axf @ <addr>` | Xrefs FROM address (what does this call?) |
| `axfl @ <addr>` | Xrefs FROM with labels |
| `axtj @ <addr>` | Xrefs TO (JSON) |
| `axff @ <addr>` | All xrefs from function |

## Graphs

| Command | Description |
|---------|-------------|
| `agc` | Call graph (ASCII art) |
| `agcj` | Call graph (JSON) |
| `agC` | Global call graph |
| `agCd` | Call graph (dot/Graphviz) |
| `agc @ <addr>` | Call graph for function |
| `agf` | Control flow graph (ASCII) |
| `agfj` | Control flow graph (JSON) |

## Structs & Types

```bash
# Define a struct
t SomeStruct { int field_a; int field_b; char* field_c; }
tp SomeStruct                        # Print struct type

# Apply type to address
td "typedef struct { int x; int y; } Point;"
taf <addr> Point                    # Apply type to function

# Parse C header (Ghidra exports)
tpf types.h                          # Parse C header file
```

## Search

| Command | Description |
|---------|-------------|
| `/ <string>` | Search for string in code |
| `/x <hex>` | Search for hex bytes |
| `/r <addr>` | Search references to address |
| `/R <addr>` | Search references (reverse) |
| `/c <asm>` | Search for assembly instruction |

## Routines & Patterns

```bash
# Find functions by pattern
afl~push          # Functions containing 'push'
afl~xor           # Functions containing 'xor'

# Find specific patterns
s /x 554889e5     # Search for "push rbp; mov rbp, rsp"

# List all strings with xrefs
izz~str.          # Strings containing "str."
axt @ str.main    # Xrefs to "main" string
```

## Scripting (r2pipe)

### Python
```python
import r2pipe

r2 = r2pipe.open("target.exe")
r2.cmd("aaa")

# Get function list as JSON
functions = r2.cmdj("aflj")
for func in functions:
    print(f"0x{func['offset']:x} {func['name']} size={func['size']}")

# Disassemble function
disasm = r2.cmdj("pdfj @ 0x1000")
for inst in disasm['ops']:
    print(f"0x{inst['offset']:x}: {inst['disasm']}")

r2.quit()
```

### One-liners
```bash
# JSON function list
r2 -qc 'aaa; aflj' target.exe | python3 -m json.tool

# Function call pairs (source → target)
r2 -qc 'aaa; afcj' target.exe | python3 -c "
import json,sys
for f in json.load(sys.stdin):
    for c in f.get('callrefs',[]):
        print(f'0x{f[\"offset\"]:x} → 0x{x[\"addr\"]:x}')
"

# All strings with cross-references
r2 -qc 'aaa; izj' target.exe | python3 -c "
import json,sys
for s in json.load(sys.stdin):
    print(f\"0x{s['paddr']:x}: {s['string']}\")
"
```

## Export & Reporting

```bash
# Export disassembly to file
r2 -qc 'aaa; pd 200 > disasm.txt' target.exe

# Export function list
r2 -qc 'aaa; afl > func_list.txt' target.exe

# Generate dot graph (convert with graphviz)
r2 -qc 'aaa; agCd > callgraph.dot' target.exe
dot -Tpng callgraph.dot -o callgraph.png
```

## Colorized Output Tips

```bash
# Enable colors
r2 -e scr.color=1 target.exe

# Disable pager (important for piping)
r2 -e scr.null=true target.exe

# Set architecture explicitly
r2 -a x86 -b 64 target.exe     # x86-64
r2 -a arm -b 32 target.exe     # ARM 32-bit
```

## Common Workflow Scripts

### Full Function Analysis Script
```
#!/usr/bin/env python
"""Analyze all functions and produce a markdown table."""
import r2pipe, json

r2 = r2pipe.open("target.exe")
r2.cmd("aaa")

funcs = r2.cmdj("aflj")
print("| RVA | Size | Name | Calls | Called By |")
print("|-----|------|------|-------|-----------|")
for f in funcs:
    addr = f["offset"]
    name = f["name"]
    size = f["size"]
    calls = [hex(c["addr"]) for c in f.get("callrefs", []) if c["type"] == "CALL"]
    callers = r2.cmdj(f"axtj @ {addr}") or []
    caller_names = [hex(c["from"]) for c in callers]
    print(f"| 0x{addr:x} | 0x{size:x} | {name} | {', '.join(calls)} | {', '.join(caller_names)} |")

r2.quit()
```
