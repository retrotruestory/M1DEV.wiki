# Critical Technical Details for Magic-1 Programmers

## 1. Architecture Fundamentals

### Core Specifications
- **16-bit architecture** with big-endian byte order
- **Three primary registers**: `a`, `b`, `c` (general purpose)
- **Special registers**: `dp` (data pointer), `sp` (stack pointer), `pc` (program counter), `msw` (machine status word/flags), `ptb` (page table base)
- **Page size**: 2048 bytes (2KB)
- **Stack**: Grows downward, typically initialized at 0x8000
- **Machine ID**: 76 (defined as `MAGIC1` in system headers)

### Memory Management
- **Memory Model**: Segmented with separate code and data spaces
- **Virtual Memory**: Implemented through page tables (separate for code and data)
- **Protection Domains**: User vs. system space, with explicit cross-domain instructions
- **Page Table Management**: Uses `wdpte` and `wcpte` instructions for mapping
- **Protection Control**: MSW bit 0x80 toggles paging on/off

### Instruction Format
```assembly
operation.size  destination,source[,branch_target]
```
Examples:
```assembly
ld.8     a,0x23        ; 8-bit load immediate
add.16   a,b           ; 16-bit addition
cmpb.eq.8 a,b,label    ; Compare and branch if equal
```

### Addressing Modes
- **Immediate**: `ld.16 a,0x1234`
- **Register Indirect**: `ld.8 a,0(b)`
- **Base+Displacement**: `ld.16 a,44(b)`
- **Data Pointer Relative**: `ld.16 a,513(dp)`
- **PC-Relative**: `lea a,123(pc)`

### Flag Bits (MSW)
- **Z (0x1)**: Zero result
- **N (0x2)**: Negative result
- **C (0x4)**: Carry
- **V (0x8)**: Overflow
- **Paging Control**: 0x80 bit

## 2. Development Environment

### Compiler Toolchain
- **Native C Compiler**: `clcc` (Magic-1's native compiler)
- **Host C Compiler**: `gcc -m32` for cross-development
- **Assembler**: `m1_as` (host) / `as` (native)
- **Linker**: `m1_ld` (host) / `ld` (native)
- **Archiver**: `m1_ar` (host) / `ar` (native)
- **Library Indexer**: `m1_ranlib` (host) / `ranlib` (native)

### Object File Format
- **Format**: Modified a.out variant
- **Magic Numbers**:
  - `OMAGIC` (0x107): Object files/impure executables
  - `NMAGIC` (0x108): Pure executables
  - `ZMAGIC` (0x10B): Demand-paged executables
- **Header Flags**:
  - `A_EXEC` (0x10): Executable file
  - `A_SEP` (0x20): Separate I/D spaces
  - `A_PAL` (0x02): Page aligned

### Build Process
1. Compile: `clcc -c source.c` → object file
2. Link: `ld crt0.o objects... -lc -le crtn.o` → executable
3. Index libraries: `ar rc lib.a objects... && ranlib lib.a`
4. Inspect: `size`, `dis`, `header` to analyze binaries

### Cross-Development Workflow
- Host tools prefixed with `m1_` (e.g., `m1_as`, `m1_ld`)
- Byte-swapping required (Magic-1 is big-endian, most hosts are little-endian)
- 32-bit host compilation (`-m32`) for compatibility with Magic-1's memory model

## 3. Runtime Environment

### C Runtime Initialization
- **crt0.o**: Standard C runtime initialization
- **bcrt0.o**: Basic/minimal runtime (smaller footprint)
- **mcrt0.o**: Monitor-specific runtime (ROM boot)
- **xcrt0.o**: Extended runtime for bootloaders
- **crtn.o**: Runtime termination code

### Memory Layout
- **ROM**: Typically 0x0000-0x3FFF (16KB)
- **RAM**: Starting at 0x4000
- **Stack**: Typically at 0x8000, growing downward
- **Heap**: Follows program data section
- **Device I/O**: Memory mapped at high addresses (e.g., UART0 at 0xFFF0-0xFFF7)

### Calling Convention
- Arguments passed on stack
- Return values in register `a`
- Registers may need preservation across calls
- Stack frames created with `enter` instruction, format:
  ```assembly
  call    function     ; Push return address and jump
  enter   4           ; Create 4-byte stack frame
  ```

### Interrupt & Exception Handling
- 6 hardware interrupt levels (IRQ0-IRQ5)
- System call interface via interrupt mechanism
- Vector table initialized at program start
- Exceptions: overflow, privilege violation, breakpoint

## 4. Library Ecosystem

### Core Libraries
- **libc.a**: Standard C library
- **libm.a**: Math functions (must link with `-lm`)
- **libfp.a**: Software floating-point implementation
- **libe.a**: Extended/hardware-specific functions
- **libsys.a**: System call interfaces
- **libcurses.a**: Terminal manipulation
- **libd.a**: Debugging support
- **liby.a**: YACC parser support

### Key Library Features
- **Memory Allocator**: Uses boundary-tag design, 2-byte overhead per block
- **I/O System**: Standard POSIX file operations (open, close, read, write)
- **String Functions**: Optimized for 16-bit architecture
- **Floating Point**: Software implementation of IEEE-754 (no hardware FPU)
- **Terminal I/O**: POSIX/Minix compatible interface

### Critical Linking Details
```bash
# Proper linking order is crucial:
m1_ld crt0.o user_objects... -lspecialized -lc -lm -le crtn.o
```

- Runtime initialization (crt0.o) must come first
- User objects follow
- Libraries in order of dependence
- Runtime termination (crtn.o) comes last

## 5. System Interface

### System Call Mechanism
```c
_PROTOTYPE( int _syscall, (int who, int syscallnr, message *msgptr) );
```
- Message-passing architecture for IPC and system calls
- System servers:
  - MM (0): Memory manager
  - FS (1): File system
  - HARDWARE (-1): Hardware interaction
  - SYSTASK (-2): Internal system functions

### Error Handling
- Error codes use `_SIGN` prefix (`EIO` = `(_SIGN 5)`)
- Return -1 and set `errno` on errors
- Error messages in errno.h

### File System
- Minix-compatible filesystem (V1 and V2 formats)
- Directory Entries:
  - V7 format: 14-character filenames
  - Flexible format: Up to 60-character filenames
- File Limits:
  - Maximum 20 open files (`FOPEN_MAX`)
  - Standard POSIX file access flags (O_RDONLY, O_CREAT, etc.)

### Process Management
- Maximum 20 concurrent processes (`NR_PROCS`)
- System exit modes:
  ```c
  #define RBT_HALT     0  /* Halt system */
  #define RBT_REBOOT   1  /* Reboot system */
  #define RBT_PANIC    2  /* System panic */
  #define RBT_MONITOR  3  /* Return to monitor */
  #define RBT_RESET    4  /* Hard reset */
  ```

## 6. Development Tools

### Assembler (as/m1_as)
- Standard syntax with size-specific operations (`.8`/`.16` suffixes)
- Directives: `.cseg`, `.dseg`, `.defw`, `.defb`
- Produces object files for linking

### Archiver (ar/m1_ar)
- Creates and maintains `.a` library archives
- Standard Unix `ar` command set (d, r, q, t, p, m, x)
- Archive files must be indexed with `ranlib` before linking

### Profiler (profile/analyze)
- Sampling-based performance analysis
- Options:
  - `-f <program>`: Profile a command
  - `-p <pid>`: Attach to process
  - `-s`: Profile system processes
  - `-k`: Profile kernel
- `analyze` tool processes the profile data

### Disassembler (dis/m1_dis)
- Converts binaries back to assembly code
- Useful for debugging and code inspection
- Supports a.out format files

### Size Utility (size/m1_size)
- Displays section sizes of object/executable files
- Shows text, data, bss sizes in decimal and hex
- Essential for memory footprint optimization

### Strip Utility (strip/m1_strip)
- Removes symbol tables and relocation information
- Reduces executable size for deployment
- Use with caution: removes debugging information

### Header Utility (header/m1_header)
- Examines and modifies executable headers
- Can set/clear flags like separate I/D spaces

### Ranlib Utility (ranlib/m1_ranlib)
- Creates index for archive libraries (`.a` files)
- Must be run after modifying archives
- Essential for library symbol resolution

## 7. Programming Constraints and Best Practices

### Memory Efficiency
- Tight memory constraints require careful allocation
- Default heap increment only 1KB (`BRKSIZE`)
- Minimize stack usage in recursive functions
- Prefer static allocation for fixed-size structures

### Performance Optimization
- Use register operations where possible
- Leverage `lea` for pointer arithmetic
- Consider alignment for 16-bit operations
- Profile code to identify hotspots

### Cross-Platform Development
- Be aware of endianness differences (Magic-1 is big-endian)
- Use conditional compilation (`__MAGIC1__`) for platform-specific code
- Test on both host and native environments

### Debugging Techniques
- Use `libd.a` for advanced debugging support
- Generate memory maps with linker `-m` flag
- Preserve symbol information during development
- Consider using Debug macros that compile out in production

### Common Pitfalls
- Stack overflow (limited stack space)
- Unaligned 16-bit access causes errors
- Improper library linking order causes symbol resolution issues
- Missing `ranlib` on modified libraries
- Cross-domain memory access without proper instructions

## 8. Boot Process and System Programming

### Boot Sequence
1. ROM bootloader (0x0000) initializes hardware
2. Loads image from CF card based on boot table
3. Sets up memory paging and stack
4. Transfers control to loaded image via `reti`

### Monitor Environment
- Interactive command shell for hardware access
- Memory examination and modification
- Program execution control
- OS bootstrapping capability

### MILO (Minix Loader)
- Second-stage bootloader for Minix
- Filesystem access for loading kernel
- Custom runtime environment (`xcrt0.o`)
- Minix kernel typically loaded at 0x8000

### System Programming
- Hardware access via memory-mapped I/O
- Serial port access at 0xFFF0-0xFFF7
- IDE/CF access for storage
- Memory protection through page tables

---

This comprehensive reference covers the essential technical details that Magic-1 programmers need to understand for effective development. The Magic-1 architecture combines a 16-bit design with modern concepts like virtual memory and protection domains, presenting unique challenges and opportunities for efficient programming.