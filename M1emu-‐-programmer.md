
# Magic-1 Emulator: Technical Reference for Programmers

## Table of Contents
1. [Introduction](#1-introduction)
2. [Magic-1 Architecture](#2-magic-1-architecture)
3. [Emulator Design](#3-emulator-design)
4. [Core Components](#4-core-components)
5. [CPU Implementation](#5-cpu-implementation)
6. [Memory System](#6-memory-system)
7. [I/O Subsystem](#7-io-subsystem)
8. [Microcode Engine](#8-microcode-engine)
9. [Build System](#9-build-system)
10. [CF Card and Boot Process](#10-cf-card-and-boot-process)
11. [GUI Implementation](#11-gui-implementation)
12. [Testing Framework](#12-testing-framework)
13. [Implementation Status](#13-implementation-status)
14. [Known Issues](#14-known-issues)
15. [Future Enhancements](#15-future-enhancements)
16. [Developer Quick Reference](#16-developer-quick-reference)

## 1. Introduction

The Magic-1 Emulator project aims to create a cycle-accurate software emulation of Bill Buzbee's homebrew Magic-1 computer. The Magic-1 was built using 74-series TTL logic and features a 16-bit word size, a custom instruction set, and a unique microcode implementation. This document provides technical information required to understand, modify, and extend the emulator.

### Codebase Organization

The emulator is organized as a Qt-based C++ project with the following structure:

```
M1emu1/
├── src/
│   ├── core/           # Core emulation components
│   ├── gui/            # User interface components
│   ├── tools/          # Supporting tools and utilities
│   ├── utils/          # Helper classes and functions
│   └── main.cpp        # Application entry point
├── tests/              # Unit and integration tests
├── resources/          # PROM images, CF card images, etc.
├── docs/               # Documentation
└── CMakeLists.txt      # Build system configuration
```

### Core Design Principles

1. **Cycle Accuracy**: Emulation aims to be cycle-accurate where possible
2. **Modularity**: Components are segregated to allow independent testing and modification
3. **Debuggability**: Extensive logging and debugging facilities
4. **Extensibility**: Clear interfaces for adding new features

## 2. Magic-1 Architecture

### Overview

The Magic-1 is a 16-bit, microcoded CPU with the following key features:

- 16-bit data paths but 8-bit data bus
- 22-bit physical addressing with banking
- Custom RISC-like instruction set
- Memory-mapped I/O
- Hardware-enforced memory protection
- Three general-purpose registers (A, B, C)
- Supervisor/user modes
- Paging support
- Compact Flash (CF) storage via IDE interface
- Two serial UART ports

### Register Set

The Magic-1 has the following registers:

- **A, B, C**: 16-bit general-purpose registers
- **PC**: Program Counter (16-bit)
- **SP**: Stack Pointer (16-bit)
- **DP**: Data Pointer (16-bit)
- **MSW**: Machine Status Word (16-bit, includes flags)
- **PTB**: Page Table Base (16-bit)
- **MAR**: Memory Address Register (internal, not programmer-visible)
- **MDR**: Memory Data Register (internal, not programmer-visible)
- **SSP**: Supervisor Stack Pointer (internal, saved when switching modes)
- **TPC**: Temporary PC (internal, used during exception handling)

### Status Flags (in MSW)

| Flag | Bit | Description                |
|------|-----|----------------------------|
| C    | 0   | Carry                      |
| Z    | 1   | Zero                       |
| V    | 2   | Overflow                   |
| S    | 3   | Sign                       |
| I    | 4   | Interrupt Enable           |
| P    | 5   | Paging Enable              |
| M    | 6   | Memory Protection          |
| SV   | 7   | Supervisor Mode            |

### Memory Map

```
0x0000 - 0x003F : Interrupt Vectors
0x0040 - 0x3FFF : ROM/RAM (Depending on mode)
0x4000 - 0xFF7F : RAM
0xFF80 - 0xFFFF : Memory-mapped I/O
```

### I/O Map

```
0xFF80 - 0xFFAF : Reserved
0xFFB0 - 0xFFDF : IDE/CF Card Interface
0xFFE0 - 0xFFEF : UART1
0xFFF0 - 0xFFFF : UART0
```

### Instruction Format

Magic-1 instructions are variable length:

1. 1-byte instructions (opcode only)
2. 2-byte instructions (opcode + immediate byte)
3. 3-byte instructions (opcode + immediate word or address)

### Key Instructions

| Opcode | Mnemonic | Description              |
|--------|----------|--------------------------|
| 0x00   | NOP      | No Operation             |
| 0x01   | MOV_AB   | Move A to B              |
| 0x10   | ADD_AB   | Add A and B, store in A  |
| 0x20   | AND_AB   | AND A and B, store in A  |
| 0x40   | LD_A     | Load A from memory       |
| 0x50   | ST_A     | Store A to memory        |
| 0x60   | JMP      | Unconditional jump       |
| 0x70   | CALL     | Call subroutine          |
| 0x72   | RET      | Return from subroutine   |
| 0x80   | PUSH_A   | Push A onto stack        |
| 0x84   | POP_A    | Pop A from stack         |
| 0x90   | IN_A     | Input to A               |
| 0x91   | OUT_A    | Output from A            |
| 0xF0   | HALT     | Halt processor           |

### Addressing Modes

1. **Immediate**: Value is part of the instruction
2. **Direct**: Memory address is part of the instruction
3. **Indirect via registers**: Using SP or DP registers
4. **Stack-based**: For PUSH/POP operations

### Exception Handling

Magic-1 has several exception vectors:

| Address | Exception Type            |
|---------|---------------------------|
| 0x0000  | Reset                     |
| 0x0002  | UART0 Interrupt           |
| 0x0004  | UART1 Interrupt           |
| 0x0006  | IDE Interrupt             |
| 0x0008  | Timer Interrupt           |
| 0x000A  | Page Fault                |
| 0x000C  | Protection Violation      |
| 0x000E  | Privilege Violation       |
| 0x0010  | Illegal Instruction       |
| 0x0012  | Divide by Zero            |

## 3. Emulator Design

### Architecture Overview

The emulator is structured around several key C++ classes that model the hardware components of the Magic-1:

- **Emulator**: Top-level controller class
- **CPU**: Implements the processor logic and control flow
- **Memory**: Handles memory access, paging, and protection
- **Registers**: Manages processor registers and flags
- **Microcode**: Implements the microcode engine
- **Device**: Base class for I/O devices
- **UART**: Serial communication interfaces
- **IDE**: Handles CF card emulation

These components interact through well-defined interfaces to emulate the behavior of the Magic-1 hardware.

### Execution Flow

1. The emulator loads microcode from PROM images
2. The bootloader is loaded into memory
3. CF card image is mapped to the IDE interface
4. CPU starts execution at the reset vector (0x0000)
5. The microcode engine steps through each instruction
6. I/O operations are handled by device handlers

### Threading Model

The emulator uses a single-threaded model for core execution to avoid synchronization issues. The GUI runs on the main thread while the emulation can optionally run on a separate thread for better responsiveness.

### Namespace Usage

All emulator components are placed within the `magic1` namespace to avoid conflicts with other code.

## 4. Core Components

### Emulator Class

The `Emulator` class serves as the central coordinator for all components:

```cpp
class Emulator : public QObject {
public:
    Emulator();
    ~Emulator();
    
    bool initialize(const QString& microcodeDir, const QString& bootloaderFile, const QString& cfImageFile);
    void run();
    void stop();
    void step();
    void reset();
    bool bootFromCFCard(int partitionIndex = 0, uint16_t sectorOffset = 0);
    
    // Component access
    CPU* getCPU() { return m_cpu; }
    Memory* getMemory() { return m_memory; }
    UART* getUART0() { return m_uart0; }
    UART* getUART1() { return m_uart1; }
    IDE* getIDE() { return m_ide; }

private:
    CPU* m_cpu;
    Memory* m_memory;
    UART* m_uart0;
    UART* m_uart1;
    IDE* m_ide;
    Microcode* m_microcode;
    bool m_isInitialized;
    
    void setupBootloaderMemoryParams(int partitionIndex = 0, uint16_t sectorOffset = 0);
    void analyzeBootloaderVectors();
};
```

### CPU Class

The `CPU` class implements the processor logic:

```cpp
class CPU : public QObject {
public:
    CPU(QObject* parent = nullptr);
    ~CPU();
    
    // CPU execution control
    void step();
    void run();
    void stop();
    void reset();
    
    // Register access
    uint16_t getRegister(Registers::RegisterType reg);
    void setRegister(Registers::RegisterType reg, uint16_t value);
    
    // Flag access
    bool getFlag(Registers::FlagType flag);
    void setFlag(Registers::FlagType flag, bool value);
    
    // Trap handling
    enum class TrapType {
        PageFault,
        ProtectionViolation,
        PrivilegeViolation,
        IllegalInstruction,
        DivideByZero
    };
    
    void triggerTrap(TrapType type);
    
    // Debug interface
    uint8_t getCurrentOpcode() const;
    uint16_t getMicroPC() const;
    void setMicroPC(uint16_t address);
    bool isDebugEnabled() const { return m_debugEnabled; }
    
private:
    Memory* m_memory;
    Registers m_registers;
    Microcode* m_microcode;
    bool m_running;
    bool m_debugEnabled;
    uint16_t m_microPC;
    uint8_t m_currentOpcode;
    
    void fetchInstruction();
    void executeInstruction();
    void processInterrupts();
    void executeBootloaderHook();
};
```

### Memory Class

The `Memory` class handles memory operations:

```cpp
class Memory : public QObject {
public:
    Memory(QObject* parent = nullptr);
    ~Memory();
    
    // Basic memory access
    uint8_t readByte(uint16_t address);
    void writeByte(uint16_t address, uint8_t value);
    uint16_t readWord(uint16_t address);
    void writeWord(uint16_t address, uint16_t value);
    
    // Binary loading
    bool loadBinary(const std::string& filename, uint16_t address);
    
    // Device mapping
    void mapDevice(Device* device, uint16_t baseAddress, uint16_t size);
    void unmapDevice(Device* device);
    
    // Memory control
    void setRomMode(bool enabled) { m_romMode = enabled; }
    bool isRomMode() const { return m_romMode; }
    void setPagingEnabled(bool enabled) { m_pagingEnabled = enabled; }
    void setPageTableBase(uint16_t address) { m_pageTableBase = address; }
    
    // Reset memory state
    void reset();
    
private:
    std::vector<uint8_t> m_memory;
    std::map<uint16_t, std::pair<Device*, uint16_t>> m_deviceMap;
    bool m_romMode;
    bool m_pagingEnabled;
    uint16_t m_pageTableBase;
    
    bool isDeviceMapped(uint16_t address, Device** device, uint16_t* deviceAddress);
    bool translateAddress(uint16_t virtAddr, uint16_t& physAddr, bool isWrite);
};
```

### Device Base Class

The `Device` class is the interface for all I/O devices:

```cpp
class Device {
public:
    Device();
    virtual ~Device();
    
    // Device interface methods
    virtual uint8_t read(uint16_t address) = 0;
    virtual void write(uint16_t address, uint8_t value) = 0;
    virtual std::string getDeviceName() const = 0;
    virtual void reset() = 0;
    virtual void update() = 0;
};
```

## 5. CPU Implementation

### Instruction Execution Pipeline

The CPU implements a simple execution pipeline:

1. **Fetch**: Read the instruction byte from memory at PC
2. **Decode**: Determine the instruction type
3. **Execute**: Perform the operation using microcode
4. **Memory**: Handle any memory operations
5. **Writeback**: Update registers with results

### Microcode Integration

Unlike hardware CPUs with fixed instruction implementations, the Magic-1 uses microcode to control execution. The emulator implements this by:

1. Loading microcode from PROM images
2. Using a microcode PC (µPC) to track execution
3. Executing individual microinstructions

### Interrupt Handling

When an interrupt occurs:

1. CPU checks if interrupts are enabled (I flag)
2. If enabled, the current PC is saved
3. CPU enters supervisor mode
4. PC is loaded with the appropriate interrupt vector
5. After handling, an RTI (Return from Interrupt) instruction restores state

### Hardware Traps

The CPU can generate several types of traps:

- **Page Fault**: Access to unmapped virtual memory
- **Protection Violation**: Illegal memory access attempt
- **Privilege Violation**: User-mode attempt to execute privileged instruction
- **Illegal Instruction**: Unknown opcode
- **Divide by Zero**: Division by zero

### CPU State Transitions

The CPU can be in one of the following states:

- **Reset**: Initial state, PC = 0x0000
- **Running**: Normal execution
- **Halted**: HALT instruction executed
- **Error**: Critical error occurred
- **Wait**: Awaiting interrupt

## 6. Memory System

### Memory Layout

The 64KB address space is organized with:

- 0x0000-0x003F: Interrupt vectors
- 0x0040-0x3FFF: ROM/RAM area (depends on mode)
- 0x4000-0xFF7F: Main RAM
- 0xFF80-0xFFFF: Memory-mapped I/O

### Memory Modes

The memory system supports several modes:

1. **ROM Mode**: Lower 16KB acts as ROM (write-protected)
2. **RAM Mode**: Entire address space acts as RAM
3. **Paged Mode**: Virtual addresses are translated through page tables

### ROM Protection

In ROM mode, writes to addresses 0x0000-0x3FFF are ignored except for:

- Interrupt vectors (0x0000-0x001F)
- Parameter block (0x0080-0x008F)
- ROM manager area (0x3FF0-0x3FFF)

### Paging Implementation

When paging is enabled:

1. The high 5 bits of the virtual address select a page table entry
2. The page table entry contains the physical page number
3. The lower 11 bits of the virtual address are the offset within the page
4. Physical address = (page_table[va_high] << 11) | (va & 0x07FF)

### Memory-Mapped I/O

The emulator maps devices to the high memory area (0xFF80-0xFFFF):

- 0xFFB0-0xFFDF: IDE/CF Card Interface
- 0xFFE0-0xFFEF: UART1
- 0xFFF0-0xFFFF: UART0

Access to these addresses is redirected to the appropriate device handler.

## 7. I/O Subsystem

### Device Interface

All I/O devices share a common interface (`Device` class) with:

- `read(address)`: Read a byte from the device
- `write(address, value)`: Write a byte to the device
- `update()`: Perform periodic updates
- `reset()`: Reset the device to initial state

### UART Implementation

The UART device emulates a 16550 UART with:

- Transmit and receive buffers
- Status registers
- Interrupt generation

```cpp
class UART : public QObject, public virtual Device {
public:
    UART(int uartNumber, QObject* parent = nullptr);
    ~UART();
    
    // Device interface
    virtual uint8_t read(uint16_t address) override;
    virtual void write(uint16_t address, uint8_t value) override;
    virtual std::string getDeviceName() const override;
    virtual void reset() override;
    virtual void update() override;
    
    // UART-specific methods
    bool sendByte(uint8_t byte);
    bool receiveByte(uint8_t& byte);
    
    // Connect to terminal
    void connectTerminal(QObject* terminal);
    
signals:
    void dataReceived(const QByteArray& data);
    void transmitData(const QByteArray& data);
    void interruptRequested(int level);
    
private:
    int m_uartNumber;
    CircularBuffer m_txBuffer;
    CircularBuffer m_rxBuffer;
    uint8_t m_registers[8];
    bool m_interruptEnable;
};
```

### IDE/CF Card Interface

The IDE device emulates a CompactFlash card interface:

```cpp
class IDE : public QObject, public virtual Device {
public:
    // ...existing code...
    
    // CF card image handling
    bool loadDiskImage(const std::string& filename);
    
    // Partition handling
    std::vector<PartitionInfo> getPartitionInfo() const;
    PartitionInfo getPartition(int index) const;
    
private:
    // ...existing code...
    
    // Helpers
    void executeCommand(uint8_t command);
    void readSector();
    void writeSector();
    void identifyDevice();
    uint32_t getLBAAddress();
    QString getCHSString() const;
    
    // CF card data
    std::vector<uint8_t> m_diskImage;
    uint32_t m_diskSizeBytes;
    std::vector<PartitionInfo> m_partitions;
};
```

## 8. Microcode Engine

### Overview

The Magic-1 uses microcode to implement its instruction set. Each instruction is broken down into a sequence of microoperations that control the internal data paths, ALU, and control signals.

### Microcode Structure

Each microinstruction contains fields that control different aspects of the CPU:

- **Next Address**: Address of the next microinstruction
- **L-Bus Source**: Register driving the L bus
- **R-Bus Source**: Register driving the R bus
- **ALU Operation**: Function performed by the ALU
- **Destination**: Register to store the result
- **Control Signals**: Memory operations, flag updates, etc.

### Microcode Execution

The microcode engine executes microinstructions in a cycle:

1. Fetch microinstruction from microcode ROM
2. Set up bus sources
3. Perform ALU operation
4. Store result to destination
5. Handle memory operations
6. Update microcode PC

### PROM Images

The original Magic-1 microcode is stored in five PROMs:

- PROM0: Next address field
- PROM1: Latch and memory control signals
- PROM2: Privilege bits, miscellaneous, L-bus control
- PROM3: R-bus and ALU operation control
- PROM4: Branch control and PTB management

The emulator loads these from binary files at startup.

### Opcode Dispatch

The microcode engine includes an opcode dispatch mechanism:

1. Fetch instruction byte from memory
2. Look up starting microcode address in dispatch table
3. Begin executing microcode sequence

## 9. Build System

### CMake Configuration

The project uses CMake for building. Key aspects:

- C++17 is required
- Qt5 is used for GUI components
- PROM and Boot image files are included in resources
- Tests are built conditionally

### Dependencies

- Qt 5.12 or higher
- C++17 compatible compiler
- CMake 3.10 or higher
- GTest (for testing)

### Build Process

Standard steps:
```bash
mkdir build
cd build
cmake ..
make
```

### Build Targets

- `magic1_Emu`: Main emulator executable
- `magic1_tests`: Unit tests
- `cf_image_tool`: CF card image manipulation tool

## 10. CF Card and Boot Process

### CF Card Structure

The Magic-1 CF card is organized with a specific partition structure:

| Partition | Type   | Start Sector | Size (sectors) | Purpose            |
|-----------|--------|--------------|----------------|-------------------|
| 0         | MAGIC1 | 0            | 32             | Bootloader        |
| 1         | MAGIC1 | 32           | 20480          | Magic-1 Monitor   |
| 2         | MINIX  | 20512        | 131072         | Minix Root (p1)   |
| 3         | MINIX  | 151584       | 131072         | Minix /usr (p2)   |
| 4         | MINIX  | 282656       | 131072         | Minix /home (p3)  |

### Boot Process

1. The Magic-1 starts execution at 0x0000 (reset vector)
2. The bootloader initializes hardware and sets up the stack
3. Bootloader parameters are read from address 0x0080
4. The bootloader reads the partition table from the CF card
5. The appropriate boot partition is loaded and executed

### Boot Image Format

Magic-1 uses a specific boot image format:

```c
typedef struct {
    uint16_t magic;          // Magic number (0x4D31 = "M1")
    uint16_t entry_point;    // Code entry point
    uint32_t code_size;      // Size of code segment
    uint32_t data_size;      // Size of data segment
    uint8_t  split;          // Split code/data flag
    uint8_t  reserved[7];    // Padding for alignment
    char     name[16];       // Image name
    uint16_t checksum;       // Header checksum
} boot_image_header_t;
```

### Boot Parameter Block

The bootloader expects a parameter block at address 0x0080:

- 0x0080: Boot partition (0-4)
- 0x0081-0x0082: Boot sector offset
- 0x0083-0x0084: CF cylinders (980)
- 0x0085: CF heads (16)
- 0x0086: Sectors per track (32)
- 0x0087-0x008A: Signature "M1CF"
- 0x008B: Boot mode (1=CF)

## 11. GUI Implementation

### Main Window

The GUI is structured around a main window with dockable panels:

- Memory View
- Register View
- Disassembly View
- Console View
- Control Panel

### Control Panel

Provides controls for:

- Start/Stop execution
- Single step
- Reset
- Execution speed control
- Boot from specific partition

### Memory View

Displays memory contents with:

- Hex and ASCII representation
- Go to address
- Edit memory values
- Highlight different memory regions

### Register View

Shows the current state of:

- A, B, C registers
- SP, DP, PC registers
- MSW with flag bits
- Internal registers

### Disassembly View

Displays:

- Disassembled instructions
- Current execution point
- Breakpoint management
- Stepping controls

### Console View

Provides:

- UART output display
- Command input
- Debug messages
- Error notifications

## 12. Testing Framework

### Unit Testing

Unit tests cover:

- CPU operations
- Memory system
- Device interfaces
- Individual instructions
- Microcode execution

### Integration Testing

Tests cover:

- Full instruction sequences
- I/O operations
- Boot process
- Exception handling

### Test Utilities

- Memory state verification
- Register state checking
- Expected vs. actual cycle counting
- Boot sequence validation

## 13. Implementation Status

The current implementation status of the emulator:

| Component              | Status      | Notes                                   |
|------------------------|-------------|----------------------------------------|
| CPU Core               | Complete    | All instruction execution working       |
| Memory System          | Complete    | Including paging and protection         |
| UART Interface         | Complete    | Both UARTs fully implemented            |
| IDE/CF Interface       | Partial     | Basic read/write works, needs refinement|
| Microcode Engine       | Complete    | All microcode operations supported      |
| Bootloader Support     | Partial     | Basic boot works, some edge cases remain|
| Minix Support          | Partial     | Basic filesystem access implemented     |
| GUI                    | Partial     | Core views working, needs refinement    |
| Debugging Tools        | Partial     | Basic debugging works, needs expansion  |
| Documentation          | In Progress | Core technical docs available           |

## 14. Known Issues

Current known issues in the emulator:

1. Timing accuracy issues with certain I/O operations
2. Occasional CF card access errors with specific operations
3. Memory protection violations not always properly caught
4. Some microcode sequences execute with incorrect timing
5. UART buffering issues with high-speed transfers
6. GUI responsiveness issues during heavy computation
7. Missing trap handlers for some exception conditions
8. Bootloader parameter block handling inconsistencies

## 15. Future Enhancements

Planned improvements:

1. Enhanced debugging features:
   - Memory watchpoints
   - Conditional breakpoints
   - Execution tracing
   
2. Performance optimizations:
   - Microcode caching
   - Memory access optimization
   - On-demand device updates
   
3. Expansion features:
   - Network device emulation
   - Additional storage options
   - Enhanced I/O capabilities
   
4. User interface improvements:
   - Customizable layouts
   - Improved disassembly
   - Visual execution pipeline

## 16. Developer Quick Reference

### Building the Project

```bash
mkdir build
cd build
cmake ..
make
```

### Running the Emulator

```bash
./magic1_Emu --microcode=../resources --bootloader=../resources/bloader.BIN --cf-image=../resources/m1CFimg.dd
```

### Important Class Relationships

```
Emulator
  ├── CPU
  │     ├── Registers
  │     └── Microcode
  ├── Memory
  └── Devices
        ├── UART0
        ├── UART1
        └── IDE
```

### Key Files

- `src/core/emulator.h/cpp`: Main emulator class
- `src/core/cpu.h/cpp`: CPU implementation
- `src/core/memory.h/cpp`: Memory system
- `src/core/microcode.h/cpp`: Microcode engine
- `src/core/ide.h/cpp`: CF card interface
- `src/core/uart.h/cpp`: UART implementation
- `src/gui/mainwindow.h/cpp`: Main UI window

### Common Development Tasks

1. **Adding a new instruction**:
   - Add opcode to `magic1_defs.h`
   - Add microcode sequence
   - Add disassembly support
   - Create unit tests

2. **Debugging the boot process**:
   - Enable boot debug logging
   - Check bootloader parameter block
   - Verify CF card partitioning
   - Monitor IDE access patterns

3. **Adding a new device**:
   - Extend the `Device` class
   - Implement the required interface methods
   - Add device mapping in `Emulator::initialize()`
   - Create UI components for the device
```

