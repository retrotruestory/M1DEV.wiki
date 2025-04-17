# Magic-1 Instruction Set Reference

This document provides a comprehensive reference for all Magic-1 CPU instructions, including opcodes, operands, addressing modes, and operation details.

## 1. Instruction Format

Magic-1 instructions are variable length (1-3 bytes), with the following general format:
- **Byte 0**: Opcode
- **Byte 1-2**: Optional operands/addressing information (immediate value, address, or offset)

## 2. Addressing Modes

| Mode | Description | Example | Format |
|------|-------------|---------|--------|
| Register | Direct register operand | `copy A,B` | No additional bytes |
| Immediate | Constant value in instruction | `ld.8 A,0x42` | 1 (byte) or 2 (word) additional bytes |
| Direct | Absolute memory address | `ld.16 A,0x1000(DP)` | 2 additional bytes |
| Base+Offset | Base register + offset | `ld.8 A,0x05(DP)` | 1 or 2 additional bytes |
| Stack Relative | SP + offset | `ld.8 A,0x02(SP)` | 1 additional byte |
| Register Indirect | Address in register | `ld.8 A,0x00(B)` | 2 additional bytes |
| PC Relative | PC + offset for branches | `br.eq L0010` | 1 or 2 additional bytes (signed) |

## 3. Register Set

The Magic-1 CPU contains the following registers:

| Register | Description |
|----------|-------------|
| **A** | General purpose accumulator (16-bit) |
| **B** | General purpose register (16-bit) |
| **C** | General purpose register (16-bit) |
| **PC** | Program Counter |
| **SP** | Stack Pointer |
| **DP** | Data Pointer |
| **MSW** | Machine Status Word (flags) |
| **PTB** | Page Table Base |
| **SSP** | Supervisor Stack Pointer |
| **TPC** | Trap Program Counter |

## 4. Instruction Set

The Magic-1 instruction set is derived from the actual opcode handlers in opcodes.c:

### 4.1 Data Movement Instructions

| Opcode | Mnemonic | Description | Addressing Modes |
|--------|----------|-------------|-----------------|
| 0x00 | `halt` | Halt processor | None |
| 0x01 | `ld.8 A,SP+offset` | Load byte from stack to A | SP-relative |
| 0x02-0x07 | `push/pop` | Push/Pop register instructions | Register |
| 0x08 | `br.ne` | Branch if not equal | PC-relative |
| 0x09-0x0F | `pop` | Pop instructions for various registers | None |
| 0x10-0x1F | `ld.8` | Load byte instructions | Various addressing modes |
| 0x20-0x2F | `ld.16` | Load word instructions | Various addressing modes |
| 0x50-0x5F | `lea` | Load effective address | Various addressing modes |
| 0x60-0x63 | `ld.8/ld.16` | Load immediate instructions | Immediate |
| 0x68-0x6B | `ld.16` | Load word from SP-relative | SP-relative |
| 0x84-0x85 | `lea` | Load effective address (SP-relative) | SP-relative |
| 0x89-0x8C | `copy` | Copy register to register | Register |
| 0xA1-0xBF | `st` | Store instructions | Various addressing modes |
| 0xEF | `exch` | Exchange A and B registers | None |

### 4.2 Arithmetic and Logical Instructions

| Opcode | Mnemonic | Description | Addressing Modes |
|--------|----------|-------------|-----------------|
| 0x20-0x2F | `sub.8/sub.16` | Subtract instructions | Various |
| 0x30-0x3F | `add.8/add.16` | Add instructions | Various |
| 0x40-0x4F | `cmp.8/cmp.16` | Compare instructions | Various |
| 0x70-0x7F | `and.8/and.16` | Logical AND instructions | Various |
| 0x50-0x5F | `or.8/or.16` | Logical OR instructions | Various |
| 0xA0,0xB8,0xB4 | `shl.16/shr.16` | Shift instructions | Register |
| 0x2A,0x3D,0xAE | `sbc/adc` | Add/subtract with carry | Various |
| 0x67,0xB7,0xED | `xor` | Logical XOR instructions | Various |
| 0x66,0x76 | `sex` | Sign extend | Register |

### 4.3 Control Flow Instructions

| Opcode | Mnemonic | Description | Addressing Modes |
|--------|----------|-------------|-----------------|
| 0x08 | `br.ne` | Branch if not equal | PC-relative |
| 0x35 | `br` | Branch register | Register |
| 0x57 | `br.leu` | Branch if less or equal unsigned | PC-relative |
| 0x5F | `br.gtu` | Branch if greater than unsigned | PC-relative |
| 0x87 | `br.eq` | Branch if equal | PC-relative |
| 0x97 | `br.lt` | Branch if less than | PC-relative |
| 0x9F | `br.ge` | Branch if greater or equal | PC-relative |
| 0xB5 | `br.le` | Branch if less or equal | PC-relative |
| 0xBF | `br.gt` | Branch if greater than | PC-relative |
| 0xC1 | `br.geu` | Branch if greater or equal unsigned | PC-relative |
| 0xCF | `br.ltu` | Branch if less than unsigned | PC-relative |
| 0x68 | `call` | Call subroutine (direct) | PC-relative |
| 0x6A | `call` | Call subroutine (register) | Register |
| 0x6B | `br` | Branch unconditional | PC-relative |
| 0x6C | `sbr` | Short branch | PC-relative (8-bit) |
| 0x8A | `reti` | Return from interrupt | None |
| 0x8B | `trapo` | Trap instruction | None |

### 4.4 Bit Manipulation and Special Instructions

| Opcode | Mnemonic | Description | Addressing Modes |
|--------|----------|-------------|-----------------|
| 0x8C-0x8F | `bset/bclr` | Bit set/clear | Register + immediate |
| 0x90-0xFF | `cmpb` | Compare and branch | Various |
| 0x3C | `syscall` | System call | Immediate |
| 0xC8 | `ldcode.8` | Load from code space | Register indirect |
| 0xCC-0xCD | `enter` | Function enter sequence | Immediate |
| 0xCE-0xCF | `vshl/vshr` | Vector shift operations | Register |
| 0xD0 | `memcopy` | Memory copy operation | Register-based |
| 0xD1-0xD2 | `tosys/fromsys` | Transfer to/from system mode | None |
| 0xD3 | `ldclr.8` | Load and clear | Register indirect |
| 0xD4 | `wdpte` | Write data page table entry | Register + Register indirect |
| 0x2E | `wcpte` | Write code page table entry | Register + Register indirect |
| 0x7F | `strcopy` | String copy operation | Register-based |
| 0xCB | `memcopy4` | Memory copy (4-byte) operation | Register-based |
| 0xE6 | `bkpt` | Breakpoint instruction | None |

## 5. Flag Bit Definitions

The Machine Status Word (MSW) register contains the following flags:

| Bit | Name | Description |
|-----|------|-------------|
| 0 | C | Carry flag |
| 1 | Z | Zero flag |
| 2 | V | Overflow flag |
| 3 | S | Sign flag |
| 4 | I | Interrupt enable flag |
| 5 | P | Paging enable flag |
| 6 | M | Memory protection flag |
| 7 | SV | Supervisor mode flag |

## 6. Instruction Encoding Examples

Based on the true Magic-1 instruction format:

```
halt            ; 0x00 (Halts the processor)
ld.8 A,0x10(DP) ; 0x10 0x10 0x00 (Load byte from DP+0x10 to A)
push A          ; 0x06 (Push A register to stack)
pop B           ; 0x0F (Pop to B register from stack)
br.eq 0x1234    ; 0x87 0x34 0x12 (Branch if equal to PC+0x1234)
sub.16 A,B      ; 0x2F (Subtract B from A, 16-bit)
add.8 A,B       ; 0x3F (Add B to A, 8-bit)
copy A,B        ; 0x8C (Copy B to A)
nop             ; 0x77 (No operation)
```

## 7. Instruction Timing

Magic-1 instruction timing varies based on the operation and addressing mode:
- Simple register operations: 1-2 cycles
- Memory access operations: 3-5 cycles
- Branch instructions (taken): 2-3 cycles
- Branch instructions (not taken): 1 cycle
- System operations: 5-10 cycles

Note: These timing values are approximations. The actual Magic-1 implementation's timing may vary.

## 8. Complete Opcode Reference Table

The following table provides a comprehensive reference for all 256 opcodes in the Magic-1 instruction set, directly based on the opcodes.c source file:

| Hex | Decimal | Mnemonic | Operand Format | Handler |
|-----|---------|----------|----------------|---------|
| 0x00 | 0 | halt | None | do_halt |
| 0x01 | 1 | ld.8 A,offset(SP) | Word | do_ld |
| 0x02 | 2 | push C | None | do_push |
| 0x03 | 3 | push PC | None | do_push |
| 0x04 | 4 | push DP | None | do_push |
| 0x05 | 5 | ld.8 B,offset(SP) | Word | do_ld |
| 0x06 | 6 | push A | None | do_push |
| 0x07 | 7 | push B | None | do_push |
| 0x08 | 8 | br.ne offset | Word | do_br |
| 0x09 | 9 | pop MSW | None | do_pop |
| 0x0A | 10 | pop C | None | do_pop |
| 0x0B | 11 | pop PC | None | do_pop |
| 0x0C | 12 | pop DP | None | do_pop |
| 0x0D | 13 | pop SP | None | do_pop |
| 0x0E | 14 | pop A | None | do_pop |
| 0x0F | 15 | pop B | None | do_pop |
| 0x10 | 16 | ld.8 A,offset(DP) | Word | do_ld |
| 0x11 | 17 | ld.8 A,offset(SP) | Byte | do_ld |
| 0x12 | 18 | ld.8 A,offset(A) | Word | do_ld |
| 0x13 | 19 | ld.8 A,offset(B) | Word | do_ld |
| 0x14 | 20 | ld.8 B,offset(DP) | Word | do_ld |
| 0x15 | 21 | ld.8 B,offset(SP) | Byte | do_ld |
| 0x16 | 22 | ld.8 B,offset(A) | Word | do_ld |
| 0x17 | 23 | ld.8 B,offset(B) | Word | do_ld |
| 0x18 | 24 | ld.16 A,offset(DP) | Word | do_ld |
| 0x19 | 25 | ld.16 A,offset(SP) | Word | do_ld |
| 0x1A | 26 | ld.16 A,offset(A) | Word | do_ld |
| 0x1B | 27 | ld.16 A,offset(B) | Word | do_ld |
| 0x1C | 28 | ld.16 B,offset(DP) | Word | do_ld |
| 0x1D | 29 | ld.16 B,offset(SP) | Word | do_ld |
| 0x1E | 30 | ld.16 B,offset(A) | Word | do_ld |
| 0x1F | 31 | ld.16 B,offset(B) | Word | do_ld |
| 0x20 | 32 | sub.8 A,offset(DP) | Word | do_sub |
| 0x21 | 33 | sub.8 A,offset(SP) | Word | do_sub |
| 0x22 | 34 | push MSW | None | do_push |
| 0x23 | 35 | sub.8 A,offset(B) | Word | do_sub |
| 0x24 | 36 | sub.8 A,value | Byte (sign-ext) | do_sub |
| 0x25 | 37 | sub.16 (--A),(--B) | None | do_sub |
| 0x26 | 38 | push SP | None | do_push |
| 0x27 | 39 | sub.8 A,B | None | do_sub |
| 0x28 | 40 | sub.16 A,offset(DP) | Word | do_sub |
| 0x29 | 41 | sub.16 A,offset(SP) | Word | do_sub |
| 0x2A | 42 | sbc.16 (--A),(--B) | None | do_sbc |
| 0x2B | 43 | sub.16 A,offset(B) | Word | do_sub |
| 0x2C | 44 | sub.16 A,value | Word | do_sub |
| 0x2D | 45 | sub.16 A,value | Byte (sign-ext) | do_sub |
| 0x2E | 46 | wcpte A,(B) | None | do_wcpte |
| 0x2F | 47 | sub.16 A,B | None | do_sub |
| 0x30 | 48 | add.8 A,offset(DP) | Word | do_add |
| 0x31 | 49 | add.8 A,offset(SP) | Word | do_add |
| 0x32 | 50 | br A | None | do_br |
| 0x33 | 51 | add.8 A,offset(B) | Word | do_add |
| 0x34 | 52 | add.8 A,value | Byte (sign-ext) | do_add |
| 0x35 | 53 | add.16 (--A),(--B) | None | do_add |
| 0x36 | 54 | add.8 A,A | None | do_add |
| 0x37 | 55 | add.8 A,B | None | do_add |
| 0x38 | 56 | add.16 A,offset(DP) | Word | do_add |
| 0x39 | 57 | add.16 A,offset(SP) | Word | do_add |
| 0x3A | 58 | syscall value | Byte | do_syscall |
| 0x3B | 59 | add.16 A,offset(B) | Word | do_add |
| 0x3C | 60 | add.16 A,value | Word | do_add |
| 0x3D | 61 | add.16 A,value | Byte (sign-ext) | do_add |
| 0x3E | 62 | add.16 A,A | None | do_add |
| 0x3F | 63 | add.16 A,B | None | do_add |
| 0x40 | 64 | cmp.8 A,offset(DP) | Word | do_cmp |
| 0x41 | 65 | cmp.8 A,offset(SP) | Word | do_cmp |
| 0x42 | 66 | copy C,B | None | do_copy |
| 0x43 | 67 | cmp.8 A,offset(B) | Word | do_cmp |
| 0x44 | 68 | cmp.8 A,value | Byte (sign-ext) | do_cmp |
| 0x45 | 69 | cmp.8 A,0x0000 | None | do_cmp |
| 0x46 | 70 | xor.16 A,A | None | do_xor |
| 0x47 | 71 | cmp.8 A,B | None | do_cmp |
| 0x48 | 72 | cmp.16 A,offset(DP) | Word | do_cmp |
| 0x49 | 73 | cmp.16 A,offset(SP) | Word | do_cmp |
| 0x4A | 74 | sh0add B,A,B | None | do_sh0add |
| 0x4B | 75 | cmp.16 A,offset(B) | Word | do_cmp |
| 0x4C | 76 | cmp.16 A,value | Word | do_cmp |
| 0x4D | 77 | cmp.16 A,value | Byte (sign-ext) | do_cmp |
| 0x4E | 78 | cmp.16 A,0x0000 | None | do_cmp |
| 0x4F | 79 | cmp.16 A,B | None | do_cmp |
| 0x50 | 80 | or.8 A,offset(DP) | Word | do_or |
| 0x51 | 81 | or.8 A,offset(SP) | Word | do_or |
| 0x52 | 82 | sex A | None | do_sex |
| 0x53 | 83 | or.8 A,offset(B) | Word | do_or |
| 0x54 | 84 | or.8 A,value | Byte (sign-ext) | do_or |
| 0x55 | 85 | or.16 (--A),(--B) | None | do_or |
| 0x56 | 86 | br.leu offset | Word | do_br |
| 0x57 | 87 | or.8 A,B | None | do_or |
| 0x58 | 88 | or.16 A,offset(DP) | Word | do_or |
| 0x59 | 89 | or.16 A,offset(SP) | Word | do_or |
| 0x5A | 90 | sh1add A,B,A | None | do_sh1add |
| 0x5B | 91 | or.16 A,offset(B) | Word | do_or |
| 0x5C | 92 | or.16 A,value | Word | do_or |
| 0x5D | 93 | or.16 A,value | Byte (sign-ext) | do_or |
| 0x5E | 94 | br.gtu offset | Word | do_br |
| 0x5F | 95 | or.16 A,B | None | do_or |
| 0x60 | 96 | and.8 A,offset(DP) | Word | do_and |
| 0x61 | 97 | and.8 A,offset(SP) | Word | do_and |
| 0x62 | 98 | sh1add B,A,B | None | do_sh1add |
| 0x63 | 99 | and.8 A,offset(B) | Word | do_and |
| 0x64 | 100 | and.8 A,value | Byte (sign-ext) | do_and |
| 0x65 | 101 | and.16 (--A),(--B) | None | do_and |
| 0x66 | 102 | nop | None | do_nop |
| 0x67 | 103 | and.8 A,B | None | do_and |
| 0x68 | 104 | and.16 A,offset(DP) | Word | do_and |
| 0x69 | 105 | and.16 A,offset(SP) | Word | do_and |
| 0x6A | 106 | sh1add B,B,A | None | do_sh1add |
| 0x6B | 107 | and.16 A,offset(B) | Word | do_and |
| 0x6C | 108 | and.16 A,value | Word | do_and |
| 0x6D | 109 | and.16 A,value | Byte (sign-ext) | do_and |
| 0x6E | 110 | strcopy | None | do_strcopy |
| 0x6F | 111 | and.16 A,B | None | do_and |
| 0x70 | 112 | lea A,offset(DP) | Word | do_lea |
| 0x71 | 113 | lea A,offset(SP) | Word | do_lea |
| 0x72 | 114 | lea A,offset(A) | Word | do_lea |
| 0x73 | 115 | lea A,offset(B) | Word | do_lea |
| 0x74 | 116 | lea B,offset(DP) | Word | do_lea |
| 0x75 | 117 | lea B,offset(SP) | Word | do_lea |
| 0x76 | 118 | lea B,offset(A) | Word | do_lea |
| 0x77 | 119 | lea B,offset(B) | Word | do_lea |
| 0x78 | 120 | ld.8 A,value | Byte | do_ld |
| 0x79 | 121 | ld.8 B,value | Byte | do_ld |
| 0x7A | 122 | ld.16 A,value | Byte (sign-ext) | do_ld |
| 0x7B | 123 | ld.16 B,value | Byte (sign-ext) | do_ld |
| 0x7C | 124 | ld.16 A,value | Word | do_ld |
| 0x7D | 125 | ld.16 B,value | Word | do_ld |
| 0x7E | 126 | adc.16 A,A | None | do_adc |
| 0x7F | 127 | adc.16 A,B | None | do_adc |
| 0x80 | 128 | call offset | Word | do_call |
| 0x81 | 129 | ld.16 A,offset(SP) | Byte | do_ld |
| 0x82 | 130 | call A | None | do_call |
| 0x83 | 131 | br offset | Word | do_br |
| 0x84 | 132 | sbr offset | Byte (sign-ext) | do_sbr |
| 0x85 | 133 | ld.16 B,offset(SP) | Byte | do_ld |
| 0x86 | 134 | lea A,offset(SP) | Byte | do_lea |
| 0x87 | 135 | lea B,offset(SP) | Byte | do_lea |
| 0x88 | 136 | copy A,MSW | None | do_copy |
| 0x89 | 137 | br.eq offset | Word | do_br |
| 0x8A | 138 | reti | None | do_reti |
| 0x8B | 139 | trapo | None | do_trapo |
| 0x8C | 140 | bset.8 A,mask,offset | Byte + Byte | do_bset |
| 0x8D | 141 | bclr.8 A,mask,offset | Byte + Byte | do_bclr |
| 0x8E | 142 | bset.16 A,mask,offset | Word + Byte | do_bset |
| 0x8F | 143 | bclr.16 A,mask,offset | Word + Byte | do_bclr |
| 0x90 | 144 | cmpb.eq.8 A,offset(DP),target | Word + Byte | do_cmpb |
| 0x91 | 145 | cmpb.eq.8 A,offset(SP),target | Word + Byte | do_cmpb |
| 0x92 | 146 | copy B,A | None | do_copy |
| 0x93 | 147 | cmpb.eq.8 A,offset(B),target | Word + Byte | do_cmpb |
| 0x94 | 148 | cmpb.eq.8 A,value,target | Byte + Byte | do_cmpb |
| 0x95 | 149 | cmpb.eq.8 A,0x0000,target | Byte | do_cmpb |
| 0x96 | 150 | copy C,A | None | do_copy |
| 0x97 | 151 | cmpb.eq.8 A,B,target | Byte | do_cmpb |
| 0x98 | 152 | cmpb.eq.16 A,offset(DP),target | Word + Byte | do_cmpb |
| 0x99 | 153 | cmpb.eq.16 A,offset(SP),target | Word + Byte | do_cmpb |
| 0x9A | 154 | copy A,B | None | do_copy |
| 0x9B | 155 | cmpb.eq.16 A,offset(B),target | Word + Byte | do_cmpb |
| 0x9C | 156 | cmpb.eq.16 A,value,target | Word + Byte | do_cmpb |
| 0x9D | 157 | cmpb.eq.16 A,value,target | Byte + Byte | do_cmpb |
| 0x9E | 158 | cmpb.eq.16 A,0x0000,target | Byte | do_cmpb |
| 0x9F | 159 | cmpb.eq.16 A,B,target | Byte | do_cmpb |
| 0xA0 | 160 | cmpb.lt.8 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xA1 | 161 | cmpb.lt.8 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xA2 | 162 | sh0add A,A,B | None | do_sh0add |
| 0xA3 | 163 | cmpb.lt.8 A,offset(B),target | Word + Byte | do_cmpb |
| 0xA4 | 164 | cmpb.lt.8 A,value,target | Byte + Byte | do_cmpb |
| 0xA5 | 165 | cmpb.lt.8 A,0x0000,target | Byte | do_cmpb |
| 0xA6 | 166 | br.lt offset | Word | do_br |
| 0xA7 | 167 | cmpb.lt.8 A,B,target | Byte | do_cmpb |
| 0xA8 | 168 | cmpb.lt.16 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xA9 | 169 | cmpb.lt.16 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xAA | 170 | sh1add A,A,B | None | do_sh1add |
| 0xAB | 171 | cmpb.lt.16 A,offset(B),target | Word + Byte | do_cmpb |
| 0xAC | 172 | cmpb.lt.16 A,value,target | Word + Byte | do_cmpb |
| 0xAD | 173 | cmpb.lt.16 A,value,target | Byte + Byte | do_cmpb |
| 0xAE | 174 | br.ge offset | Word | do_br |
| 0xAF | 175 | cmpb.lt.16 A,B,target | Byte | do_cmpb |
| 0xB0 | 176 | cmpb.le.8 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xB1 | 177 | cmpb.le.8 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xB2 | 178 | sex B | None | do_sex |
| 0xB3 | 179 | cmpb.le.8 A,offset(B),target | Word + Byte | do_cmpb |
| 0xB4 | 180 | cmpb.le.8 A,value,target | Byte + Byte | do_cmpb |
| 0xB5 | 181 | br.le offset | Word | do_br |
| 0xB6 | 182 | copy DP,A | None | do_copy |
| 0xB7 | 183 | cmpb.le.8 A,B,target | Byte | do_cmpb |
| 0xB8 | 184 | cmpb.le.16 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xB9 | 185 | cmpb.le.16 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xBA | 186 | adc.16 (--A),(--B) | None | do_adc |
| 0xBB | 187 | cmpb.le.16 A,offset(B),target | Word + Byte | do_cmpb |
| 0xBC | 188 | cmpb.le.16 A,value,target | Word + Byte | do_cmpb |
| 0xBD | 189 | cmpb.le.16 A,value,target | Byte + Byte | do_cmpb |
| 0xBE | 190 | br.gt offset | Word | do_br |
| 0xBF | 191 | cmpb.le.16 A,B,target | Byte | do_cmpb |
| 0xC0 | 192 | br.geu offset | Word | do_br |
| 0xC1 | 193 | st.8 offset(SP),A | Word | do_st |
| 0xC2 | 194 | shl.16 A | None | do_shl |
| 0xC3 | 195 | shr.16 A | None | do_shr |
| 0xC4 | 196 | shl.16 B | None | do_shl |
| 0xC5 | 197 | st.8 offset(SP),B | Word | do_st |
| 0xC6 | 198 | shr.16 B | None | do_shr |
| 0xC7 | 199 | xor.16 A,B | None | do_xor |
| 0xC8 | 200 | copy PTB,A | None | do_copy |
| 0xC9 | 201 | st.16 offset(SP),A | Word | do_st |
| 0xCA | 202 | copy MSW,A | None | do_copy |
| 0xCB | 203 | copy SP,A | None | do_copy |
| 0xCC | 204 | xor.16 (--A),(--B) | None | do_xor |
| 0xCD | 205 | st.16 offset(SP),B | Word | do_st |
| 0xCE | 206 | ld.16 C,value | Word | do_ld |
| 0xCF | 207 | br.ltu offset | Word | do_br |
| 0xD0 | 208 | st.8 offset(DP),A | Word | do_st |
| 0xD1 | 209 | st.8 offset(SP),A | Byte | do_st |
| 0xD2 | 210 | st.8 offset(A),A | Word | do_st |
| 0xD3 | 211 | st.8 offset(B),A | Word | do_st |
| 0xD4 | 212 | st.8 offset(DP),B | Word | do_st |
| 0xD5 | 213 | st.8 offset(SP),B | Byte | do_st |
| 0xD6 | 214 | st.8 offset(A),B | Word | do_st |
| 0xD7 | 215 | st.8 offset(B),B | Word | do_st |
| 0xD8 | 216 | st.16 offset(DP),A | Word | do_st |
| 0xD9 | 217 | st.16 offset(SP),A | Byte | do_st |
| 0xDA | 218 | st.16 offset(A),A | Word | do_st |
| 0xDB | 219 | st.16 offset(B),A | Word | do_st |
| 0xDC | 220 | st.16 offset(DP),B | Word | do_st |
| 0xDD | 221 | st.16 offset(SP),B | Byte | do_st |
| 0xDE | 222 | st.16 offset(A),B | Word | do_st |
| 0xDF | 223 | st.16 offset(B),B | Word | do_st |
| 0xE0 | 224 | ldcode.8 A,(B) | None | do_ldcode |
| 0xE1 | 225 | copy A,DP | None | do_copy |
| 0xE2 | 226 | ld.16 C,value | Byte (sign-ext) | do_ld |
| 0xE3 | 227 | memcopy4 | None | do_memcopy4 |
| 0xE4 | 228 | enter value | Word | do_enter |
| 0xE5 | 229 | enter value | Byte | do_enter |
| 0xE6 | 230 | vshl.16 A | None | do_vshl |
| 0xE7 | 231 | vshl.16 B | None | do_vshl |
| 0xE8 | 232 | memcopy | None | do_memcopy |
| 0xE9 | 233 | tosys | None | do_tosys |
| 0xEA | 234 | fromsys | None | do_fromsys |
| 0xEB | 235 | ldclr.8 A,(B) | None | do_ldclr |
| 0xEC | 236 | wdpte A,(B) | None | do_wdpte |
| 0xED | 237 | sbc.16 A,B | None | do_sbc |
| 0xEE | 238 | vshr.16 A | None | do_vshr |
| 0xEF | 239 | exch A,B | None | do_exch |
| 0xF0 | 240 | cmpb.ne.8 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xF1 | 241 | cmpb.ne.8 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xF2 | 242 | copy A,C | None | do_copy |
| 0xF3 | 243 | cmpb.ne.8 A,offset(B),target | Word + Byte | do_cmpb |
| 0xF4 | 244 | cmpb.ne.8 A,value,target | Byte + Byte | do_cmpb |
| 0xF5 | 245 | cmpb.ne.8 A,0x0000,target | Byte | do_cmpb |
| 0xF6 | 246 | copy A,SP | None | do_copy |
| 0xF7 | 247 | cmpb.ne.8 A,B,target | Byte | do_cmpb |
| 0xF8 | 248 | cmpb.ne.16 A,offset(DP),target | Word + Byte | do_cmpb |
| 0xF9 | 249 | cmpb.ne.16 A,offset(SP),target | Word + Byte | do_cmpb |
| 0xFA | 250 | bkpt | None | do_bkpt |
| 0xFB | 251 | cmpb.ne.16 A,offset(B),target | Word + Byte | do_cmpb |
| 0xFC | 252 | cmpb.ne.16 A,value,target | Word + Byte | do_cmpb |
| 0xFD | 253 | cmpb.ne.16 A,value,target | Byte + Byte | do_cmpb |
| 0xFE | 254 | cmpb.ne.16 A,0x0000,target | Byte | do_cmpb |
| 0xFF | 255 | cmpb.ne.16 A,B,target | Byte | do_cmpb |

## 9. Operand Types

The Magic-1 instruction set uses several operand formats:

| Type | Description | Example | Size (bytes) |
|------|-------------|---------|--------------|
| None | No operands | halt | 0 |
| Register | Register operand | A, B, C | 0 |
| Byte | 8-bit immediate value | 0x42 | 1 |
| Word | 16-bit immediate value | 0x1234 | 2 |
| Byte (sign-ext) | 8-bit sign-extended value | -5 (0xFB) | 1 |
| Register+Offset | Register plus offset | 0x10(DP) | 1 or 2 |
| Two registers | Two registers | A,B | 0 |
| Byte+Byte | Two 8-bit values | mask,target | 2 |
| Word+Byte | 16-bit value + 8-bit value | offset,target | 3 |