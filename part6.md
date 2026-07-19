# Types of Instructions in a General Purpose Computer

### Computer Organization & Architecture | Cybersecurity Student Notes

> **Series position:** Von Neumann → Registers → Forensics Series → **Instruction Types (this)**
> **Connection to forensics:** Every attack, exploit, and malware sample ultimately reduces to sequences of these three instruction categories. Understanding instruction types is prerequisite knowledge for reverse engineering, shellcode analysis, and exploit development.
> **Lab targets:** GDB disassembly on your own compiled programs, Ghidra analysis, shellcode study

---

## Table of Contents

1. [What Is an Instruction?](#1-what-is-an-instruction)
2. [The Three Categories — Overview](#2-the-three-categories--overview)
3. [Data Transfer Instructions](#3-data-transfer-instructions)
4. [Data Manipulation Instructions](#4-data-manipulation-instructions)
5. [Program Control Instructions](#5-program-control-instructions)
6. [Instruction Format — How Instructions Are Encoded](#6-instruction-format--how-instructions-are-encoded)
7. [Instruction Set Architecture (ISA) — Real World](#7-instruction-set-architecture-isa--real-world)
8. [Cybersecurity: Instructions as Attack Surface](#8-cybersecurity-instructions-as-attack-surface)
9. [Reading Assembly — Skills for Security](#9-reading-assembly--skills-for-security)
10. [Shellcode — Instructions as Weapons](#10-shellcode--instructions-as-weapons)
11. [Practical Labs](#11-practical-labs)
12. [Quick Reference — Instruction Cheat Sheet](#12-quick-reference--instruction-cheat-sheet)

---

## 1. What Is an Instruction?

### Definition

An **instruction** is a binary command given to a processor that tells it exactly what operation to perform, what data to use, and where to put the result.

```
Human level:   "Add the numbers 10 and 20, store result in variable C"
                        ↓
Assembly level: ADD EAX, EBX    (EAX=10, EBX=20, result in EAX)
                        ↓
Machine code:   01 D8             (raw bytes the CPU understands)
                        ↓
CPU action:     ALU performs binary addition, result placed in EAX register
```

### Instruction Set

An **Instruction Set** (or ISA — Instruction Set Architecture) is the complete collection of instructions a particular processor understands.

```
Different processors = Different instruction sets:
  x86 / x86-64   → Intel and AMD desktop/laptop CPUs
  ARM / ARM64     → Mobile phones, Apple M-series, Raspberry Pi
  MIPS            → Older routers, some embedded systems
  RISC-V          → Open-source, growing use
  PowerPC         → Older Macs, game consoles (PS3, Xbox 360)
```

> **Security relevance:** Malware written for x86 Windows doesn't run on ARM Android. Shellcode must be written for the specific target architecture. Buffer overflows on x86-64 work differently than on 32-bit x86.

### The Instruction Cycle (How Each Instruction Executes)

```
┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│   FETCH    │───▶│   DECODE   │───▶│  EXECUTE   │───▶│  WRITEBACK │
│            │    │            │    │            │    │            │
│ PC → IR    │    │ Identify   │    │ ALU does   │    │ Store      │
│ PC = PC+1  │    │ what type  │    │ the work   │    │ result     │
│            │    │ of instr   │    │            │    │            │
└────────────┘    └────────────┘    └────────────┘    └────────────┘
     ▲                                                       │
     └───────────────────────────────────────────────────────┘
                    (loop back for next instruction)
```

---

## 2. The Three Categories — Overview

```
ALL INSTRUCTIONS IN A GENERAL PURPOSE COMPUTER
═══════════════════════════════════════════════════════════════
│                                                             │
│  1. DATA TRANSFER INSTRUCTIONS                              │
│     → Move data from place to place                         │
│     → Register ↔ Register                                   │
│     → Register ↔ Memory                                     │
│     → Register ↔ I/O device                                 │
│     Examples: LOAD, STORE, MOVE, PUSH, POP, IN, OUT        │
│                                                             │
│  2. DATA MANIPULATION INSTRUCTIONS                          │
│     → Change, transform, or compute data                    │
│     Sub-categories:                                         │
│       • Arithmetic: ADD, SUB, MUL, DIV, INC, DEC           │
│       • Logical: AND, OR, XOR, NOT, CMP                    │
│       • Shift/Rotate: SHL, SHR, ROL, ROR, SAR              │
│                                                             │
│  3. PROGRAM CONTROL INSTRUCTIONS                            │
│     → Change what instruction executes next                 │
│     → Conditionals, loops, function calls                   │
│     Examples: JMP, JZ, JNZ, CALL, RET, LOOP, NOP           │
│                                                             │
═══════════════════════════════════════════════════════════════
```

---

## 3. Data Transfer Instructions

### Purpose

Move data from one location to another **without changing the data itself**.

```
Source locations:   Registers, Memory, I/O ports, Stack
Destination:        Registers, Memory, I/O ports, Stack
Rule:               Data value is COPIED — source remains unchanged
                    (unless it's an exchange operation)
```

### Complete Data Transfer Instruction Table

| Instruction      | Mnemonic | Operation              | Example                                                 |
| ---------------- | -------- | ---------------------- | ------------------------------------------------------- |
| **Load**         | LD / MOV | Memory → Register      | `MOV EAX, [0x1000]` → load from address 0x1000 into EAX |
| **Store**        | ST / MOV | Register → Memory      | `MOV [0x1000], EAX` → save EAX to address 0x1000        |
| **Move**         | MOV      | Register → Register    | `MOV EBX, EAX` → copy EAX into EBX                      |
| **Exchange**     | XCHG     | Swap two locations     | `XCHG EAX, EBX` → EAX and EBX swap values               |
| **Push**         | PUSH     | Register → Stack       | `PUSH EAX` → save EAX to top of stack                   |
| **Pop**          | POP      | Stack → Register       | `POP EBX` → restore value from stack into EBX           |
| **Input**        | IN       | I/O port → Register    | `IN AL, 0x60` → read keyboard port                      |
| **Output**       | OUT      | Register → I/O port    | `OUT 0x21, AL` → write to interrupt controller          |
| **Load Address** | LEA      | Load effective address | `LEA EAX, [EBP-4]` → load address, not value            |

### Transfer Paths Diagram

```
┌─────────────────────────────────────────────────────────┐
│                  DATA TRANSFER PATHS                    │
│                                                         │
│  ┌──────────┐  MOV/XCHG  ┌──────────┐                 │
│  │  Reg A   │◄──────────▶│  Reg B   │  Register-Reg   │
│  └──────────┘            └──────────┘                  │
│       │                       │                        │
│       │ LOAD/STORE            │ LOAD/STORE             │
│       │                       │                        │
│       ▼                       ▼                        │
│  ┌────────────────────────────────┐                    │
│  │         MAIN MEMORY           │                     │
│  └────────────────────────────────┘                    │
│       │                                                 │
│       │ PUSH/POP                                        │
│       ▼                                                 │
│  ┌──────────┐   IN/OUT   ┌──────────┐                  │
│  │  STACK   │            │  I/O     │  Port I/O        │
│  └──────────┘            │  Device  │                  │
│                          └──────────┘                  │
└─────────────────────────────────────────────────────────┘
```

### PUSH and POP — Stack Operations (Critical for Security)

```
PUSH EAX:
  1. RSP = RSP - 8     (stack grows downward, 8 bytes for 64-bit)
  2. Memory[RSP] = EAX  (write value to new top of stack)

POP EBX:
  1. EBX = Memory[RSP]  (read value from top of stack)
  2. RSP = RSP + 8      (shrink stack)

Stack before/after PUSH EAX (EAX = 0x41414141):
   Before:          After:
   RSP → [???]      RSP → [0x41414141]  ← new top
         [???]             [???]

SECURITY CRITICAL:
  • CALL instruction does: PUSH return_address; JMP function
  • RET instruction does:  POP RIP (loads return address into instruction pointer)
  • BUFFER OVERFLOW abuses this: overwrite the saved return address on stack
    so when function executes RET → CPU jumps to attacker's address
```

### Security Relevance of Data Transfer Instructions

**LOAD/STORE — Arbitrary Memory Read/Write:**

```c
// Vulnerability: out-of-bounds array access
int arr[10];
int val = arr[user_input];   // If user_input = 1000, reads arbitrary memory
                              // Equivalent to: LOAD from memory[arr_base + 1000*4]
arr[user_input] = 0xdeadbeef; // Writes arbitrary memory
                               // Equivalent to: STORE 0xdeadbeef to memory[arr_base + ...]
```

**MOV — Information Disclosure:**

```asm
; Passwords moved through registers in plaintext:
mov eax, [password_buffer]  ; Password now in EAX
cmp eax, [stored_hash]      ; Compare — if debugging, can read EAX!
; Attacker with debugger attached can read EAX at this instruction
; → Password visible in register at comparison point
```

**IN/OUT — Privileged Hardware Access:**

```asm
; x86 I/O port instructions — Ring 0 (kernel) only:
in  al, 0x60    ; Read keyboard controller
out 0x43, al    ; Write PIT timer

; If attacker achieves Ring 0 (kernel exploit):
; → Can directly read/write hardware via IN/OUT
; → Keylogger at hardware level (reads 0x60 = every keypress)
; → Timer manipulation, DMA control
```

---

## 4. Data Manipulation Instructions

### Purpose

**Perform operations that change the value of data.** Input goes in, transformed output comes out.

### 4A: Arithmetic Instructions

```
Operations on numeric values. ALU performs the actual computation.

┌─────────────────────────────────────────────────────────────┐
│  ARITHMETIC INSTRUCTIONS                                    │
├────────────┬────────────────────────────────────────────────┤
│ ADD a, b   │ a = a + b                                      │
│ SUB a, b   │ a = a - b                                      │
│ MUL a, b   │ result = a × b (may use implicit registers)    │
│ DIV a, b   │ quotient and remainder (may use implicit regs) │
│ INC a      │ a = a + 1 (faster than ADD a, 1)               │
│ DEC a      │ a = a - 1                                      │
│ NEG a      │ a = -a (two's complement negation)             │
│ CMP a, b   │ compute a - b but ONLY set flags, no result    │
└────────────┴────────────────────────────────────────────────┘

FLAGS SET BY ARITHMETIC:
  ZF (Zero Flag):     Set if result == 0
  SF (Sign Flag):     Set if result is negative
  CF (Carry Flag):    Set on unsigned overflow
  OF (Overflow Flag): Set on signed overflow
  AF (Auxiliary):     Set on carry from bit 3 (BCD arithmetic)
  PF (Parity Flag):   Set if low byte has even number of 1-bits
```

**Integer Overflow — Security Critical:**

```c
// Unsigned integer overflow (wraps around):
uint8_t x = 255;
x = x + 1;          // x = 0  (overflow! wraps to 0)
// Assembly: ADD AL, 1 → CF (Carry Flag) set, AL = 0x00

// Security impact:
uint32_t size = user_input + 4;   // If user_input = 0xFFFFFFFF:
                                   // size = 3 (integer overflow!)
void *buf = malloc(size);          // Allocates 3 bytes
memcpy(buf, data, user_input);     // Copies 4GB → HEAP OVERFLOW
```

```c
// Signed integer overflow (undefined behavior in C):
int x = 2147483647;    // INT_MAX (0x7FFFFFFF)
x = x + 1;             // Undefined! Usually: -2147483648 (0x80000000)

// Security impact in authentication:
int length = strlen(user_input);
if (length + header_size < BUFFER_SIZE) {   // length can overflow to negative!
    // Negative < BUFFER_SIZE → bypass check!
    memcpy(buffer, user_input, length);      // Overflow!
}
```

### 4B: Logical Instructions

```
Bitwise operations on individual bits of values.

┌──────────────────────────────────────────────────────────────┐
│  LOGICAL INSTRUCTIONS                                        │
├───────────────┬──────────────────────────────────────────────┤
│ AND  a, b     │ Each bit: 1 AND 1 = 1, else 0               │
│ OR   a, b     │ Each bit: 0 OR 0 = 0, else 1                │
│ XOR  a, b     │ Each bit: same = 0, different = 1            │
│ NOT  a        │ Each bit flipped: 0→1, 1→0                  │
│ TEST a, b     │ AND but only set flags, no result stored     │
└───────────────┴──────────────────────────────────────────────┘

TRUTH TABLES:
  A   B  │ AND │  OR │ XOR │
  ────────┼─────┼─────┼─────┤
  0   0  │  0  │  0  │  0  │
  0   1  │  0  │  1  │  1  │
  1   0  │  0  │  1  │  1  │
  1   1  │  1  │  1  │  0  │
```

**Logical Instructions in Security:**

```asm
; AND — Masking / Testing specific bits:
AND EAX, 0x0F        ; Zero out upper 4 bits, keep lower 4 (bit masking)
AND EAX, 0xFFFFFFFE  ; Clear bit 0 (force even alignment)

; Used in permissions/flags checking:
TEST AL, 0x01        ; Test if bit 0 is set (is value odd?)
JZ  even_handler     ; Jump if bit 0 was 0 (Zero Flag set)

; OR — Setting specific bits:
OR  EAX, 0x20        ; Set bit 5 (e.g., make character lowercase in ASCII)
OR  EAX, 0x80000000  ; Set MSB (sign bit)

; XOR — The most security-relevant logical instruction:
XOR EAX, EAX         ; Zero a register (fastest way: EAX = EAX XOR EAX = 0)
XOR EAX, key         ; Simple stream cipher encryption/decryption
XOR EAX, 0xFF        ; Toggle all bits of low byte
```

**XOR — Foundation of Cryptography:**

```python
# XOR is its own inverse: (A XOR K) XOR K = A
plaintext  = 0b10110101   # 0xB5
key        = 0b11001100   # 0xCC
ciphertext = plaintext ^ key   # 0b01111001 = 0x79 (encrypted)
decrypted  = ciphertext ^ key  # 0b10110101 = 0xB5 (original!)

# XOR used in:
# - Stream ciphers (RC4, ChaCha20)
# - Block cipher rounds (AES uses XOR with round keys)
# - Malware obfuscation (XOR-encode payload with repeating key)
# - One-time pad (perfect secrecy if key = len(plaintext) and key is random)
```

**Malware XOR Obfuscation:**

```python
# Simple malware encoding with XOR:
shellcode  = b"\x31\xc0\x50\x68\x2f\x2f\x73\x68"  # /bin/sh shellcode
xor_key    = 0x42
encoded    = bytes([b ^ xor_key for b in shellcode])
# Encoded shellcode looks like random data — bypasses simple AV signature

# At runtime, malware XOR-decodes itself before executing:
decoded    = bytes([b ^ xor_key for b in encoded])   # Original restored!
```

### 4C: Shift and Rotate Instructions

```
Move bits left or right within a register.

┌──────────────────────────────────────────────────────────────┐
│  SHIFT/ROTATE INSTRUCTIONS                                   │
├────────────────┬─────────────────────────────────────────────┤
│ SHL  a, n      │ Logical Shift Left n positions              │
│                │ = multiply by 2^n (bits shifted out lost)   │
│ SHR  a, n      │ Logical Shift Right n positions             │
│                │ = divide by 2^n (fills with 0s from left)  │
│ SAR  a, n      │ Arithmetic Shift Right n positions          │
│                │ = signed divide by 2^n (fills with sign bit)│
│ ROL  a, n      │ Rotate Left — bits shifted out come back    │
│ ROR  a, n      │ Rotate Right — same                         │
│ RCL  a, n      │ Rotate Left through Carry Flag              │
│ RCR  a, n      │ Rotate Right through Carry Flag             │
└────────────────┴─────────────────────────────────────────────┘

VISUAL — SHL EAX, 2 (shift left 2 positions = multiply by 4):
  Before: EAX = 0 0 0 0 1 0 1 0  (= 10)
                │ │ │ │ │ │ │ │
                ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼
  After:  EAX = 0 0 1 0 1 0 0 0  (= 40) ← 10 × 4
                          └──┘ filled with zeros

VISUAL — SHR EAX, 1 (shift right 1 position = divide by 2):
  Before: EAX = 0 0 1 0 1 0 1 0  (= 42)
  After:  EAX = 0 0 0 1 0 1 0 1  (= 21) ← 42 / 2

VISUAL — ROL EAX, 1 (rotate left 1 position):
  Before: EAX = 1 0 0 0 1 0 1 0
  After:  EAX = 0 0 0 1 0 1 0 1  ← bit that fell off left comes in from right
```

**Shift Instructions in Security:**

```c
// Fast powers of 2 (compiler generates SHL/SHR):
int x = 5;
int y = x << 3;    // y = 5 * 8 = 40  (SHL EAX, 3)
int z = 64 >> 2;   // z = 64 / 4 = 16 (SHR EAX, 2)

// Permission bitmasks (Linux file permissions use shifts):
#define READ_PERM    (1 << 2)   // 0b100 = 4
#define WRITE_PERM   (1 << 1)   // 0b010 = 2
#define EXECUTE_PERM (1 << 0)   // 0b001 = 1
// rwxrwxrwx = 0b111111111 = 0x1FF

// Hash functions use rotations (SHA-256 uses ROTR):
// ROTR(x, n) = (x >> n) | (x << (32-n))
uint32_t rotr(uint32_t x, int n) {
    return (x >> n) | (x << (32 - n));
}
```

**Shift in Malware (Encoding/Obfuscation):**

```asm
; Decoder stub commonly seen in shellcode:
decode_loop:
    xor byte [esi], 0x42      ; XOR each byte with key
    ror byte [esi], 3         ; Rotate right 3 bits (additional obfuscation)
    inc esi                   ; Next byte
    loop decode_loop          ; Repeat for all bytes
; After loop: original shellcode is decoded, then jump to it
```

---

## 5. Program Control Instructions

### Purpose

Change **which instruction executes next**. Normally the PC/IP increments sequentially, but control instructions can break that sequence to implement:

- Conditions (if/else)
- Loops (for/while)
- Function calls and returns
- Error handling

### Types of Program Control Instructions

```
┌─────────────────────────────────────────────────────────────────┐
│  PROGRAM CONTROL INSTRUCTIONS                                   │
├───────────────────────────────────────────────────────────────  │
│  UNCONDITIONAL BRANCH / JUMP                                    │
│  JMP target    → PC = target (always jump, no condition)        │
│                                                                 │
│  CONDITIONAL BRANCH (check FLAGS register first)                │
│  JZ   target   → Jump if Zero Flag set (result was zero)        │
│  JNZ  target   → Jump if Not Zero                               │
│  JE   target   → Jump if Equal (same as JZ after CMP)           │
│  JNE  target   → Jump if Not Equal                              │
│  JG   target   → Jump if Greater (signed)                       │
│  JL   target   → Jump if Less (signed)                          │
│  JA   target   → Jump if Above (unsigned)                       │
│  JB   target   → Jump if Below (unsigned)                       │
│  JS   target   → Jump if Sign flag set (negative result)        │
│  JO   target   → Jump if Overflow flag set                      │
│  JC   target   → Jump if Carry flag set                         │
│                                                                 │
│  CALL / RETURN (function calls)                                 │
│  CALL func     → PUSH next_PC; JMP func  (save return address)  │
│  RET           → POP PC  (return to caller)                     │
│  RET n         → POP PC; RSP += n  (clean up stack args)        │
│                                                                 │
│  LOOP                                                           │
│  LOOP target   → DEC CX; if CX != 0: JMP target                │
│                                                                 │
│  SKIP                                                           │
│  ISZ  addr     → Increment [addr]; Skip next if result == 0     │
│                                                                 │
│  NO OPERATION                                                   │
│  NOP           → Do nothing (PC = PC + 1, 1 cycle wasted)      │
│                                                                 │
│  HALT                                                           │
│  HLT           → Stop execution (CPU halts until interrupt)     │
└─────────────────────────────────────────────────────────────────┘
```

### How Conditions Map to Assembly

```c
// C code → Assembly translation:

// IF statement:
if (a == b) {
    do_something();
}
// Assembly:
CMP EAX, EBX          ; compute a - b, set flags
JNE skip_body         ; if NOT equal, skip body
CALL do_something     ; equal → execute body
skip_body:

// WHILE LOOP:
while (i < 10) {
    i++;
}
// Assembly:
loop_start:
    CMP ECX, 10       ; compare i to 10
    JGE loop_end      ; if i >= 10, exit loop
    INC ECX           ; i++
    JMP loop_start    ; go back to start
loop_end:

// FUNCTION CALL:
result = add(a, b);
// Assembly:
PUSH b                ; push argument b
PUSH a                ; push argument a
CALL add              ; → saves return address, jumps to add
ADD RSP, 8            ; clean up stack arguments
; result is in EAX (by calling convention)
```

### CALL and RET — The Heart of Exploit Development

```
CALL instruction mechanics:
  1. Pushes address of NEXT instruction onto stack (return address)
  2. Jumps to the function address

Stack during function execution:
  ┌─────────────────────────┐  ← RSP (top of stack)
  │  Local variables        │
  ├─────────────────────────┤
  │  Saved RBP              │
  ├─────────────────────────┤
  │  Return Address ← !!!   │  ← If overwritten = exploit!
  ├─────────────────────────┤
  │  Caller's stack frame   │
  └─────────────────────────┘

RET instruction mechanics:
  1. Pops value from stack top into RIP (instruction pointer)
  2. Execution continues at that address

BUFFER OVERFLOW abuses RET:
  If attacker fills buffer beyond its bounds:
  → Overwrites "Return Address" on stack
  → When function executes RET:
    → Pops attacker's address into RIP
    → CPU jumps there → arbitrary code execution
```

### NOP — Simple But Security Relevant

```asm
NOP    ; 0x90 in x86 — "No Operation" — does nothing for 1 cycle

Security uses:
  1. NOP SLED (for shellcode landing):
     Shellcode needs exact address to land at.
     NOP sled: hundreds of NOP instructions before shellcode.
     If attacker jumps anywhere in the sled → slides into shellcode!

     Memory: [AAAA...AAAA][NOP NOP NOP NOP NOP...][SHELLCODE]
                ↑ padding     ↑ NOP sled              ↑ actual code

     Attacker doesn't need exact shellcode address —
     any address landing in the sled works!

  2. Binary patching (software cracking):
     NOP out security checks:
     Original:   JZ  license_invalid    ; if zero: bad license
     Patched:    NOP; NOP               ; overwrite with NOPs
     Effect: the jump never happens → license check bypassed!

  3. Anti-disassembly (malware):
     Malware inserts random NOP-equivalent instructions
     to confuse disassemblers and analysts
```

---

## 6. Instruction Format — How Instructions Are Encoded

### Generic Instruction Format

```
A machine instruction is a sequence of bits broken into fields:

┌─────────────┬─────────────┬─────────────┬─────────────┐
│   OPCODE    │  OPERAND 1  │  OPERAND 2  │  OPERAND 3  │
│  (what to   │  (destination│  (source 1) │  (source 2) │
│   do)       │   register) │             │  or immediate│
└─────────────┴─────────────┴─────────────┴─────────────┘

Example (simplified 16-bit):
  Bits 15-12: Opcode (4 bits → 16 possible operations)
  Bits 11-8:  Destination register (4 bits → 16 registers)
  Bits 7-4:   Source register 1 (4 bits)
  Bits 3-0:   Source register 2 or immediate value (4 bits)

Real x86-64 (variable length, 1-15 bytes):
  [Legacy prefix] [REX prefix] [Opcode] [ModRM] [SIB] [Displacement] [Immediate]
  Each field is optional depending on instruction
```

### x86 Instruction Encoding Examples

```
NOP:         0x90                    (1 byte)
PUSH EAX:    0x50                    (1 byte)
POP EAX:     0x58                    (1 byte)
RET:         0xC3                    (1 byte)  ← Key for ROP!
INC EAX:     0xFF 0xC0               (2 bytes)
ADD EAX,1:   0x83 0xC0 0x01          (3 bytes)
MOV EAX,0x41414141: 0xB8 0x41 0x41 0x41 0x41  (5 bytes)
CALL addr:   0xE8 [4-byte offset]    (5 bytes)
JMP addr:    0xE9 [4-byte offset]    (5 bytes)
JZ  target:  0x74 [1-byte offset]    (2 bytes short form)

Shellcode relevance:
  Hand-crafting shellcode = writing these raw bytes
  Disassemblers (Ghidra, IDA, objdump) convert bytes back to mnemonics
```

### Operand Types

| Type                           | Description                                    | Example                                      |
| ------------------------------ | ---------------------------------------------- | -------------------------------------------- |
| **Register**                   | Operand is a CPU register                      | `ADD EAX, EBX` (both are registers)          |
| **Immediate**                  | Operand is a constant value in the instruction | `ADD EAX, 5` (5 is in the instruction bytes) |
| **Direct**                     | Operand is a memory address                    | `MOV EAX, [0x12345678]`                      |
| **Indirect/Register Indirect** | Register contains the memory address           | `MOV EAX, [EBX]`                             |
| **Indexed**                    | Base address + index register                  | `MOV EAX, [EBX + ECX*4]`                     |
| **Base + Offset**              | Register + constant offset                     | `MOV EAX, [EBP - 8]`                         |

---

## 7. Instruction Set Architecture (ISA) — Real World

### CISC vs RISC

| Feature          | CISC (x86)                                                      | RISC (ARM, RISC-V)                                 |
| ---------------- | --------------------------------------------------------------- | -------------------------------------------------- |
| Full form        | Complex Instruction Set Computer                                | Reduced Instruction Set Computer                   |
| Instructions     | Many, complex, variable length                                  | Few, simple, fixed length                          |
| Instruction size | 1-15 bytes                                                      | Fixed 4 bytes                                      |
| Memory access    | Many instructions can access memory                             | Only LOAD/STORE access memory                      |
| Examples         | x86, x86-64 (Intel/AMD)                                         | ARM, ARM64, RISC-V, MIPS                           |
| Used in          | Desktop, laptop, server                                         | Mobile, embedded, Apple M-series                   |
| Forensic notes   | Complex to disassemble, variable-length makes ROP more powerful | Simpler to disassemble, ROP gadgets harder to find |

### x86-64 Instruction Categories (Practical)

```
DATA TRANSFER:
  MOV, MOVSX, MOVZX, PUSH, POP, XCHG, LEA, IN, OUT
  MOVS, LODS, STOS (string operations)

ARITHMETIC:
  ADD, ADC, SUB, SBB, MUL, IMUL, DIV, IDIV
  INC, DEC, NEG, CMP

LOGICAL:
  AND, OR, XOR, NOT, TEST

SHIFT/ROTATE:
  SHL/SAL, SHR, SAR, ROL, ROR, RCL, RCR

CONTROL:
  JMP, Jcc (all conditional jumps), CALL, RET
  LOOP, LOOPE, LOOPNE, NOP, HLT, INT, IRET

SYSTEM:
  INT (software interrupt — syscall mechanism)
  SYSCALL/SYSRET (64-bit syscall)
  IN, OUT (hardware port I/O — privileged)
  CLI, STI (clear/set interrupt flag — privileged)
  HLT (halt — privileged)
```

---

## 8. Cybersecurity: Instructions as Attack Surface

### How Each Instruction Category Creates Vulnerabilities

```
DATA TRANSFER VULNERABILITIES:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  MOV from bad address:    → Segfault, info leak (Meltdown reads kernel via LOAD!)
  MOV to wrong address:    → Memory corruption
  PUSH without POP:        → Stack imbalance → crash
  POP to RIP:              → Control flow hijack (RET in ROP chains)
  IN from hardware:        → Hardware state leakage
  OUT to hardware:         → Unauthorized hardware control

DATA MANIPULATION VULNERABILITIES:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ADD/SUB overflow:         → Integer overflow → wrong allocation size → overflow
  DIV by zero:              → Exception / crash → DoS
  XOR key leak:             → If key is weak, XOR crypto broken by frequency analysis
  Shift past bit width:     → Undefined behavior (implementation varies)
  CMP without type care:    → Signed vs unsigned comparison confusion

PROGRAM CONTROL VULNERABILITIES:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  JMP to attacker address:  → Arbitrary code execution (via GOT overwrite, etc.)
  CALL with bad target:     → Jump-to-libc / ROP attacks
  RET with bad saved addr:  → Stack buffer overflow exploitation
  Conditional jump flip:    → Authentication bypass (NOP out JZ → bypass check)
  INT n:                    → Software interrupts used by exploits
  SYSCALL with bad args:    → Kernel attack surface (bug in syscall handler)
```

### ROP (Return-Oriented Programming) — Program Control Attack

ROP chains **only use existing program control instructions** (specifically `RET`) to build arbitrary computation without injecting any new code.

```
PROBLEM: NX/DEP makes stack non-executable → can't run shellcode there
SOLUTION: Use RET to chain together existing code snippets

ROP Gadget = sequence of useful instructions followed by RET
Examples:
  pop rdi; ret      → Load value into RDI (first function argument)
  pop rsi; ret      → Load value into RSI (second argument)
  pop rdx; ret      → Load value into RDX (third argument)
  xor eax, eax; ret → Zero EAX (set return value to 0)
  syscall; ret      → Make a system call

ROP Chain to call system("/bin/sh"):
  Payload on stack (overwrites return address):
  ┌────────────────────────┐
  │ addr of "pop rdi; ret" │  ← overwrite saved RIP
  ├────────────────────────┤
  │ addr of "/bin/sh" str  │  ← value to pop into RDI
  ├────────────────────────┤
  │ addr of "ret" gadget   │  ← stack alignment
  ├────────────────────────┤
  │ addr of system()       │  ← call system() with RDI="/bin/sh"
  └────────────────────────┘

Execution:
  1. Vulnerable function returns → pops "addr of pop rdi; ret" into RIP
  2. CPU executes "pop rdi; ret"
     → RDI = addr of "/bin/sh" string
     → RET: pops "addr of ret gadget" into RIP
  3. CPU executes "ret" (stack alignment)
     → RET: pops "addr of system()" into RIP
  4. CPU executes system()
     → RDI = "/bin/sh"
     → system("/bin/sh") → shell!
```

### Spectre Attack — Program Control (Speculative Execution)

```
SPECTRE exploits speculative execution of BRANCH instructions:

Normal execution:
  if (x < array_size) {      // Branch check
      val = array[x];        // Only executes if check passes
  }

CPU optimization (speculative execution):
  CPU guesses the branch WILL be taken (likely = true historically)
  Speculatively executes: val = array[x]  BEFORE the check completes
  If guess wrong: discard speculative result

Attacker's trick:
  Train branch predictor: always predict branch as taken
  Then: call function with x = out_of_bounds_value
  CPU speculatively executes: val = array[x]  ← reads KERNEL MEMORY
  Check fails → result discarded from registers
  BUT: val was used to access ANOTHER array → CACHE IS LOADED!

  secret_byte = array1[x]         // x is out of bounds → reads kernel byte
  junk = array2[secret_byte * 512] // Cache line for this index gets loaded

  Attacker measures timing of array2 accesses → cache hit/miss reveals
  which index was accessed → reveals the kernel byte!

Instruction involved: Conditional branch (JCC) + speculative memory loads
This is a DATA TRANSFER (load) triggered speculatively by PROGRAM CONTROL (branch)
```

---

## 9. Reading Assembly — Skills for Security

### Recognizing Common Patterns

```asm
; PATTERN 1: Function Prologue (start of every function)
push rbp          ; save caller's base pointer
mov  rbp, rsp     ; set base pointer for this frame
sub  rsp, 0x40    ; make room for local variables (64 bytes)

; PATTERN 2: Function Epilogue (end of every function)
leave             ; = mov rsp, rbp; pop rbp
ret               ; ← TARGET FOR BUFFER OVERFLOW ATTACKS

; PATTERN 3: IF statement
cmp  eax, ebx     ; compare two values
jne  else_branch  ; if not equal, jump to else
; ... then body ...
jmp  end_if
else_branch:
; ... else body ...
end_if:

; PATTERN 4: NULL check (very common)
test eax, eax     ; AND eax with itself (sets ZF if eax == 0)
jz   null_error   ; jump if null

; PATTERN 5: Loop
xor  ecx, ecx     ; ECX = 0 (loop counter)
loop_top:
cmp  ecx, 10      ; compare i to 10
jge  loop_end     ; exit when i >= 10
inc  ecx          ; i++
jmp  loop_top
loop_end:

; PATTERN 6: Array access (potential overflow location!)
mov  eax, [rbp-4]              ; load index i
lea  rcx, [rbp-0x50]           ; load address of array
mov  edx, [rcx + rax*4]        ; access array[i] — NO BOUNDS CHECK!
                                ; ← RCX + RAX*4 could go out of bounds!

; PATTERN 7: Function call
mov  edi, first_argument       ; 1st arg in RDI
mov  esi, second_argument      ; 2nd arg in RSI
call function_name
; return value is in EAX/RAX
```

### Security-Critical Instructions to Flag During Code Review

```asm
; RED FLAGS in disassembly — check these carefully:
strcpy   ; No bounds checking → buffer overflow
gets     ; No bounds checking → buffer overflow (never use!)
sprintf  ; Can overflow if format string has %s with long input
memcpy   ; Check if size is validated before call
malloc   ; Check if returned pointer is NULL-checked before use
free     ; Check if same pointer freed twice → use-after-free
printf   ; Check if first arg is a variable → format string bug!
```

---

## 10. Shellcode — Instructions as Weapons

Shellcode is hand-crafted machine code (sequences of all three instruction types) that an attacker injects and executes via a memory corruption vulnerability.

### Simple /bin/sh Shellcode (x86-64 Linux)

```asm
; Goal: execute /bin/sh via execve syscall
; Constraints: no null bytes (string terminator would stop strcpy),
;              small size, position-independent

section .text
global _start
_start:
    ; DATA TRANSFER: set up syscall arguments
    xor  rdi, rdi          ; RDI = 0 (clear first)
    xor  rsi, rsi          ; RSI = 0
    xor  rdx, rdx          ; RDX = 0

    ; PROGRAM CONTROL: relative jump to push string
    jmp  get_shell_str     ; jump forward to get "/bin/sh" address

return_from_call:
    ; DATA TRANSFER: get address of "/bin/sh" from stack
    pop  rdi               ; POP address of "/bin/sh" string into RDI (1st arg)

    ; DATA MANIPULATION: prepare for execve syscall
    xor  eax, eax          ; Zero EAX
    mov  al, 59            ; EAX = 59 (execve syscall number)

    ; PROGRAM CONTROL: make syscall (kernel takes over)
    syscall                ; execve("/bin/sh", NULL, NULL)

    ; DATA MANIPULATION: exit if execve fails
    xor  eax, eax
    mov  al, 60            ; exit syscall number
    syscall

get_shell_str:
    ; PROGRAM CONTROL: CALL pushes return address (= address of string)
    call return_from_call   ; pushes address of next byte onto stack
    db "/bin/sh", 0         ; string immediately follows CALL instruction
```

**All three instruction types are used:**

- `XOR`, `MOV` → Data Manipulation
- `POP`, `MOV reg, [rsp]` → Data Transfer
- `JMP`, `CALL`, `SYSCALL` → Program Control

### Finding Shellcode in a Forensic Image

```bash
# YARA rule to detect common shellcode patterns:
cat > /tmp/shellcode.yar << 'EOF'
rule shellcode_detection {
    meta:
        description = "Detect common x86/x86-64 shellcode patterns"
    strings:
        $nop_sled    = { 90 90 90 90 90 90 90 90 90 90 }  // 10+ NOPs
        $execve_x64  = { 48 31 d2 48 31 f6 48 bf }         // common execve setup
        $push_pop    = { 6a 0b 58 99 52 }                   // x86 execve classic
        $xor_zero    = { 31 c0 31 db }                      // XOR EAX,EAX; XOR EBX,EBX
        $syscall     = { 0f 05 }                             // SYSCALL instruction
        $int80       = { cd 80 }                             // INT 0x80 (x86 syscall)
    condition:
        any of them
}
EOF

yara /tmp/shellcode.yar /evidence/case001.img
# Flags memory regions or files containing these patterns

# OR search with strings + grep:
strings -a /evidence/case001.img | grep -c "AAAA"  # Look for padding
xxd /evidence/case001.img | grep "90 90 90 90"     # NOP sleds
```

---

## 11. Practical Labs

### Lab 1: See All Three Instruction Types in Action with GDB

```bash
# Create a simple C program that uses all instruction types:
cat > /tmp/all_instructions.c << 'EOF'
#include <stdio.h>

int add(int a, int b) {
    return a + b;              // Arithmetic (data manipulation)
}

int check_positive(int x) {
    if (x > 0) {               // Program control (conditional branch)
        return 1;
    }
    return 0;
}

int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    int i;
    int sum = 0;

    for (i = 0; i < 5; i++) {  // Program control (loop)
        sum = add(sum, arr[i]); // Data transfer + program control (call)
    }

    int flag = 1;
    flag = flag & 0x01;        // Logical AND (data manipulation)
    flag = flag << 2;          // Shift left (data manipulation)

    printf("Sum: %d\n", sum);  // Data transfer (push args, call)
    return 0;
}
EOF

gcc -g -o /tmp/all_instr /tmp/all_instructions.c -fno-stack-protector

# ANALYZE WITH GDB:
gdb /tmp/all_instr
```

```gdb
(gdb) set disassembly-flavor intel   # Intel syntax (more readable)
(gdb) disassemble main               # See all instructions in main
(gdb) disassemble add                # See add function
(gdb) disassemble check_positive     # See conditional branch pattern

# Run and step through instruction by instruction:
(gdb) break main
(gdb) run
(gdb) ni                    # Next instruction
(gdb) info registers        # See all registers after each instruction
(gdb) display $eax          # Auto-display EAX after each step
(gdb) display $eflags       # Auto-display FLAGS register

# Watch the FLAGS change after CMP:
(gdb) break check_positive
(gdb) continue
(gdb) call check_positive(5)
(gdb) ni                    # Execute CMP instruction
(gdb) info registers eflags # See which flags changed!
```

### Lab 2: Identify Instruction Types in Disassembly

```bash
# Disassemble a real binary and categorize instructions:
objdump -d -M intel /bin/ls | head -200 > /tmp/ls_disasm.txt

# Manually categorize each instruction you see:
# DATA TRANSFER: mov, push, pop, lea, xchg
# DATA MANIPULATION: add, sub, xor, and, or, shl, shr, cmp, test, inc, dec
# PROGRAM CONTROL: jmp, je, jne, jg, jl, call, ret, nop

# Count instruction types:
grep -E "^\s+[0-9a-f]+:\s+[0-9a-f ]+" /tmp/ls_disasm.txt | \
    grep -oP "(mov|push|pop|lea|xchg|add|sub|xor|and|or|shl|shr|cmp|test|inc|dec|jmp|j[a-z]+|call|ret|nop)" | \
    sort | uniq -c | sort -rn | head -20

# Which instruction appears most? (usually: MOV by far!)
```

### Lab 3: Find RET Gadgets for ROP (Educational)

```bash
# Install ROPgadget:
pip3 install ROPgadget

# Find RET gadgets in a binary:
ROPgadget --binary /bin/ls --rop 2>/dev/null | head -30

# Find specific gadgets needed for common exploits:
ROPgadget --binary /lib/x86_64-linux-gnu/libc.so.6 --rop 2>/dev/null | grep "pop rdi ; ret"
ROPgadget --binary /lib/x86_64-linux-gnu/libc.so.6 --rop 2>/dev/null | grep "pop rsi ; ret"
ROPgadget --binary /lib/x86_64-linux-gnu/libc.so.6 --rop 2>/dev/null | grep "xor eax, eax ; ret"

# These are the DATA TRANSFER and DATA MANIPULATION instructions
# that ROP chains abuse via PROGRAM CONTROL (RET)!

# Also use pwntools to find gadgets:
python3 << 'EOF'
from pwn import *
elf = ELF('/bin/ls', checksec=False)
rop = ROP(elf)
print("pop rdi gadget:", hex(rop.find_gadget(['pop rdi', 'ret'])[0]))
EOF
```

### Lab 4: Patch a Binary — NOP Out a Check (Cracking Exercise)

```bash
# Create a simple "license check" program:
cat > /tmp/license.c << 'EOF'
#include <stdio.h>
#include <string.h>

int check_license(char *input) {
    // Fake license check:
    if (strcmp(input, "VALID-KEY-12345") == 0) {
        return 1;  // valid
    }
    return 0;      // invalid
}

int main() {
    char key[50];
    printf("Enter license key: ");
    fgets(key, 49, stdin);
    key[strcspn(key, "\n")] = 0;  // remove newline

    if (check_license(key)) {
        printf("License VALID! Welcome!\n");
    } else {
        printf("License INVALID. Goodbye.\n");
    }
    return 0;
}
EOF

gcc -o /tmp/license /tmp/license.c

# Test normal behavior:
echo "WRONG-KEY" | /tmp/license       # Invalid
echo "VALID-KEY-12345" | /tmp/license  # Valid

# NOW: Disassemble and find the conditional jump after check_license:
objdump -d -M intel /tmp/license | grep -A 30 "<main>"
# Look for: test eax, eax   (check if return value is 0)
#           je  XXXXXXXX    (jump if zero = jump if invalid)

# Find the offset of the JE instruction:
objdump -d -M intel /tmp/license | grep -B2 "License"
# Example output:
#   40124a: 85 c0         test   eax,eax
#   40124c: 74 XX         je     40126X   ← this is the conditional jump!

# Patch JE (0x74) to JMP (0xEB) — make it ALWAYS jump to valid path:
# OR patch JE (0x74) to NOP NOP (0x90 0x90) — skip the conditional entirely

# Using Python to patch:
python3 << 'EOF'
import shutil
shutil.copy('/tmp/license', '/tmp/license_patched')
with open('/tmp/license_patched', 'r+b') as f:
    data = f.read()
    # Find the test+je pattern:
    pattern = b'\x85\xc0\x74'  # test eax,eax; je
    offset = data.find(pattern)
    if offset >= 0:
        print(f"Found pattern at offset: {hex(offset)}")
        f.seek(offset + 2)  # skip 'test eax,eax', point to JE
        f.write(b'\xeb')    # Replace JE with JMP (always jump to success!)
        print("Patched!")
EOF

chmod +x /tmp/license_patched
echo "WRONG-KEY" | /tmp/license_patched   # Now shows "License VALID!"!

# This demonstrates: changing ONE program control instruction (JE→JMP)
# completely bypasses authentication
```

### Lab 5: Analyze Malware Instructions with Ghidra

```bash
# Download Ghidra from: https://ghidra-sre.org/
# (Free, from NSA, industry-standard decompiler)

# For practice, analyze a CRACKME (legal reverse engineering challenge):
# Download from: crackmes.one (free account)

# In Ghidra:
# 1. File → New Project → Import binary
# 2. Double-click file → analyze (auto-analysis)
# 3. Window → Decompiler (shows C-like code from assembly)
# 4. Functions panel → find "main" or "check_password"
# 5. In decompiler view, find:
#    - Data transfer: assignments (x = y)
#    - Data manipulation: operations (x + y, x & y, x ^ y)
#    - Program control: if/while/for/function calls

# What to look for:
# - strcmp() calls → find the expected password
# - CRC/hash checks → need to reverse the hash
# - XOR decoding loops → decode the payload
# - Anti-debug tricks → IsDebuggerPresent(), timing checks
```

---

## 12. Quick Reference — Instruction Cheat Sheet

### All Three Categories at a Glance

```
CATEGORY 1: DATA TRANSFER
━━━━━━━━━━━━━━━━━━━━━━━━
MOV  dst, src    Move data between registers or memory
LEA  dst, addr   Load effective address (pointer arithmetic)
PUSH reg         Save register to stack (RSP -= 8; [RSP] = reg)
POP  reg         Restore register from stack (reg = [RSP]; RSP += 8)
XCHG reg1, reg2  Swap values of two registers
IN   reg, port   Read from hardware I/O port (privileged)
OUT  port, reg   Write to hardware I/O port (privileged)

CATEGORY 2: DATA MANIPULATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Arithmetic:
ADD  dst, src    dst = dst + src
SUB  dst, src    dst = dst - src
MUL  src         EDX:EAX = EAX × src (unsigned)
DIV  src         EAX = EDX:EAX / src (unsigned)
INC  dst         dst = dst + 1
DEC  dst         dst = dst - 1
NEG  dst         dst = -dst
CMP  a, b        Compute a - b, set FLAGS only (no result stored)

Logical:
AND  dst, src    dst = dst AND src (bit masking)
OR   dst, src    dst = dst OR src (bit setting)
XOR  dst, src    dst = dst XOR src (toggling, zeroing, encrypting)
NOT  dst         dst = NOT dst (flip all bits)
TEST a, b        Compute a AND b, set FLAGS only (no result stored)

Shift/Rotate:
SHL  dst, n      Shift left n bits (= multiply by 2^n)
SHR  dst, n      Shift right n bits, fill with 0 (= unsigned divide by 2^n)
SAR  dst, n      Shift right n bits, fill with sign bit (= signed divide)
ROL  dst, n      Rotate left n bits (circular, no bits lost)
ROR  dst, n      Rotate right n bits (circular, no bits lost)

CATEGORY 3: PROGRAM CONTROL
━━━━━━━━━━━━━━━━━━━━━━━━━━
JMP  target      Unconditional jump to target address
JZ   target      Jump if Zero Flag set (ZF=1, result was 0 or equal)
JNZ  target      Jump if Zero Flag clear (ZF=0, result non-zero)
JE   target      Same as JZ (after CMP: jump if equal)
JNE  target      Same as JNZ (after CMP: jump if not equal)
JG   target      Jump if Greater (signed: ZF=0 and SF=OF)
JL   target      Jump if Less (signed: SF≠OF)
JA   target      Jump if Above (unsigned: CF=0 and ZF=0)
JB   target      Jump if Below (unsigned: CF=1)
CALL target      Push next_RIP; JMP target (call function)
RET              Pop RIP from stack (return from function)
LOOP target      DEC CX; if CX≠0 JMP target
NOP              No operation (0x90 — used in NOP sleds)
HLT              Halt CPU until interrupt
SYSCALL          Transfer to kernel (64-bit Linux system calls)
INT  n           Software interrupt (INT 0x80 = old Linux syscall)
```

### Instruction → Security Mapping

```
Instruction     Security Relevance
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RET             #1 target — buffer overflow overwrites saved address
CALL            #2 target — GOT/PLT hijacking redirects calls
JE/JNZ          Auth bypass — NOP these out to skip checks
XOR             Malware obfuscation, crypto, zeroing registers
SHL/SHR         Hash functions, bitmasking, fast math
NOP (0x90)      NOP sleds in shellcode, binary patching
MOV [ptr], val  Use-after-free, heap overflow exploitation
ADD/MUL         Integer overflow → wrong buffer size
DIV             Division by zero → crash → DoS
SYSCALL/INT 80  System call interface — kernel attack surface
PUSH/POP        Stack manipulation — stack pivoting in ROP
IN/OUT          Hardware access — only achievable post-privesc
```

---

_Computer Organization & Architecture — Types of Instructions_
_Cybersecurity Perspective | Course Notes Series_
_Connection to previous notes: Registers (where operands live) → Instructions (what operates on them)_
_Next topic: Instruction fetch-decode-execute cycle, ALU internals, common bus_
