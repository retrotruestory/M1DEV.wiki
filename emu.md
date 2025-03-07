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
We are developing a comprehensive emulator for the Magic-1 processor architecture. The emulator includes CPU emulation, memory management, peripheral devices (UART and IDE/CF), and a Qt-based graphical debugging interface.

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
│   │   ├── cpu.cpp           [COMPLETED]
│   │   ├── device.cpp        [COMPLETED]
│   │   ├── ide_device.cpp    [NOT STARTED]
│   │   ├── main.cpp          [NOT STARTED]
│   │   ├── memory.cpp        [NOT STARTED]
│   │   ├── system.cpp        [COMPLETED]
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

- **Header Files**: 8/8 complete (100%)
- **Core Implementation Files**: 3/7 complete (~43%)
- **GUI Implementation**: 0/1 complete (0%)
- **Build System**: 0/1 complete (0%)
- **Resources**: 0/3 complete (0%)

**Overall Project Completion**: Approximately 60%

## Next Steps

1. **Implement Memory Subsystem**:
   - Complete `memory.cpp` with memory access, virtual memory translation, and device mapping functionality
   - This is critical as the memory system is the foundation for all device interaction

2. **Implement Peripheral Devices**:
   - Implement `ide_device.cpp` for CF/IDE storage device
   - Implement `uart_device.cpp` for serial communication
   - These will enable I/O capabilities for the emulated system

3. **Create Main Program Entry Point**:
   - Implement `main.cpp` to create the system instance and launch the GUI
   - Handle command-line arguments and initialization settings

4. **Create GUI Implementation**:
   - Implement `main_window.cpp` with all the UI functionality defined in the header
   - Connect the UI to the emulator core components

5. **Set Up Build System**:
   - Create `CMakeLists.txt` with proper dependencies and Qt integration
   - Ensure cross-platform compatibility for the build process

6. **Create or Obtain Resources**:
   - Boot ROM image for system initialization
   - Microcode binary for the CPU
   - Test disk images for development and testing

The project has a solid foundation with a well-designed architecture and clean separation of components. With the core system coordinator and CPU implementation complete, we are now ready to implement the memory subsystem and peripheral devices to make the emulator functional.