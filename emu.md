# Magic-1 Emulator Implementation Plan

Thank you for this detailed request. I understand you want to create a complete Magic-1 emulator with extensive features including microcode loading/editing, debugger, assembler, and C interpreter capabilities. The emulator should faithfully reproduce the original hardware behavior while providing modern development tools.

## Project Overview and Structure

Based on the Magic-1 documentation, I'll create a detailed plan that builds the system incrementally, focusing on core functionality first before adding advanced features.

### Project Structure

```
magic1-emulator/
├── src/                    # Source code
│   ├── core/               # Core emulation components
│   ├── gui/                # GUI implementation
│   ├── assembler/          # Assembler implementation
│   ├── debugger/           # Debugger tools
│   ├── compiler/           # C interpreter/compiler
│   └── utils/              # Utility functions
├── include/                # Header files
├── resources/              # ROM images, microcode files, etc.
├── docs/                   # Documentation
└── tests/                  # Unit tests
```

### Development Phases

1. **Core Emulation** (5 files) - Implement the basic CPU architecture, memory system, and bus structure
2. **Microcode Implementation** (3 files) - Load and execute microcode instructions
3. **I/O and Device Emulation** (4 files) - UART, IDE/CF, RTC, etc.
4. **Basic GUI** (3 files) - Simple display and control interface
5. **Boot Process** (2 files) - Boot ROM and CF image loading
6. **Debugger** (4 files) - Breakpoints, memory inspection, register monitoring
7. **Assembler** (3 files) - Magic-1 assembly language support
8. **C Interpreter** (5 files) - Simple C to assembly translation
9. **Advanced GUI Features** (4 files) - Microcode editor, integrated tools

## Phase 1: Core Architecture Implementation

Let's start with implementing the core architecture of Magic-1. The first file will be `magic1_types.h` to define all fundamental types needed for the emulator.

```cpp
#ifndef MAGIC1_TYPES_H
#define MAGIC1_TYPES_H

#include <cstdint>
#include <string>
#include <vector>
#include <map>
#include <functional>

namespace magic1 {

// Basic types
using Byte = uint8_t;
using Word = uint16_t;
using Address = uint32_t;  // 22-bit physical address space + device space

// Specific type for microinstruction
struct MicrocodeInstruction {
    uint8_t next;       // 8 bits - Next microinstruction address
    uint8_t latch : 4;  // 4 bits - Register to latch
    uint8_t lmar : 1;   // 1 bit - Latch MAR
    uint8_t lmdrlo : 1; // 1 bit - Latch low MDR
    uint8_t lmdrhi : 1; // 1 bit - Latch high MDR
    uint8_t emdrlo : 1; // 1 bit - Enable low MDR to drive bus
    uint8_t emdrhi : 1; // 1 bit - Enable high MDR to drive bus
    uint8_t priv : 1;   // 1 bit - Privileged instruction
    uint8_t lmode : 1;  // 1 bit - Latch mode bit
    uint8_t lpaging : 1;// 1 bit - Latch paging bit
    uint8_t misc : 4;   // 4 bits - Miscellaneous control
    uint8_t e_l : 4;    // 4 bits - Enable L bus
    uint8_t e_r : 2;    // 2 bits - Enable R bus
    uint8_t immval : 2; // 2 bits - Immediate value
    uint8_t aluop_size : 1; // 1 bit - ALU operation size
    uint8_t aluop : 2;  // 2 bits - ALU operation
    uint8_t carry : 1;  // 1 bit - Carry input
    uint8_t l_size : 1; // 1 bit - Latch size
    uint8_t br_sense : 1; // 1 bit - Branch sense
    uint8_t user_ptb : 1; // 1 bit - User page table base
    uint8_t code_ptb : 1; // 1 bit - Code page table
};

// CPU Registers
struct Registers {
    Word A;      // Accumulator
    Word B;      // B register
    Word C;      // Count register
    Word DP;     // Data pointer
    Word SP;     // Stack pointer
    Word SSP;    // System stack pointer
    Word TPC;    // Temporary PC (used during interrupts)
    Word PC;     // Program counter
    Word MAR;    // Memory address register
    Word MDR;    // Memory data register
    Word IR;     // Instruction register
    Word MSW;    // Machine status word
    Word PTB;    // Page table base

    // Status flags
    bool Z;      // Zero flag
    bool N;      // Negative flag
    bool C;      // Carry flag
    bool V;      // Overflow flag
    bool I;      // Interrupt enable flag
    bool M;      // Mode flag (supervisor/user)
    bool P;      // Paging enable flag
    
    // Constructor to initialize registers
    Registers() : 
        A(0), B(0), C(0), DP(0), SP(0), SSP(0), TPC(0), PC(0),
        MAR(0), MDR(0), IR(0), MSW(0), PTB(0),
        Z(false), N(false), C(false), V(false), I(false),
        M(false), P(false) {}
};

// Bus state
struct BusState {
    Word L;      // L bus
    Word R;      // R bus
    Word Z;      // Z bus
    bool driving_L;
    bool driving_R;
    bool driving_Z;
    
    BusState() : L(0), R(0), Z(0), driving_L(false), driving_R(false), driving_Z(false) {}
};

// Device interface type
using DeviceCallback = std::function<void(Address, Word, bool)>;

// Interrupt types
enum InterruptType {
    IRQ_NONE = 0,
    IRQ_TIMER = 1,
    IRQ_UART = 2,
    IRQ_IDE = 3,
    // Add other interrupt types as needed
};

// Memory access types for logging/debugging
enum MemoryAccessType {
    MEM_READ,
    MEM_WRITE,
    MEM_FETCH,
};

} // namespace magic1

#endif // MAGIC1_TYPES_H
```

This completes our first file. Next, we'll create the memory subsystem implementation which will handle the 22-bit physical address space, memory-mapped I/O, and paging.

# Magic-1 Emulator Project Status Report

## Project Overview
We are developing a full-featured emulator for the Magic-1 processor architecture. This emulator includes CPU emulation, memory management, peripheral devices (UART and IDE/CF), and a Qt-based graphical interface for debugging and system monitoring.

## Files and Folder Structure

```
/home/buzbee/workspace/M1Dev/m1emuV2/
├── include/
│   ├── cpu.h                 [COMPLETED]
│   ├── device.h              [COMPLETED]
│   ├── ide_device.h          [COMPLETED]
│   ├── magic1_types.h        [COMPLETED]
│   ├── memory.h              [COMPLETED]
│   ├── system.h              [COMPLETED]
│   ├── uart_device.h         [COMPLETED]
│   └── gui/
│       └── main_window.h     [COMPLETED]
├── src/
│   ├── core/
│   │   ├── cpu.cpp           [PARTIALLY COMPLETED]
│   │   ├── device.cpp        [PARTIALLY COMPLETED]
│   │   ├── ide_device.cpp    [PARTIALLY COMPLETED]
│   │   ├── main.cpp          [COMPLETED]
│   │   ├── memory.cpp        [NOT STARTED]
│   │   ├── system.cpp        [NOT STARTED]
│   │   └── uart_device.cpp   [NOT STARTED]
│   └── gui/
│       └── main_window.cpp   [NOT STARTED]
├── CMakeLists.txt            [NOT STARTED]
└── resources/
    ├── boot.rom              [NOT CREATED]
    ├── microcode.bin         [NOT CREATED]
    └── minix.img             [NOT CREATED]
```

## Project Completion Status

- **Header Files**: 100% complete
- **Core Implementation Files**: ~30% complete
- **GUI Implementation**: 0% complete
- **Build System**: 0% complete
- **Resources/Binary Files**: 0% complete
- **Testing**: 0% complete
- **Documentation**: 0% complete

**Overall Project Completion**: Approximately 35%

## Next Steps

1. **Complete Core Implementation Files**:
   - Finish `memory.cpp` with memory access and device mapping functionality
   - Implement `system.cpp` to coordinate all components
   - Complete `uart_device.cpp` for serial communication
   - Finish any remaining logic in `cpu.cpp` and `ide_device.cpp`

2. **GUI Implementation**:
   - Create `main_window.cpp` to implement the GUI functionality defined in the header
   - Focus on register display, memory view, and console I/O
   - Implement debugging features like breakpoints and watchpoints

3. **Build System**:
   - Create a CMakeLists.txt file to compile the project
   - Set up proper dependencies between components

4. **Create Required Binary Resources**:
   - Develop or obtain boot ROM code
   - Create microcode binary for the CPU
   - Set up a test disk image

5. **Testing and Quality Assurance**:
   - Develop unit tests for each component
   - Create full system integration tests
   - Test with real Magic-1 programs/OS

The architecture of the emulator is robust and well-structured, with clean separation between different components. The next focus should be on implementing the core functionality in memory.cpp and system.cpp, which will allow the emulator to run basic programs.