# Arithmetic Instructions in Computer Architecture

### Comprehensive Notes — Cybersecurity Student Edition

> **Course:** Computer Architecture | **Department:** Cybersecurity
> **Source:** Gate Smashers Lecture Transcript — "Arithmetic Instructions"
> **Perspective:** Theory + Security Implications + Practical Lab Exercises

---

## Table of Contents

1. [Introduction — Arithmetic Instructions Overview](#1-introduction--arithmetic-instructions-overview)
2. [The Four Fundamental Operations](#2-the-four-fundamental-operations)
3. [Increment and Decrement](#3-increment-and-decrement)
4. [Instructions vs Micro-Operations](#4-instructions-vs-micro-operations)
5. [Address Formats](#5-address-formats)
6. [Carry, Borrow, and Add-with-Carry](#6-carry-borrow-and-add-with-carry)
7. [NEGATE and Two's Complement](#7-negate-and-twos-complement)
8. [Instruction Variations](#8-instruction-variations)
9. [Cybersecurity Perspective: Arithmetic as an Attack Surface](#9-cybersecurity-perspective-arithmetic-as-an-attack-surface)
10. [Attack Techniques Tied to Arithmetic](#10-attack-techniques-tied-to-arithmetic)
11. [Practical Lab Exercises](#11-practical-lab-exercises)
12. [Metasploitable2 Correlation](#12-metasploitable2-correlation)
13. [Web Application Parallels](#13-web-application-parallels)
14. [Tools Reference](#14-tools-reference)
15. [Quick Reference Summary](#15-quick-reference-summary)

---

## 1. Introduction — Arithmetic Instructions Overview

Arithmetic instructions are part of the **Data Manipulation** instruction category. They are the computational backbone of every program — from a simple calculator to a cryptographic algorithm.

```
Data Manipulation Instructions
├── Arithmetic Instructions      ← THIS LECTURE
│   ├── ADD, SUB, MUL, DIV
│   ├── INC, DEC
│   ├── ADD with Carry (ADC)
│   ├── SUB with Borrow (SBB)
│   └── NEGATE (NEG)
│
├── Logical Instructions
│   ├── AND, OR, NOT, XOR
│   └── (next lecture topic)
│
└── Shift Instructions
    ├── SHL, SHR (Logical Shift)
    ├── SAL, SAR (Arithmetic Shift)
    └── ROL, ROR (Rotate)
```

### Why This Matters to Security

Every cryptographic operation (AES, RSA, SHA, ECDSA) is built from these arithmetic primitives. Every bounds check is a comparison (subtraction + flag check). Every address calculation is an addition. Understanding how these work at the hardware level explains entire classes of vulnerabilities.

---

## 2. The Four Fundamental Operations

### 2.1 Addition (ADD)

The most basic operation. All other arithmetic can be derived from it.

```
Hardware: Full Adder circuits in ALU
Assembly: ADD destination, source

Example (x86):
  ADD EAX, EBX    ; EAX = EAX + EBX
  ADD EAX, 5      ; EAX = EAX + 5     (immediate)
  ADD EAX, [mem]  ; EAX = EAX + memory value
```

**Binary Addition:**

```
  0 + 0 = 0        (sum=0, carry=0)
  0 + 1 = 1        (sum=1, carry=0)
  1 + 0 = 1        (sum=1, carry=0)
  1 + 1 = 10       (sum=0, carry=1)  ← carry generated!

Example: 13 + 11
  Binary:  1101
         + 1011
         ------
          11000  = 24 ✓
```

**Flags affected:** CF (carry), ZF (zero), SF (sign), OF (overflow), PF (parity)

### 2.2 Subtraction (SUB)

Implemented internally as **addition of the two's complement**.

```
A - B  =  A + (~B + 1)   [two's complement negation]

Assembly:
  SUB EAX, EBX    ; EAX = EAX - EBX
  SUB EAX, 5      ; EAX = EAX - 5
  CMP EAX, EBX    ; EAX - EBX, but DISCARD result (only set flags)
```

`CMP` (compare) is just SUB without storing the result — only the flags are used. This is how `if (a == b)` works in hardware.

### 2.3 Multiplication (MUL / IMUL)

```
Software approach (when no hardware multiply):
  2 × 3 = 2 + 2 + 2   (loop: add 2, three times)

Hardware approach (faster):
  Dedicated multiplier circuits in ALU
  Result may be DOUBLE the operand width!

Assembly:
  MUL  EBX    ; Unsigned: EDX:EAX = EAX × EBX  (64-bit result!)
  IMUL EBX    ; Signed multiply
  IMUL EAX, EBX, 5  ; EAX = EBX × 5

⚠️  SECURITY NOTE: The result can be TWICE as wide as the inputs.
    If this isn't handled properly → integer overflow vulnerability!
```

**Result width table:**

| Operand size    | Result size | Registers used |
| --------------- | ----------- | -------------- |
| 8-bit × 8-bit   | 16-bit      | AX             |
| 16-bit × 16-bit | 32-bit      | DX:AX          |
| 32-bit × 32-bit | 64-bit      | EDX:EAX        |
| 64-bit × 64-bit | 128-bit     | RDX:RAX        |

### 2.4 Division (DIV / IDIV)

```
Software approach (when no hardware divide):
  10 ÷ 3 → subtract 3 repeatedly until result < 3
  10-3=7, 7-3=4, 4-3=1 → quotient=3, remainder=1

Hardware approach:
  DIV EBX   ; Unsigned: EAX = EDX:EAX ÷ EBX, EDX = remainder

⚠️  SECURITY NOTE: Division by zero → CPU exception → program crash
    Attackers can trigger this to cause Denial of Service!
```

### Efficiency Comparison

```
Operation   | Software (loop) | Hardware (dedicated unit)
------------|-----------------|---------------------------
ADD         | 1 instruction   | 1 instruction (same)
SUB         | 1 instruction   | 1 instruction (same)
MUL (2×3)   | 3 additions     | 1 instruction
DIV (10÷3)  | 3 subtractions  | 1 instruction
EXP (2^10)  | ~20 muls        | Not standard (use SW)
LOG         | Many ops        | Not standard (use SW)
```

> **Key insight:** Optimized hardware instructions execute in fewer clock cycles. Timing differences between hardware and software paths create **timing side channels** — used in attacks against RSA, AES, and other cryptographic implementations.

---

## 3. Increment and Decrement

```
INC — Increment by 1
DEC — Decrement by 1

Assembly:
  INC EAX    ; EAX = EAX + 1
  DEC ECX    ; ECX = ECX - 1
  INC [mem]  ; Increment value in memory
```

### How Counters Work (Register as a Counter)

Registers are sequences of flip-flops. A counter is a register where each clock pulse triggers INC:

```
Counter register (4-bit):
Clock pulse 1: 0000 → 0001
Clock pulse 2: 0001 → 0010
Clock pulse 3: 0010 → 0011
...
Clock pulse 15: 1110 → 1111
Clock pulse 16: 1111 → 0000  ← OVERFLOW! wraps to zero
```

This wrap-around on overflow is the root cause of many integer overflow vulnerabilities.

### Why INC/DEC vs ADD/SUB?

```
INC EAX     ; shorter encoding (1 byte in x86), fast
ADD EAX, 1  ; longer encoding (3 bytes), equivalent but slower

⚠️  SECURITY NOTE: INC/DEC do NOT set the Carry Flag (CF)!
    ADD/SUB do set CF.
    This subtle difference has caused security bugs in real code.
```

---

## 4. Instructions vs Micro-Operations

This is a critical distinction for understanding how exploits work at the hardware level.

```
High-level code:    C = A + B

Compiled to:        ADD instruction (one assembly instruction)

Micro-operations (what CPU actually does internally):
  1. Instruction Fetch:   PC → MAR → Memory → MBR → IR
     (fetch the ADD instruction from memory into Instruction Register)

  2. Instruction Decode:  IR → Control Unit decodes opcode
     (what operation? what operands? what addressing mode?)

  3. Operand Fetch:       Get value of A → Register/Memory
                          Get value of B → Register/Memory

  4. Execute:             ALU performs A + B
                          Result → Accumulator/Register

  5. Write Back:          Store result in C (register or memory)

  6. Update PC:           PC = PC + instruction_length
     (point to next instruction)
```

### The Fetch-Decode-Execute Cycle

```
┌─────────────────────────────────────────────────────────┐
│                   CPU INSTRUCTION CYCLE                 │
│                                                         │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐             │
│  │  FETCH  │───►│ DECODE  │───►│ EXECUTE │             │
│  │         │    │         │    │         │             │
│  │PC→Memory│    │IR→CU    │    │ALU ops  │             │
│  │Instr→IR │    │Identify │    │Register │             │
│  │PC = PC+n│    │operands │    │updates  │             │
│  └─────────┘    └─────────┘    └────┬────┘             │
│       ▲                             │                   │
│       └─────────────────────────────┘                   │
│                   (repeat)                              │
└─────────────────────────────────────────────────────────┘
```

> **Security relevance:** Attacks like Meltdown exploit the gap between EXECUTE (when data is speculatively accessed) and the permission check (a micro-operation that follows). The CPU executes micro-ops out of order for performance.

---

## 5. Address Formats

How operands are specified in an instruction — directly impacts how exploits are crafted.

### 3-Address Instruction

```
Format: OP  destination, source1, source2
Example: ADD C, A, B    ; C = A + B

All three addresses explicit:
  opcode | dest addr | src1 addr | src2 addr

Advantage: Flexible, original values preserved
Disadvantage: Long instruction (more memory for instruction storage)
```

### 2-Address Instruction

```
Format: OP  destination/source1, source2
Example: ADD A, B       ; A = A + B  (A is both source and destination)

One address doubles as source and destination:
  opcode | dest/src1 addr | src2 addr

Most common in x86!
Example: ADD EAX, EBX   ; EAX = EAX + EBX
```

### 1-Address Instruction

```
Format: OP  source/destination  (uses Accumulator implicitly)
Example: ADD B           ; Accumulator = Accumulator + B

Implicit accumulator register:
  opcode | src addr

Used in 8085 and early architectures
```

### 0-Address Instruction (Stack-based)

```
Format: OP  (operates on top of stack)
Example: ADD             ; pops two values, pushes sum

Stack before: [A, B, ...]
After ADD:    [A+B, ...]

Used in: Java JVM, old HP calculators, Forth language
```

---

## 6. Carry, Borrow, and Add-with-Carry

### The Carry Flag (CF)

When the result of an addition exceeds the register width, a **carry** is generated and stored in the CF bit of EFLAGS.

```
8-bit addition example:
  1100 1101  (205)
+ 0110 1110  (110)
-----------
1 0011 1011  (315 — but only 8 bits available!)
^
Carry flag = 1   (the 9th bit, stored in CF)
Result register holds: 0011 1011 (59) — WRONG if carry ignored!
```

### Add with Carry (ADC)

Used for multi-precision arithmetic — adding numbers larger than register width.

```
Assembly: ADC destination, source
Effect:   destination = destination + source + CF

Use case: Adding two 64-bit numbers on a 32-bit CPU

High 32 bits of A: EAX_high    Low 32 bits of A: EAX_low
High 32 bits of B: EBX_high    Low 32 bits of B: EBX_low

Step 1: ADD EAX_low,  EBX_low   ; add low halves, CF set if overflow
Step 2: ADC EAX_high, EBX_high  ; add high halves + previous carry
```

### Subtract with Borrow (SBB)

```
Assembly: SBB destination, source
Effect:   destination = destination - source - CF

Used for multi-precision subtraction (borrowing across word boundaries)
```

---

## 7. NEGATE and Two's Complement

### NEGATE Instruction (NEG)

```
Assembly: NEG EAX    ; EAX = -EAX  (two's complement negation)
Effect:   EAX = ~EAX + 1

Example:
  EAX = 5   (binary: 0000 0101)
  NEG EAX
  Step 1 — Invert all bits: 1111 1010   (~5)
  Step 2 — Add 1:           1111 1011   (-5 in two's complement)
```

### Two's Complement — Why It's Clever

Two's complement allows the CPU to use the **same adder hardware** for both addition and subtraction:

```
A - B  =  A + (-B)  =  A + (~B + 1)

So subtraction is just:
1. Bitwise NOT the subtrahend
2. Add 1 (to get two's complement)
3. Add to the minuend
```

### Signed vs Unsigned Representation

```
8-bit register:
  Binary: 1111 1111

  Unsigned interpretation: 255
  Signed interpretation:   -1   (two's complement)

  ⚠️  SECURITY CRITICAL: The CPU stores the same bits.
      Whether it's 255 or -1 depends on which instruction you use!
      MUL vs IMUL, DIV vs IDIV, JA vs JG — all treat same bits differently.
      Mixing signed/unsigned = integer overflow vulnerability!
```

---

## 8. Instruction Variations

The same arithmetic operation has multiple instruction variants depending on:

```
1. Data type:
   ADD     — integer
   FADD    — floating-point (x87 FPU)
   ADDSS   — single-precision float (SSE)
   ADDSD   — double-precision float (SSE2)
   PADDB   — packed byte integers (SIMD)
   PADDW   — packed word integers (SIMD)

2. Addressing mode:
   ADD EAX, EBX        — register to register
   ADD EAX, [0x1234]   — direct memory address
   ADD EAX, [EBX]      — register indirect
   ADD EAX, [EBX+4]    — based addressing
   ADD EAX, 5          — immediate (constant value)

3. Operand size:
   ADD AL,  BL         — 8-bit
   ADD AX,  BX         — 16-bit
   ADD EAX, EBX        — 32-bit
   ADD RAX, RBX        — 64-bit
```

---

## 9. Cybersecurity Perspective: Arithmetic as an Attack Surface

> 🔐 **Core Insight:** Arithmetic errors are responsible for an enormous number of real-world vulnerabilities. When a number goes above its maximum or below its minimum, the result wraps around in unexpected ways — this is the integer overflow.

### The Integer Overflow Problem

```
Unsigned 32-bit integer range: 0 to 4,294,967,295 (2³²-1)

What happens when you exceed this?
  4,294,967,295 + 1 = 0   (wraps around — like an odometer)

Signed 32-bit integer range: -2,147,483,648 to 2,147,483,647

What happens when you exceed the max?
  2,147,483,647 + 1 = -2,147,483,648   (wraps to most negative value!)
```

### Arithmetic Flag Register (EFLAGS) — Security Implications

```
Flag  | Name          | Set when...                    | Security use
------|---------------|--------------------------------|------------------
CF    | Carry Flag    | Unsigned overflow (ADD wraps)  | Multi-precision arithmetic
OF    | Overflow Flag | Signed overflow (ADD wraps)    | Detect integer overflow
ZF    | Zero Flag     | Result = 0                     | Comparison results (if/else)
SF    | Sign Flag     | Result is negative             | Signed comparisons
AF    | Auxiliary CF  | Carry from bit 3 to 4          | BCD arithmetic
PF    | Parity Flag   | Even number of 1-bits          | Error detection

⚠️  Bugs occur when:
  - Overflow happens but CF/OF is never checked
  - Signed (OF) vs unsigned (CF) overflow is confused
  - Language (C/C++) doesn't automatically check these flags
```

---

## 10. Attack Techniques Tied to Arithmetic

### 10.1 Integer Overflow → Heap Buffer Overflow

The most common exploit chain involving arithmetic:

```c
// VULNERABLE code (classic pattern)
void *allocate_array(size_t element_size, size_t count) {
    size_t total = element_size * count;  // ← OVERFLOW HERE!
    return malloc(total);
}

// Attack:
// element_size = 0x10000001 (268,435,457)
// count        = 0x10       (16)
// Multiplication: 0x10000001 * 0x10 = 0x100000010
//                                      ^^ truncated to 32 bits = 0x10 (16 bytes!)

// malloc(16) is called, but attacker fills element_size * count = 4GB of data
// Result: heap buffer overflow → arbitrary write → code execution
```

**Real CVE example:** CVE-2021-3156 (sudo heap overflow) — involved size miscalculation in argument processing.

---

### 10.2 Signed/Unsigned Confusion

```c
// VULNERABLE: signed length used where unsigned expected
int read_data(char *buf, int len) {
    if (len > MAX_SIZE) return -1;   // bounds check with signed comparison
    memcpy(output, buf, len);         // memcpy uses unsigned size_t!
}

// Attack: call with len = -1
// if (-1 > MAX_SIZE) is FALSE (signed: -1 < MAX_SIZE)
// memcpy(output, buf, (size_t)(-1)) = memcpy(output, buf, 0xFFFFFFFF)
// Copies 4GB of data → massive overflow!
```

---

### 10.3 Off-By-One Error

```c
// Common arithmetic mistake: <= instead of <
char buf[256];
for (int i = 0; i <= 256; i++) {  // ← should be i < 256
    buf[i] = input[i];             // Writes to buf[256] — one past the end!
}
// buf[256] overwrites adjacent memory (saved EBP or EIP on stack)
```

---

### 10.4 Divide-by-Zero (DoS)

```c
// If attacker controls the divisor:
int result = total / user_input;  // user_input = 0 → CPU exception → crash

// In Python/Java: raises exception (catchable)
// In C/C++:       undefined behavior → typically SIGFPE → program crash
// In kernel code: system crash (kernel panic / BSoD)
```

---

### 10.5 Timing Side Channel on Arithmetic

Because multiplication and division take different numbers of clock cycles than addition, and because **conditional branches** (taken vs not-taken) have measurable timing differences, attackers can infer secret values.

```
Example: Timing attack on RSA (simplified)
  RSA decryption: m = c^d mod n

  The modular exponentiation algorithm:
  for each bit in d:
    if bit == 1:
      result = result × c mod n   ← multiplication (slower)
    else:
      pass                         ← no multiply (faster)

  Timing of decryption ≈ weight of key bits!
  Measure many decryptions → recover private key d!

Real attack: Kocher's 1996 timing attack on RSA — demonstrated on real hardware.
```

---

### 10.6 Carry/Borrow Neglect Vulnerability

```c
// VULNERABLE: carry from addition ignored in multi-byte comparison
uint8_t a[4] = {0xFF, 0xFF, 0xFF, 0xFF};  // = 4,294,967,295
uint8_t b[4] = {0x01, 0x00, 0x00, 0x00};  // = 1

// Naive byte-by-byte comparison without carry:
// if (a[0] < b[0]) → 0xFF < 0x01 → FALSE
// Concludes a >= b — but what if we're comparing security tokens byte by byte?
// Mishandled carry = incorrect comparison = authentication bypass
```

---

### 10.7 Two's Complement Sign Flip Exploit

```c
// abs() of INT_MIN is undefined behavior in C!
// INT_MIN = -2,147,483,648
// -INT_MIN = -2,147,483,648 (same value! no positive equivalent in 32 bits)

int safe_abs(int x) {
    return (x < 0) ? -x : x;   // WRONG: -INT_MIN = INT_MIN (still negative!)
}

// If this is used in a bounds check:
if (safe_abs(user_value) < MAX_SIZE) {
    // user_value = INT_MIN → safe_abs returns INT_MIN (negative!) → check passes!
    allocate(user_value);  // allocates with negative size
}
```

---

## 11. Practical Lab Exercises

> ⚠️ All labs are on your own systems only.

### Lab 1: Observing Arithmetic Instructions in GDB

```bash
cat > arith_demo.c << 'EOF'
#include <stdio.h>
#include <limits.h>

int main() {
    int a = 2147483647;  // INT_MAX
    int b = 1;
    int c = a + b;       // Signed overflow! Undefined behavior in C

    unsigned int ua = 4294967295U;  // UINT_MAX
    unsigned int ub = 1;
    unsigned int uc = ua + ub;      // Unsigned wraparound: result = 0

    printf("Signed:   %d + %d = %d\n", a, b, c);
    printf("Unsigned: %u + %u = %u\n", ua, ub, uc);

    // Division
    int dividend = 10;
    int divisor = 3;
    int quotient  = dividend / divisor;
    int remainder = dividend % divisor;
    printf("10 / 3 = %d remainder %d\n", quotient, remainder);

    return 0;
}
EOF

gcc -g -o arith_demo arith_demo.c

gdb ./arith_demo
(gdb) break main
(gdb) run
(gdb) stepi                       # Step one instruction at a time
(gdb) info registers eflags       # Watch flags after each arithmetic op

# Decode EFLAGS manually:
# Bit 0 = CF (carry)
# Bit 6 = ZF (zero)
# Bit 7 = SF (sign)
# Bit 11 = OF (overflow)

# See the assembly generated for each C line:
(gdb) disassemble main            # See all instructions
(gdb) x/20i $eip                  # See upcoming instructions

# Watch specific flags:
(gdb) print ($eflags >> 0) & 1    # CF
(gdb) print ($eflags >> 6) & 1    # ZF
(gdb) print ($eflags >> 7) & 1    # SF
(gdb) print ($eflags >> 11) & 1   # OF
```

---

### Lab 2: Integer Overflow — From Arithmetic Bug to Exploit

```bash
cat > int_overflow.c << 'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Simulates a vulnerable buffer allocation function
void process_data(unsigned int element_size, unsigned int count, char *data) {
    unsigned int total = element_size * count;  // potential overflow!

    printf("[*] element_size = %u\n", element_size);
    printf("[*] count        = %u\n", count);
    printf("[*] total bytes  = %u\n", total);

    char *buffer = malloc(total);
    if (!buffer) {
        printf("[-] malloc failed\n");
        return;
    }

    printf("[*] allocated %u bytes at %p\n", total, buffer);
    memcpy(buffer, data, element_size * count);  // overflow again here!
    printf("[*] data copied\n");

    free(buffer);
}

int main() {
    // Normal use:
    printf("=== Normal use ===\n");
    process_data(4, 10, "AAAA");

    // Integer overflow attack:
    printf("\n=== Overflow attack ===\n");
    // 0x40000001 * 4 = 0x100000004, truncated to 32-bit = 4 bytes!
    // malloc(4) is called, but we write 0x100000004 bytes!
    // (we limit data size here to avoid actual crash in demo)
    unsigned int evil_count = 0x40000001;
    unsigned int evil_size  = 4;
    printf("[*] %u * %u = %u (overflowed!)\n",
           evil_size, evil_count, evil_size * evil_count);

    return 0;
}
EOF

gcc -g -o int_overflow int_overflow.c
./int_overflow

# Check for integer overflow with AddressSanitizer:
gcc -g -fsanitize=address,undefined -o int_overflow_safe int_overflow.c
./int_overflow_safe
```

---

### Lab 3: Signed vs Unsigned — The Classic Vulnerability

```bash
cat > signed_vuln.c << 'EOF'
#include <stdio.h>
#include <string.h>

#define MAX_SIZE 100

void copy_data(char *dst, char *src, int len) {
    printf("[*] len = %d\n", len);

    // Vulnerability: signed comparison, but memcpy uses size_t (unsigned)
    if (len > MAX_SIZE) {
        printf("[-] Error: too large\n");
        return;
    }

    printf("[*] Copying %d bytes...\n", len);
    memcpy(dst, src, len);  // if len is negative, (size_t)(-1) = HUGE number!
    printf("[+] Copy done\n");
}

int main() {
    char output[100];
    char input[] = "Hello World";

    // Normal call
    printf("=== Normal ===\n");
    copy_data(output, input, 11);
    printf("Result: %s\n", output);

    // Attack: pass negative length
    printf("\n=== Attack with negative length ===\n");
    printf("[*] Calling copy_data with len = -1\n");
    printf("[*] -1 > 100? %s (signed comparison)\n", (-1 > 100) ? "YES" : "NO");
    printf("[*] (size_t)(-1) = %zu (HUGE!)\n", (size_t)(-1));
    // Don't actually run memcpy with -1 in demo — just show the logic flaw
    return 0;
}
EOF

gcc -g -o signed_vuln signed_vuln.c
./signed_vuln
```

---

### Lab 4: Two's Complement and NEG

```bash
cat > twos_comp.c << 'EOF'
#include <stdio.h>
#include <limits.h>
#include <stdint.h>

void show_binary(uint32_t n) {
    for (int i = 31; i >= 0; i--) {
        printf("%d", (n >> i) & 1);
        if (i % 8 == 0 && i > 0) printf(" ");
    }
}

int main() {
    int32_t val = 5;

    printf("Value:           %d\n", val);
    printf("Binary:          "); show_binary(val); printf("\n");

    // Manual two's complement (NEGATE):
    uint32_t step1 = ~(uint32_t)val;      // Bitwise NOT
    uint32_t step2 = step1 + 1;            // Add 1

    printf("\nStep 1 (~5):     "); show_binary(step1); printf(" = %d\n", (int32_t)step1);
    printf("Step 2 (~5+1):   "); show_binary(step2); printf(" = %d\n", (int32_t)step2);

    // INT_MIN special case:
    int32_t min_val = INT_MIN;
    printf("\nINT_MIN:         %d\n", min_val);
    printf("Binary:          "); show_binary((uint32_t)min_val); printf("\n");
    printf("-INT_MIN:        %d  ← Same value! No positive equivalent!\n", -min_val);
    printf("abs(INT_MIN):    %d  ← Undefined behavior in C!\n", abs(min_val));

    return 0;
}
EOF

gcc -g -o twos_comp twos_comp.c
./twos_comp

# See the NEG instruction in GDB:
gdb ./twos_comp
(gdb) disassemble main
# Look for the 'neg' instruction
(gdb) break main
(gdb) run
(gdb) stepi  # Step until you reach the neg instruction
(gdb) info registers eax eflags
(gdb) stepi  # Execute neg
(gdb) info registers eax eflags
```

---

### Lab 5: Timing Side Channel Demo (Arithmetic Timing)

```bash
cat > timing_arith.c << 'EOF'
#include <stdio.h>
#include <time.h>
#include <stdint.h>

// Measure how long an operation takes
#define ITERATIONS 100000000

int main() {
    volatile uint64_t a = 123456789ULL;
    volatile uint64_t b = 987654321ULL;
    volatile uint64_t result;
    clock_t start, end;

    // Addition timing
    start = clock();
    for (int i = 0; i < ITERATIONS; i++) result = a + b;
    end = clock();
    printf("ADD:  %ld cycles\n", end - start);

    // Multiplication timing
    start = clock();
    for (int i = 0; i < ITERATIONS; i++) result = a * b;
    end = clock();
    printf("MUL:  %ld cycles\n", end - start);

    // Division timing (typically slowest)
    start = clock();
    for (int i = 0; i < ITERATIONS; i++) result = a / b;
    end = clock();
    printf("DIV:  %ld cycles\n", end - start);

    // Increment timing
    start = clock();
    for (int i = 0; i < ITERATIONS; i++) result = a + 1;
    end = clock();
    printf("INC:  %ld cycles\n", end - start);

    printf("\nNote: If attacker can measure timing differences,\n");
    printf("they can infer which operations are happening\n");
    printf("(e.g., is bit N of the secret key 0 or 1?)\n");

    return 0;
}
EOF

gcc -O0 -o timing_arith timing_arith.c
./timing_arith
```

---

### Lab 6: Carry Flag Observation

```bash
cat > carry_demo.c << 'EOF'
#include <stdio.h>
#include <stdint.h>

int main() {
    uint8_t a = 0xFF;  // 255
    uint8_t b = 0x01;  // 1
    uint8_t sum = a + b;  // 256 → wraps to 0, carry generated!

    printf("0xFF + 0x01 = 0x%02X (decimal: %d)\n", sum, sum);
    printf("Expected carry = 1 (stored in CF flag)\n");
    printf("This is why ADC (Add with Carry) exists!\n");

    // Multi-byte addition demo (simulating 16-bit add with 8-bit registers)
    uint8_t low_a = 0xFF, high_a = 0x01;   // 0x01FF = 511
    uint8_t low_b = 0x01, high_b = 0x00;   // 0x0001 = 1

    uint16_t carry = 0;
    uint16_t low_sum = (uint16_t)low_a + low_b;
    carry = low_sum >> 8;  // carry bit
    uint8_t result_low  = low_sum & 0xFF;
    uint8_t result_high = high_a + high_b + carry;  // ADC equivalent

    printf("\n16-bit addition using 8-bit adds:\n");
    printf("0x%02X%02X + 0x%02X%02X = 0x%02X%02X\n",
           high_a, low_a, high_b, low_b, result_high, result_low);
    printf("= %d + %d = %d\n",
           (high_a<<8)|low_a, (high_b<<8)|low_b, (result_high<<8)|result_low);

    return 0;
}
EOF

gcc -g -o carry_demo carry_demo.c
./carry_demo

# See carry flag in GDB:
gdb ./carry_demo
(gdb) break main
(gdb) run
(gdb) stepi until add instruction
(gdb) info registers eflags
(gdb) stepi
(gdb) print ($eflags >> 0) & 1  # CF bit
```

---

## 12. Metasploitable2 Correlation

### Integer Overflow in Real Network Exploits

Many network protocol exploits on Metasploitable2 involve integer overflow in length fields:

#### 12.1 Samba (Integer Overflow in Protocol Parsing)

```bash
msfconsole
use exploit/multi/samba/usermap_script
set RHOSTS <metasploitable2_ip>
run

# Background: Samba has had many integer overflow bugs in parsing
# Windows/Samba protocol messages contain length fields
# If length × element_size overflows → heap buffer overflow
# The msf module handles the arithmetic for you
# But understanding WHY it works requires integer overflow knowledge
```

#### 12.2 PostgreSQL — Integer Handling

```bash
# Metasploitable2 runs PostgreSQL with default credentials
nmap -sV -p 5432 <target>

# Connect and test integer operations:
psql -h <target> -U postgres
postgres=# SELECT 2147483647 + 1;         -- Integer overflow in PostgreSQL!
postgres=# SELECT (-2147483648) / (-1);   -- Division overflow!
postgres=# SELECT 2147483647::integer * 2; -- Overflow error
```

#### 12.3 Manual Arithmetic Overflow Testing

```bash
# SSH into Metasploitable2 and test vulnerable C programs:
ssh msfadmin@<target>

# Find programs that take numeric input:
find / -perm -4000 2>/dev/null  # SUID binaries
ls -la /usr/bin/ | grep -v " root "

# Test with boundary values:
./program 2147483647      # INT_MAX
./program -1              # Negative (might bypass unsigned check)
./program 4294967295      # UINT_MAX
./program 0               # Zero (division by zero?)
```

---

## 13. Web Application Parallels

Arithmetic vulnerabilities appear throughout web applications too.

### 13.1 Price/Quantity Integer Overflow (Business Logic)

```python
# VULNERABLE backend code
def calculate_total(price, quantity):
    total = price * quantity  # integer overflow possible in some languages
    if total < 0:             # signed overflow check (wrong approach!)
        return error
    return total

# Attack: quantity = 2147483648 (2^31)
# price * quantity overflows → total becomes negative
# if total < 0 check is bypassed via overflow → free goods!
```

**Test on your site:**

```
POST /cart/add
  item_id=1
  quantity=2147483648    ← try INT_MAX + 1
  quantity=-1            ← try negative values
  quantity=0             ← try zero
```

### 13.2 Array Index Out of Bounds (Arithmetic Off-by-One)

```php
// VULNERABLE
$items = ['a', 'b', 'c'];  // indices 0, 1, 2
$index = $_GET['index'];
echo $items[$index];        // No bounds check!

// Attack: ?index=-1, ?index=3, ?index=9999
// PHP: returns NULL for out-of-bounds (not a crash)
// C: reads adjacent memory → information disclosure!
```

### 13.3 Floating Point Precision Errors

```javascript
// JavaScript:
0.1 + 0.2 === 0.3 // FALSE! (= 0.30000000000000004)

// Banking bug example:
let balance = 100.0
let withdrawal = 99.99
if (balance - withdrawal >= 0.01) {
  // might fail due to float error!
  // allow transaction
}
```

### 13.4 Overflow in Pagination

```sql
-- VULNERABLE: page * page_size can overflow
SELECT * FROM items
LIMIT :page_size
OFFSET (:page * :page_size)   -- huge page number → overflow → negative offset

-- Test: ?page=99999999&size=99999999
-- Some DBs return wrong data or crash
```

---

## 14. Tools Reference

### Static Analysis (Find Arithmetic Bugs in Code)

| Tool                    | Command                        | Purpose                                     |
| ----------------------- | ------------------------------ | ------------------------------------------- |
| `cppcheck`              | `cppcheck --enable=all file.c` | C/C++ integer overflow detection            |
| `flawfinder`            | `flawfinder file.c`            | Security-focused C analysis                 |
| `Clang Static Analyzer` | `scan-build gcc file.c`        | Deep arithmetic bug detection               |
| `Coverity`              | (commercial)                   | Enterprise-level integer overflow detection |
| `semgrep`               | `semgrep --config=r/c.lang`    | Pattern-based code analysis                 |

### Runtime Detection

| Tool                       | Command                    | Purpose                       |
| -------------------------- | -------------------------- | ----------------------------- |
| AddressSanitizer           | `gcc -fsanitize=address`   | Heap/stack overflow detection |
| UndefinedBehaviorSanitizer | `gcc -fsanitize=undefined` | Integer overflow detection    |
| IntegerSanitizer           | `gcc -fsanitize=integer`   | All integer issues            |
| Valgrind                   | `valgrind ./binary`        | Memory error detection        |

```bash
# Compile with ALL sanitizers for testing:
gcc -g -fsanitize=address,undefined,integer -o safe_build program.c
./safe_build

# UBSan will report:
# runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

### Assembly Analysis

```bash
# See arithmetic instructions in a binary:
objdump -d ./binary | grep -E "add|sub|mul|div|inc|dec|neg|adc|sbb"

# Disassemble specific function:
objdump -d ./binary | awk '/^.*<functionname>:$/,/^$/'

# Use radare2 for interactive analysis:
r2 ./binary
[0x...]> aaa        # analyze all
[0x...]> s main     # seek to main
[0x...]> pdf        # print disassembly of function
[0x...]> /ad add    # find all ADD instructions
```

---

## 15. Quick Reference Summary

### Arithmetic Instructions Cheat Sheet

```
Instruction  | Operation              | Flags Affected
-------------|------------------------|------------------
ADD dst, src | dst = dst + src        | CF, OF, ZF, SF, PF, AF
SUB dst, src | dst = dst - src        | CF, OF, ZF, SF, PF, AF
MUL src      | [E]DX:[E]AX = EAX*src  | CF, OF (others undefined)
IMUL src     | Signed multiply        | CF, OF (others undefined)
DIV src      | EAX = EDX:EAX/src      | All undefined
             | EDX = remainder        |
INC dst      | dst = dst + 1          | OF, ZF, SF, PF, AF (NOT CF!)
DEC dst      | dst = dst - 1          | OF, ZF, SF, PF, AF (NOT CF!)
ADC dst, src | dst = dst + src + CF   | CF, OF, ZF, SF, PF, AF
SBB dst, src | dst = dst - src - CF   | CF, OF, ZF, SF, PF, AF
NEG dst      | dst = -dst = ~dst + 1  | CF, OF, ZF, SF, PF, AF
CMP dst, src | dst - src (flags only) | CF, OF, ZF, SF, PF, AF
```

### Security Vulnerability Quick Map

```
Arithmetic Concept          → Vulnerability Class
──────────────────────────────────────────────────────────
Addition overflow            Integer Overflow → Buffer Overflow
Unsigned/signed confusion    Type Confusion → Security Bypass
Division by zero             Denial of Service (DoS)
Off-by-one (±1 error)        Off-by-One → Heap/Stack Corruption
Carry neglect (multi-byte)   Authentication Bypass
NEG of INT_MIN              Undefined Behavior → Crash / Exploit
Multiplication overflow      Heap Allocation Undersize
Timing of arithmetic ops     Timing Side Channel (Spectre, RSA timing)
INC vs ADD (CF difference)   Logic Error in Flag-dependent Code
Float precision error        Business Logic Bypass
```

### Formulas

```
Two's complement negation:   -N = ~N + 1
Overflow range (signed):     -2^(n-1)  to  2^(n-1) - 1
Overflow range (unsigned):   0  to  2^n - 1

Multiplication with overflow:
  a * b > 2^n - 1  →  result = (a * b) mod 2^n

Detecting overflow before it happens (safe check):
  if (a > UINT_MAX / b) { /* overflow! */ }   instead of: if (a*b > UINT_MAX)
```

---

## Further Study Path

### Next Architecture Topics

- [ ] Logical Instructions (AND, OR, NOT, XOR) and their security uses
- [ ] Shift Instructions (SHL, SHR, SAR) — used in crypto and exploits
- [ ] The full Instruction Cycle (Fetch-Decode-Execute in depth)
- [ ] Addressing Modes (immediate, direct, indirect, indexed)
- [ ] Floating Point Unit (FPU) and IEEE 754 standard

### Security Topics to Practice

- [ ] Write and exploit an integer overflow vulnerability (your own VM)
- [ ] Complete a CTF challenge involving integer overflow (picoCTF)
- [ ] Study CVE-2021-3156 (sudo integer overflow, real CVE)
- [ ] Study CVE-2018-10872 (Linux kernel integer overflow)
- [ ] Learn AddressSanitizer and UBSanitizer — use them on every C project
- [ ] Read: "Integer Overflow" chapter in "The Art of Software Security Assessment"

---

_Notes compiled for Cybersecurity Department | Computer Architecture Course_
_All practical exercises are to be conducted only on owned systems or authorized environments_
