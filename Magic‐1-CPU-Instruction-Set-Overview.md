# Magic-1 CPU Instruction Set Overview

## Registers
The Magic-1 architecture features the following visible registers:

| Register | Description |
|----------|-------------|
| **A**    | Accumulator. Addressable as 8 or 16 bits. Implied target for most operations. |
| **B**    | General load/store base register and source operand for ALU operations. |
| **C**    | Special-purpose count register for block moves and variable shifts. |
| **MSW**  | Machine Status Word. Contains flags: Carry, Zero, Sign, Overflow, Mode, Paging, Interrupts. |
| **DP**   | Global data pointer. Base register for most data references. |
| **SP**   | Stack pointer (16-bit pushes/pops). |
| **SSP**  | Supervisor stack pointer used in supervisor mode. |
| **PC**   | Program Counter. |
| **PTB**  | Page Table Base for current process in user mode. |

## Addressing Modes

| Mode | Description | Example |
|------|-------------|---------|
| **Register Indirect with offset** | Offset from register | `uint8(A)`, `uint8(B)` |
| **Frame local with offset** | Stack-relative addressing | `uint8(SP)`, `uint16(SP)` |
| **Global with offset** | Global variable addressing | `uint16(DP)` |
| **Immediate** | Immediate value | `(PC++)` |
| **Push** | Stack push | `(--SP)` |
| **Pop** | Stack pop | `(SP++)` |

## Instruction Set

### Data Transfer Instructions
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x10-0x17 | `LD.8` | 8-bit load (various addressing modes) |
| 0x18-0x1F | `LD.16` | 16-bit load (various addressing modes) |
| 0x78 | `LD.8 A,#u8` | Load 8-bit immediate to A |
| 0x79 | `LD.8 B,#u8` | Load 8-bit immediate to B |
| 0x7C | `LD.16 A,#u16` | Load 16-bit immediate to A |
| 0x7D | `LD.16 B,#u16` | Load 16-bit immediate to B |
| 0xD0-0xD7 | `ST.8` | 8-bit store (various addressing modes) |
| 0xD8-0xDF | `ST.16` | 16-bit store (various addressing modes) |

### Stack Operations
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x02 | `PUSH C` | Push C register onto stack |
| 0x03 | `PUSH PC` | Push PC onto stack |
| 0x04 | `PUSH DP` | Push DP onto stack |
| 0x06 | `PUSH A` | Push A onto stack |
| 0x07 | `PUSH B` | Push B onto stack |
| 0x09 | `POP MSW` | Pop to MSW register |
| 0x0A | `POP C` | Pop to C register |
| 0x0B | `POP PC` | Pop to PC register |
| 0x0C | `POP DP` | Pop to DP register |
| 0x0D | `POP SP` | Pop to SP register |
| 0x0E | `POP A` | Pop to A register |
| 0x0F | `POP B` | Pop to B register |

### ALU Operations
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x20-0x27 | `SUB.8` | 8-bit subtract (various addressing modes) |
| 0x28-0x2F | `SUB.16` | 16-bit subtract (various addressing modes) |
| 0x30-0x37 | `ADD.8` | 8-bit add (various addressing modes) |
| 0x38-0x3F | `ADD.16` | 16-bit add (various addressing modes) |
| 0x50-0x57 | `OR.8` | 8-bit OR (various addressing modes) |
| 0x58-0x5F | `OR.16` | 16-bit OR (various addressing modes) |
| 0x60-0x67 | `AND.8` | 8-bit AND (various addressing modes) |
| 0x68-0x6F | `AND.16` | 16-bit AND (various addressing modes) |
| 0xC7 | `XOR.16 A,B` | 16-bit XOR of B with A |

### Branch Instructions
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x80 | `CALL #d16` | Call subroutine |
| 0x83 | `BR #d16` | Branch to PC-relative address |
| 0x89 | `BR.EQ #d16` | Branch if equal |
| 0xA6 | `BR.LT #d16` | Branch if less than |
| 0xB5 | `BR.LE #d16` | Branch if less or equal |
| 0xBE | `BR.GT #d16` | Branch if greater than |
| 0xC0 | `BR.GEU #d16` | Branch if greater or equal (unsigned) |
| 0xCF | `BR.LTU #d16` | Branch if less than (unsigned) |

### Register Transfer Instructions
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x92 | `COPY B,A` | Copy A to B |
| 0x9A | `COPY A,B` | Copy B to A |
| 0xB6 | `COPY DP,A` | Copy A to DP |
| 0xC8 | `COPY PTB,A` | Copy A to PTB (privileged) |
| 0xCA | `COPY MSW,A` | Copy A to MSW (privileged) |
| 0xCB | `COPY SP,A` | Copy A to SP |

### Shift Operations
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0xC2 | `SHL.16 A` | Shift A left by 1 bit |
| 0xC3 | `SHR.16 A` | Shift A right by 1 bit |
| 0xC4 | `SHL.16 B` | Shift B left by 1 bit |
| 0xC6 | `SHR.16 B` | Shift B right by 1 bit |
| 0xE6 | `VSHL.16 A` | Variable shift left (uses C) |
| 0xE7 | `VSHL.16 B` | Variable shift left (uses C) |
| 0xEE | `VSHR.16 A` | Variable shift right (uses C) |
| 0xEF | `VSHR.16 B` | Variable shift right (uses C) |

### System Instructions
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x00 | `HALT` | Halt processor |
| 0x3A | `SYSCALL #sys_num8` | System call |
| 0x8A | `RETI` | Return from interrupt |
| 0x8B | `TRAPO` | Trap operation |
| 0xE4 | `ENTER #fsize16` | Create stack frame |
| 0xE5 | `ENTER #fsize8` | Create stack frame (small) |
| 0x2E | `WCPTE A,(B)` | Write code page table entry (privileged) |
| 0xEC | `WDPTE A,(B)` | Write data page table entry (privileged) |

### Memory Operations
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0xE3 | `MEMCOPY4` | Copy 4 bytes between memory locations |
| 0xE8 | `MEMCOPY` | Copy block of memory (uses C as counter) |
| 0x6E | `STRCOPY` | Copy string (until null terminator) |

### Comparison Instructions
| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0x40-0x47 | `CMP.8` | 8-bit compare (various addressing modes) |
| 0x48-0x4F | `CMP.16` | 16-bit compare (various addressing modes) |
| 0x90-0x97 | `CMPB.EQ.8` | Compare and branch if equal (8-bit) |
| 0x98-0x9F | `CMPB.EQ.16` | Compare and branch if equal (16-bit) |
| 0xA0-0xA7 | `CMPB.LT.8` | Compare and branch if less than (8-bit) |
| 0xA8-0xAF | `CMPB.LT.16` | Compare and branch if less than (16-bit) |
| 0xB0-0xB7 | `CMPB.LE.8` | Compare and branch if less/equal (8-bit) |
| 0xB8-0xBF | `CMPB.LE.16` | Compare and branch if less/equal (16-bit) |
| 0xF0-0xF7 | `CMPB.NE.8` | Compare and branch if not equal (8-bit) |
| 0xF8-0xFF | `CMPB.NE.16` | Compare and branch if not equal (16-bit) |

This instruction set implements a one-address architecture with special emphasis on base-relative addressing for position-independent code, making it well-suited for the C programming language.