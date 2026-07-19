# Data Transfer Instructions — Deep Dive

### Computer Organization & Architecture | Cybersecurity Student Notes

> **Previous:** Types of Instructions (Data Transfer, Manipulation, Program Control overview)
> **This note:** Data Transfer Instructions in full detail — MOVE, LOAD, STORE, EXCHANGE, INPUT, OUTPUT, PUSH, POP
> **Security thread:** Every memory corruption exploit, information disclosure, and privilege escalation ultimately manipulates data transfer instructions. Understanding exactly how data moves between registers, memory, and I/O is the foundation of exploit development and forensic analysis.

---

## Table of Contents

1. [Where Data Lives — The Three Locations](#1-where-data-lives--the-three-locations)
2. [The Data Transfer Map](#2-the-data-transfer-map)
3. [MOVE Instruction](#3-move-instruction)
4. [LOAD and STORE Instructions](#4-load-and-store-instructions)
5. [EXCHANGE Instruction](#5-exchange-instruction)
6. [INPUT and OUTPUT Instructions](#6-input-and-output-instructions)
7. [PUSH and POP Instructions](#7-push-and-pop-instructions)
8. [SET and CLEAR Instructions](#8-set-and-clear-instructions)
9. [Addressing Modes — How Operands Are Specified](#9-addressing-modes--how-operands-are-specified)
10. [Zero, One, Two, Three Address Instructions](#10-zero-one-two-three-address-instructions)
11. [Real x86-64 Data Transfer Instructions](#11-real-x86-64-data-transfer-instructions)
12. [Cybersecurity Attacks via Data Transfer](#12-cybersecurity-attacks-via-data-transfer)
13. [Practical Labs](#13-practical-labs)
14. [Quick Reference](#14-quick-reference)

---

## 1. Where Data Lives — The Three Locations

Before you can understand data transfer, you need to know **where data can exist** in a computer. There are exactly three places:

```
┌─────────────────────────────────────────────────────────────────┐
│                  THE THREE DATA LOCATIONS                       │
│                                                                 │
│  1. REGISTERS                2. MEMORY (RAM)                   │
│  ┌──────────────────┐        ┌────────────────────────┐        │
│  │ R0 │ 0x00000000  │        │ Addr 0x1000: 0xFF      │        │
│  │ R1 │ 0x41414141  │        │ Addr 0x1001: 0x7F      │        │
│  │ R2 │ 0x0000001A  │        │ Addr 0x1002: 0x00      │        │
│  │ PC │ 0x00401126  │        │ ...                    │        │
│  │ SP │ 0x7FFFF5B0  │        │ Addr 0xFFFF: 0xAB      │        │
│  └──────────────────┘        └────────────────────────┘        │
│  • Fastest (on CPU chip)     • Slower (off-chip)               │
│  • Limited count (16-32)     • Huge (GBs)                      │
│  • Named (EAX, EBX...)       • Addressed by number             │
│  • No persistence            • Persists (until power off)      │
│                                                                 │
│  3. I/O DEVICES (Peripherals)                                   │
│  ┌─────────────────────────────────────────────────────┐       │
│  │ Keyboard  │ Mouse  │ Monitor │ Printer │ Network   │       │
│  │ port 0x60 │        │ GPU mem │ buffer  │ card regs │       │
│  └─────────────────────────────────────────────────────┘       │
│  • Accessed via I/O ports (IN/OUT) or memory-mapped I/O        │
│  • Devices have their OWN internal registers and buffers       │
│  • Require special instructions (IN/OUT) or MMIO               │
└─────────────────────────────────────────────────────────────────┘
```

### I/O Devices Have Internal Memory Too

A printer, for example:

- Has an **input buffer** (receives data to print)
- Has **control registers** (print speed, resolution, paper size)
- Has a **status register** (busy/ready/error)

When you print a large document, the OS writes to the printer's buffer — it's a data transfer to the I/O device's internal storage.

> **Security note:** Device registers and buffers are attack surfaces too. Malicious USB devices can expose fake registers. BadUSB attacks exploit the I/O interface between host and device.

---

## 2. The Data Transfer Map

All data transfer instructions move data along these paths:

```
                    ┌─────────────────────────────────────┐
                    │           CPU REGISTERS              │
                    │  R0, R1, R2... ACC, PC, SP, IR...   │
                    └─────────────────────────────────────┘
                          ▲  │         ▲  │
              LOAD        │  │ STORE   │  │  MOVE (register to register)
                          │  ▼         │  ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   I/O DEVICES    │     │   MAIN MEMORY    │     │   I/O DEVICES    │
│   (INPUT side)   │     │    (RAM)         │     │  (OUTPUT side)   │
│  Keyboard, mouse │     │  Instructions +  │     │  Monitor,        │
│  scanner, etc.   │     │  Data stored     │     │  printer, etc.   │
└──────────────────┘     └──────────────────┘     └──────────────────┘
          │                       ▲                         ▲
          └── IN (input) ─────────┘                         │
                                  └──── OUT (output) ───────┘

PUSH / POP: Special case — register ↔ memory (stack region)
EXCHANGE:   Special case — register ↔ register (bidirectional swap)
```

---

## 3. MOVE Instruction

### What It Does

Copies data from a **source** location to a **destination** location. The source is unchanged. The destination receives the value.

```
MOV destination, source
     (where to put it)  (where it comes from)

After MOV R1, R2:
  R1 = value that was in R2
  R2 = unchanged (still has same value)
```

> **Common confusion:** MOVE is really COPY — the source is not emptied. Think of it as "read from source, write to destination" not "pick up and place."

### MOVE Variations by Addressing Mode

The same MOVE operation can be written many different ways depending on **where the source data is**:

```
┌─────────────────────────────────────────────────────────────────┐
│  MOV INSTRUCTION — 7+ VARIATIONS                                │
├──────────────────────┬──────────────────────────────────────────┤
│ MOV R1, R2           │ Register ← Register                     │
│                      │ R1 = R2  (register-to-register)         │
├──────────────────────┼──────────────────────────────────────────┤
│ MOV R1, 500          │ Register ← Immediate value              │
│                      │ R1 = 500  (literal constant)            │
├──────────────────────┼──────────────────────────────────────────┤
│ MOV R1, X            │ Register ← Memory[X]                   │
│                      │ R1 = value stored at memory address X   │
├──────────────────────┼──────────────────────────────────────────┤
│ MOV X, R1            │ Memory[X] ← Register                   │
│                      │ value at address X = R1                 │
├──────────────────────┼──────────────────────────────────────────┤
│ MOV R1, (R2)         │ Register ← Memory[R2]                  │
│                      │ R2 holds the address; follow the pointer│
├──────────────────────┼──────────────────────────────────────────┤
│ MOV R1, (R2 + offset)│ Register ← Memory[R2 + offset]         │
│                      │ Base + offset (struct field access)     │
├──────────────────────┼──────────────────────────────────────────┤
│ MOV R1, (R2 + R3*n)  │ Register ← Memory[R2 + R3*n]          │
│                      │ Indexed: array[index] access            │
└──────────────────────┴──────────────────────────────────────────┘
```

### MOVE in Real x86 Assembly

```asm
; Register to register:
mov eax, ebx          ; EAX = EBX

; Immediate to register:
mov eax, 42           ; EAX = 42
mov eax, 0xDEADBEEF   ; EAX = 0xDEADBEEF

; Memory to register (direct address):
mov eax, [0x08048000] ; EAX = value at memory address 0x08048000

; Register to memory:
mov [0x08049000], eax ; Write EAX to memory address 0x08049000

; Register indirect (pointer dereference):
mov eax, [ebx]        ; EAX = memory[EBX]  ← C equivalent: eax = *ebx

; Base + displacement (struct field):
mov eax, [ebp - 4]    ; Local variable at EBP-4 (stack frame)
mov eax, [ebx + 8]    ; Struct field at offset 8 from EBX

; Indexed (array element):
mov eax, [ebx + ecx*4] ; array[index] where ECX = index, 4 = element size
```

### Security Relevance of MOV

**MOV is the most common x86 instruction** (often 30-40% of all instructions in a binary). Understanding it is non-negotiable for security work.

**Information Disclosure via MOV:**

```asm
; Password comparison — attacker with debugger can read password:
mov eax, [user_input]     ; load what user typed
mov ebx, [stored_pass]    ; load expected password  ← breakpoint here!
cmp eax, ebx              ; compare
; At the breakpoint, EBX contains the plaintext password!
```

**Out-of-Bounds Read (MOV as exploit mechanism):**

```c
// Vulnerable code:
int array[10] = {1,2,3,4,5,6,7,8,9,10};
int index = user_controlled_value;
int value = array[index];    // Compiled to: MOV EAX, [array_base + index*4]

// If index = 1000:
// MOV EAX, [array_base + 4000]
// Reads memory 4000 bytes past the array!
// May reveal stack data, heap data, or cause segfault (DoS)
```

**Meltdown — MOV as CPU-Level Exploit:**

```
Meltdown abuses speculative MOV:

Normally:      MOV EAX, [kernel_address]  → Access Denied (user mode can't read kernel)
With Meltdown: CPU speculatively executes MOV before permission check completes
               Kernel byte ends up in cache (even though register value discarded)
               Attacker measures cache timing → recovers kernel byte!

The MOV instruction itself is the exploit mechanism.
```

---

## 4. LOAD and STORE Instructions

### LOAD (LD)

```
LOAD = Transfer data FROM MEMORY TO REGISTER

Classic use: load data from RAM into Accumulator before ALU operation

Syntax variations:
  LD  ACC, #500     ; Load immediate 500 into Accumulator
  LD  R1, R2        ; Load R2 value into R1 (register source)
  LD  R1, X         ; Load value at memory address X into R1
  LDA X             ; Load Accumulator from address X (classic format)

In x86: MOV handles this role
  mov eax, [address]   ; equivalent to LOAD ACC, address
```

### STORE (STA / ST)

```
STORE = Transfer data FROM REGISTER TO MEMORY
(Opposite of LOAD)

Classic use: after ALU computation, store result from Accumulator to RAM

Syntax variations:
  STA X             ; Store Accumulator at memory address X
  ST  R1, X         ; Store R1 value at memory address X

In x86: MOV handles this role
  mov [address], eax   ; equivalent to STORE ACC, address
```

### LOAD/STORE Cycle — The Basic Compute Loop

```
Every computation follows this pattern:
  1. LOAD operands from memory into registers
  2. ALU operates on registers
  3. STORE result from register back to memory

Example: C = A + B   (all variables in memory)

  LOAD  ACC, A      ; ACC ← memory[A]
  ADD   ACC, B      ; ACC ← ACC + memory[B]
  STORE ACC, C      ; memory[C] ← ACC

This is why registers exist: keep data close to ALU during computation.
Without registers, every ADD would need to read/write memory (100x slower).
```

### Security: LOAD/STORE and Memory Safety

**Stack-based buffer overflow — exploiting STORE:**

```c
void vulnerable(char *input) {
    char buffer[64];
    strcpy(buffer, input);  // STORE loop: copies bytes to buffer[]
                            // No bounds check → writes past buffer[64]
                            // Overwrites: saved EBP, saved return address
}
// Attacker crafts input[80] = "AAAA...AAAA" + [attacker_address]
// strcpy stores attacker_address into the saved return address slot
// When function returns: LOAD (RET instruction) loads that into RIP
// → Arbitrary code execution
```

**LOAD from NULL pointer:**

```c
// Common crash / DoS vector:
int *ptr = NULL;
int value = *ptr;   // MOV EAX, [0x00000000] → SEGFAULT
// Attacker who can control what ptr points to can:
// → Crash the program (DoS)
// → On old Windows/Linux: map page at NULL → RIP redirected there (privilege escalation)
```

**Use-After-Free — LOAD from freed memory:**

```c
char *buf = malloc(64);
free(buf);
// ... allocator may give this memory to another object ...
int x = buf[0];   // LOAD from freed memory
// If attacker can allocate something at the same address:
// LOAD returns attacker-controlled data → type confusion attack
```

---

## 5. EXCHANGE Instruction

### What It Does

Simultaneously swaps the values of two locations. This is **atomic** — both the read and write happen as one operation with no intermediate state visible to other processes.

```
XCHG R1, R2:
  Before: R1 = 10, R2 = 20
  After:  R1 = 20, R2 = 10

  [NOT two MOVs — truly simultaneous swap]
  [Equivalent to: TEMP=R1; R1=R2; R2=TEMP  but in ONE instruction]
```

### Why XCHG Matters — Atomic Operations in Security

```
The key property: XCHG is ATOMIC (cannot be interrupted mid-operation)

Without atomicity (two MOV approach):
  Thread 1: MOV TEMP, R1    ← interrupted here by Thread 2!
  Thread 2: reads R1 (gets original value)
  Thread 1: MOV R1, R2
  Thread 1: MOV R2, TEMP
  → RACE CONDITION — Thread 2 sees inconsistent state

With XCHG (atomic):
  Thread 1: XCHG R1, R2    ← completes entirely before any interrupt
  Thread 2: reads R1 (gets completely swapped value)
  → CONSISTENT — no race condition
```

**Mutex implementation using XCHG:**

```asm
; Spinlock using XCHG (atomic test-and-set):
try_acquire_lock:
    mov  eax, 1          ; 1 = "I want the lock"
    xchg eax, [lock]     ; Atomically: swap my 1 with lock value
                          ; After: EAX = old lock value, lock = 1
    test eax, eax        ; Was lock 0 (free) or 1 (taken)?
    jnz  try_acquire_lock ; If was 1 (taken): spin and try again
    ; Critical section — we have the lock
    ...
release_lock:
    mov  [lock], 0       ; Release: set lock back to 0
```

**TOCTOU (Time-of-Check-Time-of-Use) Race Condition:**

```
TOCTOU is when XCHG is NOT used but should be:

Vulnerable pattern:
  CHECK: if (file_exists(path)) {   ← check at time T1
    USE:   open(path)               ← use at time T2
  }

Attacker between T1 and T2:
  Replaces path with symlink to /etc/shadow

At T2: open(path) → opens /etc/shadow!
→ This is a data transfer (LOAD from filesystem) that was not atomic

Fix: use atomic operations — open() with O_EXCL flag, or
     use file descriptor instead of path after initial open
```

---

## 6. INPUT and OUTPUT Instructions

### INPUT (IN)

```
INPUT = Transfer data FROM I/O DEVICE TO REGISTER/MEMORY

Syntax:
  IN  AL, port_number   ; Read one byte from I/O port
  IN  AX, port_number   ; Read two bytes (word) from I/O port
  IN  EAX, DX           ; Read four bytes from port number in DX

Examples:
  IN  AL, 0x60          ; Read keyboard controller (what key was pressed)
  IN  AL, 0x64          ; Read keyboard status port
  IN  AL, 0x61          ; Read speaker control port

NOTE: In x86, IN is a PRIVILEGED instruction (Ring 0 only)
      User-space programs cannot directly read I/O ports
      Must use kernel drivers for hardware access
```

### OUTPUT (OUT)

```
OUTPUT = Transfer data FROM REGISTER TO I/O DEVICE

Syntax:
  OUT port_number, AL   ; Write one byte to I/O port
  OUT port_number, AX   ; Write word to I/O port
  OUT DX, EAX           ; Write to port number in DX

Examples:
  OUT 0x60, AL          ; Write to keyboard controller
  OUT 0x43, AL          ; Write to PIT (Programmable Interval Timer)
  OUT 0x20, AL          ; Write to PIC (Programmable Interrupt Controller)
  OUT 0x21, AL          ; Write to PIC mask register (enable/disable IRQs)
```

### Memory-Mapped I/O (Alternative to IN/OUT)

Most modern systems use **memory-mapped I/O** instead of port I/O:

```
Port I/O (IN/OUT):
  Device registers are in separate I/O address space
  Access via IN/OUT instructions (privileged)
  Example: x86 legacy devices

Memory-Mapped I/O (MMIO):
  Device registers appear at specific memory addresses
  Access via regular MOV instructions
  Example: GPU framebuffer, network card registers, all modern devices

  MOV [0xFD000000], 0xFF0000  ; Write red color to GPU register
  MOV EAX, [0xBF200034]       ; Read status register of a device

Security of MMIO:
  The OS maps device registers into kernel virtual address space
  Unprivileged code cannot access these addresses (page permission: kernel-only)
  If a driver exposes an IOCTL that passes user-controlled values to MMIO:
  → Direct memory access to hardware with attacker-controlled data
  → Potential for RCE at kernel level (CVE examples: numerous GPU driver bugs)
```

### Security Relevance of I/O Instructions

**Hardware Keylogger at Assembly Level:**

```asm
; Kernel-level keylogger — polls keyboard controller:
keylog_loop:
    in   al, 0x64       ; Read keyboard STATUS port
    test al, 0x01       ; Check bit 0: is output buffer full?
    jz   keylog_loop    ; Not ready: keep polling

    in   al, 0x60       ; Read the SCANCODE (which key was pressed)
    call record_key     ; Store it (the stolen keystroke)
    jmp  keylog_loop    ; Continue
```

**BadUSB / Rogue Device via I/O:**

```
Normal USB mouse:
  OS: IN from USB controller → reads mouse position data

BadUSB (malicious device):
  Device: sends HID (Human Interface Device) packets claiming to be a keyboard
  OS: IN from USB controller → receives fake "keystrokes" (arbitrary commands!)
  OS executes commands as if typed by user

The IN instruction is the same — the attack is at the device protocol level.
Defense: whitelist allowed HID devices (USBGuard on Linux)
```

**I/O Port Attack after Kernel Exploit:**

```
After gaining Ring 0 via kernel exploit:
  → Can use OUT to directly control hardware
  → OUT 0x21, 0x00   ; Unmask ALL hardware interrupts (disable security)
  → OUT 0x70, 0x70   ; Access CMOS/BIOS memory
  → OUT 0x80, data   ; Write to POST diagnostic port
  → Access PCIe configuration space → DMA attacks
```

---

## 7. PUSH and POP Instructions

### The Stack Concept

```
Stack = Memory used in LIFO (Last In, First Out) order
        Only access the TOP of the stack

Physical implementation:
  • Part of RAM set aside as stack
  • SP (Stack Pointer) register tracks the TOP address
  • In x86: stack GROWS DOWNWARD (toward lower addresses)

Stack visualization:
  High address ┌────────────────┐
               │ ... old data   │
               ├────────────────┤
     RSP ───▶  │ [TOP OF STACK] │  ← current top
               │                │  ← free (unused)
               │                │
  Low address  └────────────────┘
```

### PUSH Instruction

```
PUSH reg:
  1. SP = SP - (word size)    ; Move SP down (make room)
  2. Memory[SP] = reg          ; Write value to new top

Example: PUSH EAX  (EAX = 0x41414141, word size = 4 bytes)
  Before: RSP = 0x7FFFF600
          Memory[0x7FFFF600] = ??? (old junk)

  Step 1: RSP = 0x7FFFF600 - 4 = 0x7FFFF5FC
  Step 2: Memory[0x7FFFF5FC] = 0x41414141

  After:  RSP = 0x7FFFF5FC
          Memory[0x7FFFF5FC] = 0x41414141  ← new stack top
```

### POP Instruction

```
POP reg:
  1. reg = Memory[SP]         ; Read value from top of stack
  2. SP = SP + (word size)    ; Move SP up (release space)

Example: POP EBX  (stack top = 0x41414141)
  Before: RSP = 0x7FFFF5FC
          Memory[0x7FFFF5FC] = 0x41414141

  Step 1: EBX = 0x41414141
  Step 2: RSP = 0x7FFFF5FC + 4 = 0x7FFFF600

  After:  EBX = 0x41414141
          RSP = 0x7FFFF600
          (old value still in memory but SP moved past it)
```

### What Gets Pushed to the Stack

```
Four things automatically use PUSH/POP:

1. FUNCTION ARGUMENTS (in older calling conventions):
   PUSH arg2
   PUSH arg1
   CALL function
   → Inside function: read args via [EBP+8], [EBP+12]

2. RETURN ADDRESS (by CALL instruction):
   CALL does: PUSH next_instruction_address; JMP function
   → This is the address buffer overflows corrupt!

3. SAVED REGISTERS:
   Function prologue saves registers it will use:
   PUSH EBP
   PUSH EBX
   → Restored at function end with POP

4. LOCAL VARIABLES:
   SUB ESP, 64    ; Make 64 bytes of stack space for locals
   → Accessed as [EBP-4], [EBP-8], etc.

Complete stack frame during function call:
  ┌──────────────────────────────────┐ High address
  │  arg2  (from caller)             │ EBP + 12
  │  arg1  (from caller)             │ EBP + 8
  │  Return Address  ← CRITICAL!     │ EBP + 4
  │  Saved EBP                       │ EBP + 0
  │  local var 1    (buffer[0..63])  │ EBP - 4
  │  local var 2                     │ EBP - 8
  │       ...                        │
  │  local var N                     │ EBP - N*4  ← RSP (stack top)
  └──────────────────────────────────┘ Low address
```

### PUSH/POP in Exploit Development — Critical Detail

```
THE BUFFER OVERFLOW → STACK → RET CONNECTION:

1. Buffer overflow writes past local variables into Return Address
2. Corrupted Return Address sits on stack (data that was PUSHed by CALL)
3. Function epilogue: LEAVE (restore EBP), then RET
4. RET = POP RIP  (pops the corrupted return address into RIP)
5. CPU now executes at attacker's chosen address

This is why EVERY stack overflow targets:
  "Overflow buffer → overwrite Return Address → RET loads it into RIP"

ROP chains use this: each gadget ends with RET
  RET = POP RIP from stack
  If attacker controls stack: controls what gets POPped into RIP
  → Chain of RETs = controlled sequence of code execution
```

### PUSH/POP for Function Argument Passing (cdecl)

```
Calling convention (cdecl — used by C on x86):

Caller before CALL:
  PUSH 20        ; push arg2
  PUSH 10        ; push arg1
  CALL add       ; saves return address, jumps to add

Inside add():
  PUSH EBP       ; save caller's base pointer
  MOV EBP, ESP   ; set up frame pointer
  ; Access args: [EBP+8] = arg1 = 10, [EBP+12] = arg2 = 20
  MOV EAX, [EBP+8]
  ADD EAX, [EBP+12]   ; EAX = 10 + 20 = 30
  POP EBP        ; restore caller's EBP
  RET            ; POP return address into EIP, return to caller

Caller after CALL:
  ADD ESP, 8     ; clean up 2 pushed arguments (2 × 4 bytes)
  ; return value is in EAX (= 30)
```

---

## 8. SET and CLEAR Instructions

```
SET:    Set a register or flag to 1 (binary 1)
CLEAR:  Set a register or flag to 0 (binary 0)

Examples:
  STC      ; Set Carry Flag (CF = 1)
  CLC      ; Clear Carry Flag (CF = 0)
  STI      ; Set Interrupt Flag (enable hardware interrupts) — PRIVILEGED
  CLI      ; Clear Interrupt Flag (disable interrupts) — PRIVILEGED
  STD      ; Set Direction Flag (string ops go from high to low address)
  CLD      ; Clear Direction Flag (string ops go from low to high address)

  SETZ  AL  ; Set AL = 1 if Zero Flag is set, else AL = 0
  SETNZ AL  ; Set AL = 1 if Zero Flag is clear
  SETG  AL  ; Set AL = 1 if Greater (after CMP)

Security relevance:
  CLI (disable interrupts):
    Used by kernel during critical sections
    Attackers who gain Ring 0 can disable interrupts → prevent preemption
    → Creates window for race-condition-free exploitation

  STI/CLI manipulation:
    If kernel bug allows unprivileged access to CLI/STI:
    → DoS: disable interrupts → system hangs completely
    → Privilege escalation: manipulate critical kernel operations
```

---

## 9. Addressing Modes — How Operands Are Specified

Addressing modes determine **how the instruction finds its data**. The same MOVE/LOAD/STORE operation has 7-8 different forms based on addressing mode.

```
┌──────────────────────────────────────────────────────────────────────┐
│  ADDRESSING MODE SUMMARY                                             │
├───────────────────────┬──────────────────────┬───────────────────────┤
│ Mode                  │ Operand Meaning       │ Assembly Example      │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 1. IMMEDIATE          │ Value IS the operand  │ MOV EAX, 42           │
│                       │ (constant in code)    │ (42 stored in instr.) │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 2. REGISTER           │ Value is in register  │ MOV EAX, EBX          │
│                       │                       │ (copy register)       │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 3. DIRECT             │ Operand = address     │ MOV EAX, [0x1000]     │
│                       │ Go to that address    │ (read from addr 0x1000│
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 4. REGISTER INDIRECT  │ Register holds addr   │ MOV EAX, [EBX]        │
│    (Pointer)          │ Follow the pointer    │ (* dereference)       │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 5. INDEXED            │ Base + index register │ MOV EAX, [EBX+ECX*4] │
│                       │ Array element access  │ (array[index])        │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 6. BASE + OFFSET      │ Register + constant   │ MOV EAX, [EBP-8]      │
│    (Displacement)     │ Struct field / local  │ (local variable)      │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 7. INDIRECT           │ Address holds address │ MOV EAX, [[0x1000]]   │
│    (Double deref)     │ Follow pointer twice  │ (**ptr — two levels)  │
├───────────────────────┼──────────────────────┼───────────────────────┤
│ 8. PC-RELATIVE        │ Address = PC + offset │ JMP [RIP + offset]    │
│                       │ Position-independent  │ (PIE code, RIP-rel.)  │
└───────────────────────┴──────────────────────┴───────────────────────┘
```

### C Code → Addressing Mode Mapping

```c
int  a   = 5;           // Immediate: MOV EAX, 5
int  b   = a;           // Register: MOV EBX, EAX
int *ptr = &a;          // Address calculation: LEA EBX, [EBP-4]
int  c   = *ptr;        // Register Indirect: MOV ECX, [EBX]
int  arr[10];
int  d   = arr[3];      // Indexed: MOV EDX, [arr_base + 3*4]
struct S { int x; int y; };
struct S s;
int  e   = s.y;         // Base+Offset: MOV ESI, [EBP + offset_of_y]
int **dptr = &ptr;
int  f   = **dptr;      // Indirect: two levels of dereference
```

### Security and Addressing Modes

| Addressing Mode   | Vulnerability               | Attack                                |
| ----------------- | --------------------------- | ------------------------------------- |
| Immediate         | None (value is fixed)       | N/A                                   |
| Register          | Register value manipulation | ROP gadgets control register contents |
| Direct            | Hardcoded addresses         | ASLR defeats hardcoded addresses      |
| Register Indirect | Pointer corruption          | Use-after-free, heap overflow         |
| Indexed           | Array bounds                | Out-of-bounds read/write              |
| Base+Offset       | Struct/stack layout         | Stack buffer overflow                 |
| Double Indirect   | Pointer chain               | GOT/vtable overwrite                  |
| PC-Relative       | ASLR bypass                 | Info leak + calculate offset          |

---

## 10. Zero, One, Two, Three Address Instructions

This classification describes how many **operand addresses** an instruction specifies. It relates directly to how many operands are stated explicitly.

```
THREE-ADDRESS INSTRUCTIONS:
  Format: OP  dest, src1, src2
  Example: ADD R3, R1, R2    ; R3 = R1 + R2
  Benefit: All three locations explicit, no ambiguity
  Drawback: Longer instruction (more bits needed for 3 addresses)
  Used in: RISC architectures (ARM, RISC-V, MIPS)

  ARM example:
    ADD R3, R1, R2     ; R3 = R1 + R2
    LDR R1, [R2, #4]   ; R1 = Memory[R2 + 4]

TWO-ADDRESS INSTRUCTIONS:
  Format: OP  dest/src1, src2
  Example: ADD R1, R2         ; R1 = R1 + R2  (R1 is both input and output)
  Benefit: Shorter than 3-address
  Drawback: Overwrites one source (R1 original value lost)
  Used in: x86 (most common format)

  x86 example:
    ADD EAX, EBX        ; EAX = EAX + EBX  (EAX overwritten)
    MOV EAX, [EBX]      ; EAX = Memory[EBX]

ONE-ADDRESS INSTRUCTIONS:
  Format: OP  src/dest  (uses ACCUMULATOR implicitly as the other operand)
  Example: ADD R1        ; ACC = ACC + R1  (accumulator is implicit)
  Benefit: Short instruction (only one address to specify)
  Drawback: All operations must go through accumulator — creates bottleneck
  Used in: Early computers, simple processors (6502, 8085 style)

  Example program (C = A + B):
    LOAD  A     ; ACC = Memory[A]
    ADD   B     ; ACC = ACC + Memory[B]
    STORE C     ; Memory[C] = ACC

ZERO-ADDRESS INSTRUCTIONS:
  Format: OP  (no operands — uses STACK implicitly)
  Example: ADD         ; pop two values, push result
           PUSH X      ; push X onto stack
           POP  Y      ; pop into Y
  Used with: Stack machines, PUSH/POP operations
  Example architectures: Java Virtual Machine, old HP calculators, Forth

  Example: C = A + B
    PUSH  A     ; push A onto stack
    PUSH  B     ; push B onto stack
    ADD         ; pop A and B, push (A+B)
    POP   C     ; pop result into C
```

### Why This Matters for Security

```
PUSH and POP are ZERO-ADDRESS instructions:
  PUSH EAX → no explicit destination — it's always the stack (implicit)
  POP  EBX → no explicit source — it's always the stack (implicit)

This is why buffer overflow works:
  The CALL instruction implicitly PUSHes the return address to the IMPLICIT stack
  The RET instruction implicitly POPs from the IMPLICIT stack into RIP
  An attacker only needs to overwrite stack memory (buffer overflow)
  to control what RET POPs — because the destination (RIP) is always implicit!

If RET had an explicit destination (like MOV RIP, [address]):
  → CPU would be explicitly reading from a known address
  → Harder to exploit (but still possible)
The zero-address nature of PUSH/POP/CALL/RET makes the stack implicit
and thus an obvious exploitation target.
```

---

## 11. Real x86-64 Data Transfer Instructions

### Complete Reference for Security Work

```asm
; ─────────────────────────────────────────────
; BASIC MOVE VARIANTS
; ─────────────────────────────────────────────
MOV   dst, src      ; Move (copy) — most common instruction
MOVSX dst, src      ; Move with Sign Extension (signed smaller → larger)
MOVZX dst, src      ; Move with Zero Extension (unsigned smaller → larger)
MOVS  dst, src      ; Move String (copy memory block, uses RSI→RDI)
LEA   dst, [addr]   ; Load Effective Address (compute address, don't dereference)

; Examples:
mov  eax, ebx              ; 32-bit register copy
mov  rax, rbx              ; 64-bit register copy
movsx eax, byte [rbp-1]    ; Sign-extend byte to dword (char → int)
movzx eax, byte [rbp-1]    ; Zero-extend byte to dword (unsigned char → unsigned int)
lea  rax, [rbp-16]         ; Load ADDRESS of [rbp-16], not the value there
                            ; Used for: &local_variable, string addresses

; ─────────────────────────────────────────────
; STACK OPERATIONS
; ─────────────────────────────────────────────
PUSH  src           ; RSP -= 8; [RSP] = src
POP   dst           ; dst = [RSP]; RSP += 8
PUSHA               ; Push ALL general registers (deprecated in 64-bit)
POPA                ; Pop ALL general registers (deprecated in 64-bit)
PUSHF               ; Push FLAGS register to stack
POPF                ; Pop stack top into FLAGS register

; Interesting: PUSHF/POPF allow saving and restoring ALL flags at once
; Security: POPF can clear/set Interrupt Flag if Ring 0

; ─────────────────────────────────────────────
; EXCHANGE
; ─────────────────────────────────────────────
XCHG  dst, src      ; Atomic swap (LOCK prefix implicit on memory operands)
CMPXCHG dst, src    ; Compare and Exchange (if dst==ACC: dst=src; else ACC=dst)
CMPXCHG8B  [mem]    ; Compare and exchange 8 bytes (used in mutex implementations)

; CMPXCHG — used in lock-free data structures:
; if (dst == expected) { dst = new; return true; }
; else { expected = dst; return false; }

; ─────────────────────────────────────────────
; I/O PORT OPERATIONS (Ring 0 only)
; ─────────────────────────────────────────────
IN    AL, imm8      ; Read byte from I/O port (immediate port number)
IN    AL, DX        ; Read byte from I/O port (port number in DX)
IN    AX, DX        ; Read word from I/O port
IN    EAX, DX       ; Read dword from I/O port
OUT   imm8, AL      ; Write byte to I/O port
OUT   DX, AL        ; Write byte to I/O port (port in DX)

; ─────────────────────────────────────────────
; CONDITIONAL MOVE (no branch — avoids branch misprediction)
; ─────────────────────────────────────────────
CMOVZ  dst, src     ; Move if Zero Flag set
CMOVNZ dst, src     ; Move if Zero Flag clear
CMOVG  dst, src     ; Move if Greater (signed)
CMOVL  dst, src     ; Move if Less (signed)
; Used in: branchless code (crypto, performance-critical code)
; Security: branchless code avoids timing side-channels!

; Example: branchless max():
cmp  eax, ebx
cmovl eax, ebx      ; if EAX < EBX: EAX = EBX  (no branch!)
; Traditional: if (a < b) a = b;  → has branch → timing varies → side-channel!
```

---

## 12. Cybersecurity Attacks via Data Transfer

### Summary Table — Attack to Instruction Mapping

| Attack                    | Data Transfer Mechanism Exploited                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Stack buffer overflow** | Buffer STORE overruns into saved Return Address on stack                                                 |
| **Heap overflow**         | malloc'd buffer STORE overruns into adjacent heap chunk headers                                          |
| **Format string**         | printf uses LOAD (via register/stack indirect) to read arbitrary stack values with `%x`; STORE with `%n` |
| **Arbitrary read**        | Out-of-bounds array index → MOV reads past array bounds                                                  |
| **Arbitrary write**       | Out-of-bounds array index → MOV writes past array bounds                                                 |
| **Use-after-free**        | LOAD from freed (and reallocated) memory                                                                 |
| **GOT overwrite**         | STORE to Global Offset Table → redirects future LOAD-based function calls                                |
| **Vtable hijack**         | STORE to C++ vtable pointer → redirects virtual function call (indirect CALL via LOAD)                   |
| **ROP chain**             | Chains of POP (zero-address) gadgets controlled via corrupted stack                                      |
| **Hardware keylogger**    | IN from keyboard port 0x60 at ring 0                                                                     |
| **BadUSB**                | Rogue device sends data via USB IN that OS interprets as keyboard input                                  |
| **DMA attack**            | Device uses DMA (Direct Memory Access) to STORE into arbitrary RAM                                       |
| **Meltdown**              | Speculative LOAD from kernel memory; timing of cache reveals byte value                                  |
| **Cold boot attack**      | Physical LOAD from RAM chips after power-off (data retention ~minutes)                                   |

### Format String Attack — Data Transfer Deep Dive

```c
// VULNERABLE code:
char user_input[256];
fgets(user_input, 256, stdin);
printf(user_input);    // BUG: user_input IS the format string!

// How printf works internally — it LOADs arguments based on format:
// %d → LOAD next argument from stack/register as integer
// %s → LOAD next argument as pointer, then LOAD string from that address
// %x → LOAD next argument from stack as hex
// %n → LOAD next argument as pointer, STORE number-of-bytes-printed there!

// ATTACK — reading stack:
// Input: "%x %x %x %x %x %x %x %x"
// printf LOADs 8 "arguments" that were never pushed
// → Reads 8 values off the stack
// → Reveals: local variables, stack canary, saved EBP, return address!

// ATTACK — reading arbitrary memory:
// Input: "\xef\xbe\xad\xde %8$s"
// The first 4 bytes push the target address onto stack
// %8$s → LOAD the 8th "argument" as pointer → LOAD string from that address
// → Reads memory at 0xDEADBEEF!

// ATTACK — writing arbitrary memory (most dangerous):
// Input: "\xef\xbe\xad\xde %100x %8$n"
// Prints 100 characters of padding
// %8$n → STORE the count (104) to address 0xDEADBEEF
// → Writes controlled value to arbitrary memory address!
```

---

## 13. Practical Labs

### Lab 1: Trace Data Transfer Instructions in GDB

```bash
# Compile a program that demonstrates all transfer types:
cat > /tmp/transfer_demo.c << 'EOF'
#include <stdio.h>
#include <string.h>

void demo_transfers() {
    // Register-to-register (MOV reg, reg):
    int a = 10;
    int b = a;                   // MOV

    // Immediate-to-register (MOV reg, imm):
    int c = 42;                  // MOV ECX, 42

    // Memory-to-register (LOAD):
    int arr[3] = {100, 200, 300};
    int x = arr[1];              // MOV EAX, [arr_base + 4]

    // Register-to-memory (STORE):
    int dest;
    dest = x;                    // MOV [dest_addr], EAX

    // Stack operations (implicit in function calls):
    printf("%d %d %d %d\n", a, b, c, x);  // PUSH args, CALL, POP
}

int main() {
    demo_transfers();
    return 0;
}
EOF

gcc -g -O0 -o /tmp/transfer_demo /tmp/transfer_demo.c

# Debug and step through:
gdb /tmp/transfer_demo
```

```gdb
(gdb) set disassembly-flavor intel
(gdb) break demo_transfers
(gdb) run
(gdb) disassemble        # See all MOV instructions

# Step through MOV instructions one at a time:
(gdb) ni
(gdb) info registers     # See what changed after each MOV

# Watch a specific register:
(gdb) display $eax
(gdb) display $rsp       # Watch stack pointer during PUSH/POP

# Set watchpoint on memory address:
(gdb) p &dest            # Get address of dest variable
(gdb) watch dest         # Watch for writes to dest
(gdb) continue           # Run until STORE writes to dest
# GDB reports: "Hardware watchpoint: dest = 200"
```

### Lab 2: Observe PUSH/POP During Function Calls

```bash
cat > /tmp/stack_demo.c << 'EOF'
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(10, 20);
    printf("Result: %d\n", result);
    return 0;
}
EOF

gcc -g -O0 -m32 -o /tmp/stack_demo /tmp/stack_demo.c
# -m32: compile as 32-bit (uses PUSH for arguments, clearer stack demo)

gdb /tmp/stack_demo
```

```gdb
(gdb) set disassembly-flavor intel
(gdb) disassemble main     # See PUSH args before CALL
(gdb) break *main+<offset>  # Break just before CALL add

(gdb) run
(gdb) x/8x $esp            # Show 8 values at top of stack (before CALL)
(gdb) ni                   # Execute CALL
(gdb) x/8x $esp            # Show stack — RETURN ADDRESS now at top!
(gdb) print $esp           # Current stack pointer
(gdb) x/x $esp             # Read return address sitting on stack
(gdb) info registers eip   # Note: RET will jump back here

# Continue into the function:
(gdb) ni                   # PUSH EBP
(gdb) ni                   # MOV EBP, ESP
(gdb) x/10x $ebp-8        # Examine stack frame: local vars, saved EBP, return addr
```

### Lab 3: Format String Attack on Your Own Program

```bash
cat > /tmp/format_vuln.c << 'EOF'
#include <stdio.h>

int secret_variable = 0xDEADBEEF;

void vulnerable(char *user_input) {
    printf(user_input);    // VULNERABLE — no format specifier!
    printf("\n");
}

int main() {
    char input[256];
    printf("Enter text: ");
    fgets(input, 255, stdin);
    input[255] = 0;
    vulnerable(input);
    return 0;
}
EOF

gcc -g -o /tmp/format_vuln /tmp/format_vuln.c -fno-stack-protector

# Test 1: Normal use
echo "Hello World" | /tmp/format_vuln

# Test 2: Format string — read stack values:
echo "%x %x %x %x %x %x %x %x %x %x" | /tmp/format_vuln
# You'll see hex values of stack contents!
# One of them might be the return address, canary, or local variables

# Test 3: Read with positional argument:
echo "%1\$x %2\$x %3\$x %4\$x %5\$x %6\$x" | /tmp/format_vuln

# Test 4: See if you can find secret_variable (0xDEADBEEF) in stack leak:
for i in $(seq 1 30); do
    result=$(echo "%$i\$x" | /tmp/format_vuln 2>/dev/null)
    echo "Offset $i: $result"
    if echo "$result" | grep -qi "deadbeef"; then
        echo "FOUND secret at offset $i!"
    fi
done
```

### Lab 4: Write Blocker + Data Transfer — HDD Forensics Connection

```bash
# Demonstrates: controlling data TRANSFER to/from a device
# Using blockdev to prevent write transfers

# Identify a USB drive (carefully!):
lsblk    # Find your USB drive, e.g., /dev/sdb

# Block ALL write transfers to the device:
sudo blockdev --setro /dev/sdb
echo "Write protection: $(blockdev --getro /dev/sdb)"  # Should print 1

# Demonstrate: try to write → should fail:
echo "attacker data" | sudo tee /dev/sdb   # Should give "Read-only device"

# IN terms of instructions:
# Normal:    CPU → OUT instruction → SATA controller → writes to disk
# Protected: CPU → OUT instruction → SATA controller → BLOCKED → no write

# Perform forensic image transfer (only READ transfers, no WRITE to evidence):
sudo dd if=/dev/sdb of=/tmp/evidence.img bs=4096 status=progress
sha256sum /dev/sdb /tmp/evidence.img    # Verify image matches source

# Re-enable writes:
sudo blockdev --setrw /dev/sdb
```

### Lab 5: Disassemble Your Own Web Server — Find Data Transfer Patterns

```bash
# Disassemble Apache or Nginx to find common patterns:
which apache2 && objdump -d -M intel $(which apache2) > /tmp/apache_disasm.txt

# Count data transfer instructions:
echo "=== DATA TRANSFER INSTRUCTIONS ==="
grep -oP '\bmov[a-z]{0,2}\b|\blea\b|\bpush\b|\bpop\b|\bxchg\b|\bin\b|\bout\b' \
     /tmp/apache_disasm.txt | sort | uniq -c | sort -rn

echo ""
echo "=== MOST COMMON INSTRUCTIONS OVERALL ==="
grep -oP '^\s+[0-9a-f]+:\s+\S+\s+\K[a-z]+' /tmp/apache_disasm.txt | \
     sort | uniq -c | sort -rn | head -15

# Find all string operations (potential buffer operations):
grep -n "rep mov\|rep stos\|movs\b" /tmp/apache_disasm.txt | head -20
# These are bulk memory copy/fill operations → potential overflow targets

# Find all indirect calls (potential hooking/hijacking points):
grep -n "call.*\[" /tmp/apache_disasm.txt | head -20
# call [rax], call [rbx+0x48] etc. → function pointer calls → vtable-like targets
```

---

## 14. Quick Reference

### Data Transfer Instructions — Complete Table

```
INSTRUCTION   MNEMONIC  DIRECTION                        NOTES
────────────────────────────────────────────────────────────────────────
Move          MOV       Any → Any (reg↔reg, reg↔mem)    Most common x86 instruction
Load          LD/LDA    Memory → Register (→ Accumulator) Classic RISC-style
Store         ST/STA    Register → Memory (Accumulator→) Opposite of LOAD
Exchange      XCHG      Register ↔ Register (ATOMIC)     No temp register needed
Input         IN        I/O Port → Register              Ring 0 only (x86)
Output        OUT       Register → I/O Port              Ring 0 only (x86)
Push          PUSH      Register → Stack                 RSP -= wordsize; [RSP] = val
Pop           POP       Stack → Register                 val = [RSP]; RSP += wordsize
Load Address  LEA       Compute address → Register       Does NOT dereference!
Set           SET/STC   Set flag/register to 1           Specific flags/registers
Clear         CLR/CLC   Set flag/register to 0           Specific flags/registers
Cond. Move    CMOVcc    Conditional copy (branchless)    Used in constant-time code
```

### Addressing Mode → Security Vulnerability Map

```
ADDRESSING MODE     C EQUIVALENT          VULNERABILITY
──────────────────────────────────────────────────────────────
Immediate           int x = 5;            None (hardcoded)
Register            int x = y;            ROP controls register values
Direct              int x = *0x1000;      ASLR defeats hardcoded addresses
Register Indirect   int x = *ptr;         Use-after-free, null deref
Indexed             int x = arr[i];       Out-of-bounds read/write
Base+Offset         int x = obj.field;    Struct overflow, stack overflow
Double Indirect     int x = **pp;         GOT/vtable pointer corruption
PC-Relative         (position-indep)      Need info leak to defeat ASLR
```

### PUSH/POP Stack Frame Security Summary

```
What is on the stack (from top = RSP to bottom):
  [Local variables / buffers]   ← attacker writes here (buffer overflow)
  [Saved RBP / EBP]             ← partially overwritten in some exploits
  [Return Address / saved RIP]  ← PRIMARY TARGET of stack overflow
  [Function arguments]          ← secondary target in some exploits

Attack goal:
  Overflow buffer → overwrite Return Address → control RET → RIP hijack

Defenses:
  Stack Canary:   Random value between buffer and Return Address
                  Checked before RET → catches sequential overflow
  ASLR:           Stack at random address → return address not known
  PIE:            Code at random address → don't know where to jump
  Shadow Stack:   Hardware copy of return addresses (Intel CET)
                  RET checked against shadow stack → mismatch = crash
```

---

_Data Transfer Instructions — Computer Organization & Architecture_
_Cybersecurity Perspective | Course Notes Series_
_Connection: Registers (operand storage) → Instruction Types overview → Data Transfer Instructions (this) → Data Manipulation → Program Control_
