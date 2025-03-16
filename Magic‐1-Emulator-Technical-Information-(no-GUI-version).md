# Magic-1 Emulator Technical Information - Part 1: Core System Organization

## File Structure
```plaintext
magic1-emu/
├── src/
│   ├── core/
│   │   ├── cpu.h
│   │   ├── mmu.h
│   │   └── bus.h
│   ├── devices/
│   │   ├── uart.h
│   │   ├── rtc.h
│   │   └── cf_card.h
│   └── memory/
│       ├── rom.h
│       └── ram.h
├── microcode/
│   ├── prom0.hex
│   ├── prom1.hex
│   ├── prom2.hex
│   ├── prom3.hex
│   └── prom4.hex
└── boot/
    └── bootloader.bin
```

## Core CPU Definition

````cpp
typedef struct {
    // Core Registers
    uint16_t msw;          // Machine Status Word
    uint16_t pc;           // Program Counter
    uint16_t sp;           // Stack Pointer
    uint16_t dp;           // Data Pointer
    uint16_t a;            // Accumulator
    uint16_t b;            // General Purpose
    uint16_t c;            // General Purpose
    uint16_t mdr;          // Memory Data Register
    
    // Internal State
    uint8_t mode;          // Operating Mode
    bool interrupt_enable;
    bool waiting;
    
    // Microcode State
    uint16_t micro_pc;     // Microcode Program Counter
    uint64_t micro_ir;     // Current Microinstruction
    
    // Bus Interface
    uint16_t address_bus;
    uint16_t data_bus;
    uint8_t control_bus;
} magic1_cpu_t;
````

## Memory Management Unit

````cpp
typedef struct {
    uint16_t page_table_base;
    bool paging_enabled;
    
    // Page Table Entry Format
    struct {
        uint16_t present:1;
        uint16_t writable:1;
        uint16_t user:1;
        uint16_t device:1;
        uint16_t frame:12;
    } pte_t;
    
    // TLB Entry
    struct tlb_entry {
        uint16_t virtual_page;
        uint16_t physical_frame;
        uint8_t flags;
        bool valid;
    } tlb[16];
} magic1_mmu_t;
````

## System Bus Interface

````cpp
typedef struct {
    // Memory Map
    uint8_t *rom;          // 0x0000-0x3FFF
    uint8_t *device_sram;  // 0x4000-0x7FFF
    uint8_t *main_memory;  // 0x8000-0xF7FF
    uint8_t *device_page;  // 0xF800-0xFFFF
    
    // Bus Control
    uint16_t address;
    uint16_t data;
    bool read_strobe;
    bool write_strobe;
    bool io_request;
    bool memory_request;
    
    // Device Select
    uint8_t device_select;
} magic1_bus_t;
````

Type 'next' to continue with Part 2: Microcode Loading and Interpretation.


# Magic-1 Emulator Technical Information - Part 2: Microcode System

## Microcode Loader Module

````cpp
#pragma once

typedef struct {
    uint64_t instruction[512];  // 56-bit microinstructions stored in 64-bit words
    uint16_t current_address;   // Current microcode address
} microcode_rom_t;

typedef struct {
    uint8_t prom0[512];  // Next address field
    uint8_t prom1[512];  // Control bits 1
    uint8_t prom2[512];  // Control bits 2
    uint8_t prom3[512];  // Control bits 3
    uint8_t prom4[512];  // Control bits 4
} microcode_proms_t;
````

## Microcode Control Implementation

````cpp
#pragma once

// Microinstruction fields
typedef struct {
    uint8_t  next;         // Next microinstruction address
    uint8_t  latch;        // Register latch control
    uint8_t  mar_control;  // Memory address register control
    uint8_t  mdr_control;  // Memory data register control
    uint8_t  bus_control;  // Bus control signals
    uint8_t  alu_op;      // ALU operation
    uint8_t  misc;        // Miscellaneous control
} decoded_microinst_t;

class MicrocodeController {
private:
    microcode_rom_t rom;
    decoded_microinst_t current_instruction;
    
public:
    // Load microcode from PROM files
    bool load_microcode(const char* prom_files[5]);
    
    // Fetch and decode next microinstruction
    decoded_microinst_t fetch();
    
    // Execute current microinstruction
    void execute(magic1_cpu_t* cpu);
};
````

## Microcode Loading Functions

````cpp
#include "microcode_loader.h"

bool load_prom_file(const char* filename, uint8_t* buffer, size_t size) {
    FILE* fp = fopen(filename, "rb");
    if (!fp) return false;
    
    // Read Intel HEX format
    char line[256];
    uint16_t address = 0;
    
    while (fgets(line, sizeof(line), fp)) {
        if (line[0] != ':') continue;
        
        // Parse HEX record
        uint8_t length = hex_to_byte(line + 1);
        uint16_t addr = (hex_to_byte(line + 3) << 8) | hex_to_byte(line + 5);
        uint8_t type = hex_to_byte(line + 7);
        
        if (type == 0) {  // Data record
            for (int i = 0; i < length; i++) {
                buffer[addr + i] = hex_to_byte(line + 9 + i*2);
            }
        }
    }
    
    fclose(fp);
    return true;
}

// Main microcode loading function
bool load_microcode(microcode_rom_t* rom, const char* prom_files[5]) {
    microcode_proms_t proms;
    
    // Load all PROM files
    for (int i = 0; i < 5; i++) {
        if (!load_prom_file(prom_files[i], 
            ((uint8_t*)&proms) + i*512, 512)) {
            return false;
        }
    }
    
    // Combine PROM contents into 56-bit microinstructions
    for (int i = 0; i < 512; i++) {
        rom->instruction[i] = combine_prom_bytes(&proms, i);
    }
    
    return true;
}
````

To test the microcode loading in VS Code's integrated terminal:

```bash
cd src/core
g++ -o test_microcode test_microcode.cpp microcode_loader.cpp
./test_microcode ../../microcode/prom*.hex
```
# Magic-1 Emulator Technical Information - Part 3: Memory Management and Address Translation

## Memory Manager Implementation

````cpp
#pragma once

struct PageTableEntry {
    uint16_t frame_number : 12;
    uint16_t device      : 1;
    uint16_t user        : 1;
    uint16_t writable    : 1;
    uint16_t present     : 1;
};

class MemoryManager {
private:
    uint8_t* physical_memory[64];  // 64 x 2KB pages
    PageTableEntry* page_tables;
    bool paging_enabled;

public:
    static constexpr uint32_t PAGE_SIZE = 2048;     // 2KB pages
    static constexpr uint32_t NUM_PAGES = 64;       // 128KB total
    static constexpr uint32_t DEVICE_PAGE = 0xF8;   // Device page number
};
````

## Address Translation Module

````cpp
#pragma once

class AddressTranslator {
private:
    struct TLBEntry {
        uint16_t virtual_page;
        uint16_t physical_frame;
        uint8_t flags;
        bool valid;
    } tlb[16];

public:
    uint32_t translate_address(uint16_t virtual_addr, bool is_write, bool is_user) {
        uint16_t page = virtual_addr >> 11;     // Top 5 bits
        uint16_t offset = virtual_addr & 0x7FF; // Bottom 11 bits

        // Check TLB first
        for (int i = 0; i < 16; i++) {
            if (tlb[i].valid && tlb[i].virtual_page == page) {
                return (tlb[i].physical_frame << 11) | offset;
            }
        }

        // TLB miss - do full page table walk
        return page_table_walk(page, offset, is_write, is_user);
    }
};
````

## Memory Access Controller

````cpp
#pragma once

class MemoryController {
private:
    MemoryManager* mem_mgr;
    AddressTranslator* translator;

    // Memory regions
    uint8_t* rom;          // 0x0000-0x3FFF
    uint8_t* device_sram;  // 0x4000-0x7FFF
    uint8_t* main_ram;     // 0x8000-0xF7FF
    uint8_t* device_page;  // 0xF800-0xFFFF

public:
    uint16_t read_word(uint16_t addr, bool is_user) {
        uint32_t phys_addr = translator->translate_address(addr, false, is_user);
        
        // Check memory region
        if (phys_addr < 0x4000)
            return read_rom(phys_addr);
        else if (phys_addr >= 0xF800)
            return read_device(phys_addr);
        else
            return read_ram(phys_addr);
    }

    void write_word(uint16_t addr, uint16_t data, bool is_user) {
        uint32_t phys_addr = translator->translate_address(addr, true, is_user);
        
        if (phys_addr >= 0xF800)
            write_device(phys_addr, data);
        else if (phys_addr >= 0x4000)
            write_ram(phys_addr, data);
        // ROM writes are ignored
    }
};
````

To test memory management in VS Code:

```bash
cd src/memory
g++ -o test_mmu test_mmu.cpp memory_manager.cpp address_translator.cpp memory_controller.cpp
./test_mmu
```

# Magic-1 Emulator Technical Information - Part 4: Device Emulation Layer

## UART Device Implementation

````cpp
#include <queue>
#include <cstdint>

class UART {
private:
    // UART Registers
    struct {
        uint8_t data;          // Data register
        uint8_t int_enable;    // Interrupt enable
        uint8_t fifo_ctrl;     // FIFO control
        uint8_t line_ctrl;     // Line control
        uint8_t modem_ctrl;    // Modem control
        uint8_t line_status;   // Line status
        uint8_t modem_status;  // Modem status
    } regs;

    std::queue<uint8_t> rx_fifo;
    std::queue<uint8_t> tx_fifo;

public:
    // UART Status Bits
    static const uint8_t LSR_DR   = 0x01;  // Data Ready
    static const uint8_t LSR_THRE = 0x20;  // TX Holding Register Empty
    static const uint8_t LSR_TEMT = 0x40;  // TX Empty
};
````

## Real-Time Clock Emulation

````cpp
class RTC {
private:
    uint8_t control;       // Control register
    uint8_t data;         // Data register
    uint32_t ticks;       // Clock ticks
    bool interrupt_flag;   // Interrupt pending

public:
    void update(uint32_t cycles) {
        ticks += cycles;
        if (ticks >= TICKS_PER_INTERRUPT) {
            interrupt_flag = true;
            ticks = 0;
        }
    }

    uint8_t read_register(uint16_t addr) {
        switch(addr & 0x01) {
            case 0: return control;
            case 1: 
                interrupt_flag = false;
                return data;
            default: return 0;
        }
    }
};
````

## CF Card Interface

````cpp
class CFCard {
private:
    // CF Card Registers
    struct {
        uint8_t data;          // Data register
        uint8_t error;         // Error register
        uint8_t sector_count;  // Sector count
        uint8_t lba[4];        // LBA 0-3
        uint8_t command;       // Command register
        uint8_t status;        // Status register
    } regs;

    // Internal state
    std::vector<uint8_t> storage;  // CF card contents
    bool busy;                     // Busy status
    uint32_t current_sector;       // Current sector being accessed

public:
    bool load_image(const char* filename) {
        FILE* fp = fopen(filename, "rb");
        if (!fp) return false;
        
        storage.resize(128 * 1024 * 1024);  // 128MB
        size_t bytes = fread(storage.data(), 1, storage.size(), fp);
        fclose(fp);
        return bytes > 0;
    }
};
````

Test the device emulation in VS Code's integrated terminal:

```bash
cd src/devices
g++ -o test_devices test_devices.cpp uart.cpp rtc.cpp cf_card.cpp
./test_devices
```

# Magic-1 Emulator Technical Information - Part 5: CPU Core Implementation

## Core CPU Class Definition

````cpp
#pragma once

class Magic1CPU {
private:
    // Core Registers
    struct {
        uint16_t msw;          // Machine Status Word
        uint16_t pc;           // Program Counter
        uint16_t sp;           // Stack Pointer
        uint16_t dp;           // Data Pointer
        uint16_t a;            // Accumulator
        uint16_t b;            // General Purpose
        uint16_t c;            // General Purpose
        uint16_t mdr;          // Memory Data Register
        uint16_t mar;          // Memory Address Register
        uint16_t ptb;          // Page Table Base
    } regs;

    // ALU Unit
    struct {
        uint16_t result;
        bool carry;
        bool zero;
        bool negative;
        bool overflow;
    } alu;

    // Microcode State
    struct {
        uint16_t pc;           // Microcode Program Counter
        uint64_t ir;           // Current Microinstruction
        bool executing;        // Microcode executing flag
    } microcode;

    // System State
    bool interrupt_pending;
    uint8_t current_mode;      // User/Kernel mode
    bool halted;
};
````

## ALU Implementation

````cpp
class ALU {
public:
    enum Operation {
        ADD = 0,
        SUB = 1,
        AND = 2,
        OR  = 3,
        XOR = 4,
        SHL = 5,
        SHR = 6,
        ASR = 7
    };

    struct Result {
        uint16_t value;
        bool carry;
        bool zero;
        bool negative;
        bool overflow;
    };

    Result execute(Operation op, uint16_t a, uint16_t b, bool carry_in) {
        Result r;
        switch(op) {
            case ADD:
                r = add(a, b, carry_in);
                break;
            case SUB:
                r = subtract(a, b, carry_in);
                break;
            // ...implement other operations...
        }
        return r;
    }
};
````

## Instruction Execution

````cpp
class InstructionExecutor {
public:
    void execute_cycle() {
        // Fetch phase
        uint16_t opcode = fetch();
        
        // Decode phase
        decode(opcode);
        
        // Execute phase - controlled by microcode
        while(microcode.executing) {
            execute_microinstruction();
        }
        
        // Check interrupts
        if (interrupt_pending && (regs.msw & MSW_INT_ENABLE)) {
            handle_interrupt();
        }
    }

private:
    uint16_t fetch() {
        uint16_t instr = memory->read_word(regs.pc);
        regs.pc += 2;
        return instr;
    }
};
````

To test the CPU implementation:

```bash
cd src/core
g++ -o test_cpu test_cpu.cpp cpu.cpp alu.cpp instruction.cpp
./test_cpu
```

Check the test output in VS Code's integrated terminal.

# Magic-1 Emulator Technical Information - Part 6: System Bus and Memory Interface

## System Bus Controller

The bus controller manages all data transfers between CPU, memory and devices.

````cpp
class SystemBus {
    // Bus signals
    struct BusSignals {
        uint16_t address;      // Address lines
        uint16_t data;         // Data lines
        bool read;             // Read strobe
        bool write;            // Write strobe
        bool memreq;           // Memory request
        bool ioreq;            // I/O request
        bool wait;             // Wait state
    } signals;

    // Device select decoding
    enum DeviceSelect {
        SEL_ROM     = 0x00,   // 0x0000-0x3FFF
        SEL_SRAM    = 0x40,   // 0x4000-0x7FFF
        SEL_RAM     = 0x80,   // 0x8000-0xF7FF
        SEL_DEVICES = 0xF8    // 0xF800-0xFFFF
    };

    // Connected devices
    std::vector<Device*> devices;
    MemoryController* memory;
};
````

## Memory Interface

Memory controller implementing the Magic-1 memory map:

````cpp
class MemoryController {
private:
    // Memory regions
    struct MemoryMap {
        uint8_t* rom;          // 16KB ROM
        uint8_t* device_sram;  // 16KB Device SRAM
        uint8_t* main_ram;     // Main Memory
        uint8_t* device_page;  // Device Page
    } memory;

    // Memory timing
    struct Timing {
        int rom_wait_states;
        int sram_wait_states;
        int ram_wait_states;
        int device_wait_states;
    } timing;

public:
    // Memory access methods
    uint16_t read_word(uint16_t address) {
        switch(get_region(address)) {
            case SEL_ROM:
                return read_rom(address);
            case SEL_SRAM:
                return read_sram(address);
            case SEL_RAM:
                return read_ram(address);
            case SEL_DEVICES:
                return read_device(address);
            default:
                return 0xFFFF;
        }
    }
};
````

## Device Interface Base Class

````cpp
class Device {
public:
    virtual uint16_t read(uint16_t address) = 0;
    virtual void write(uint16_t address, uint16_t data) = 0;
    virtual void reset() = 0;
    virtual void update(uint32_t cycles) = 0;
    virtual bool interrupt_pending() = 0;
    
protected:
    uint16_t base_address;
    uint16_t address_mask;
    bool interrupt_enable;
};
````

Test the bus and memory system using VS Code's integrated terminal:

```bash
cd /src/bus
g++ -o test_bus test_bus.cpp system_bus.cpp ../memory/memory_controller.cpp
./test_bus
```

# Magic-1 Emulator Technical Information - Part 7: Bootloader and System Initialization

## Bootloader Handler

Creates a bootloader manager to handle loading and execution of the original Magic-1 bootloader:

````cpp
class BootloaderManager {
private:
    static constexpr uint16_t BOOT_START = 0x0000;
    static constexpr uint16_t BOOT_SIZE = 0x4000;
    static constexpr uint16_t STACK_START = 0x8000;

    uint8_t* boot_rom;
    Magic1CPU* cpu;
    MemoryController* memory;

public:
    bool load_bootloader(const char* filename) {
        FILE* fp = fopen(filename, "rb");
        if (!fp) return false;

        boot_rom = new uint8_t[BOOT_SIZE];
        size_t bytes = fread(boot_rom, 1, BOOT_SIZE, fp);
        fclose(fp);

        if (bytes != BOOT_SIZE) {
            delete[] boot_rom;
            return false;
        }

        // Copy bootloader to ROM area
        memory->write_block(BOOT_START, boot_rom, BOOT_SIZE);
        return true;
    }

    void initialize_system() {
        // Set initial CPU state
        cpu->reset();
        cpu->write_register(REG_PC, BOOT_START);
        cpu->write_register(REG_SP, STACK_START);
        cpu->write_register(REG_MSW, 0x0000); // Kernel mode, interrupts off

        // Initialize devices
        memory->reset();
        // Start execution
        cpu->run();
    }
};
````

## System State Manager

Manages the overall system initialization state:

````cpp
class SystemState {
private:
    struct {
        bool rom_loaded;
        bool microcode_loaded;
        bool cf_image_loaded;
        bool system_initialized;
    } state_flags;

    Magic1CPU* cpu;
    MemoryController* memory;
    BootloaderManager* bootloader;
    std::vector<Device*> devices;

public:
    bool initialize_system() {
        if (!load_required_files()) {
            return false;
        }

        // Initialize hardware components
        initialize_memory();
        initialize_devices();
        
        // Load bootloader
        bootloader->load_bootloader("bootloader.bin");
        
        // Start system
        bootloader->initialize_system();
        return true;
    }

    bool load_required_files() {
        const char* prom_files[5] = {
            "prom0.hex", "prom1.hex", "prom2.hex",
            "prom3.hex", "prom4.hex"
        };
        
        if (!load_microcode(prom_files)) {
            return false;
        }

        if (!load_cf_image("system.img")) {
            return false;
        }

        return true;
    }
};
````

Test the bootloader initialization in VS Code's integrated terminal:

```bash
cd src/boot
g++ -o test_boot test_boot.cpp bootloader.cpp ../core/system_state.cpp
./test_boot
```

# Magic-1 Emulator Technical Information - Part 8: Interrupt Handling System

## Interrupt Controller Implementation

````cpp
class InterruptController {
private:
    static constexpr uint8_t NUM_INTERRUPTS = 8;
    
    struct InterruptVector {
        uint16_t address;      // Interrupt vector address
        uint8_t priority;      // Interrupt priority level
        bool pending;          // Interrupt pending flag
        bool enabled;          // Interrupt enable flag
    };
    
    InterruptVector vectors[NUM_INTERRUPTS] = {
        {0x0000, 5, false, false},  // IRQ5 (RTC)
        {0x0002, 4, false, false},  // IRQ4
        {0x0004, 3, false, false},  // IRQ3 (UART0)
        {0x0006, 2, false, false},  // IRQ2 (UART1)
        {0x0008, 1, false, false},  // IRQ1 (IDE)
        {0x000A, 0, false, false},  // IRQ0
        {0x000C, 6, false, false},  // DMA
        {0x000E, 7, false, false}   // SYSCALL
    };
````

## Interrupt Handler

````cpp
class InterruptHandler {
private:
    InterruptController* int_ctrl;
    Magic1CPU* cpu;
    
    void handle_interrupt(uint8_t vector) {
        // Save current state
        uint16_t saved_msw = cpu->read_register(REG_MSW);
        uint16_t saved_pc = cpu->read_register(REG_PC);
        
        // Push state to stack
        cpu->write_memory(cpu->read_register(REG_SP) - 2, saved_msw);
        cpu->write_memory(cpu->read_register(REG_SP) - 4, saved_pc);
        cpu->write_register(REG_SP, cpu->read_register(REG_SP) - 4);
        
        // Enter interrupt handler
        cpu->write_register(REG_MSW, saved_msw & ~MSW_INT_ENABLE);
        cpu->write_register(REG_PC, vectors[vector].address);
    }
};
````

## System Exception Handler

````cpp
class ExceptionHandler {
public:
    enum Exception {
        EXC_PAGE_FAULT = 0,
        EXC_PROTECTION = 1,
        EXC_INVALID_OPCODE = 2,
        EXC_PRIVILEGED = 3,
        EXC_UNALIGNED = 4
    };
    
    void handle_exception(Exception exc) {
        uint16_t vector_address = 0x0010 + (exc * 2);
        interrupt_handler->handle_interrupt(vector_address);
    }
};
````

To test the interrupt system in VS Code:

```bash
cd src/core
g++ -o test_interrupts test_interrupts.cpp interrupt_controller.cpp interrupt_handler.cpp
./test_interrupts
```

# Magic-1 Emulator Technical Information - Part 9: Device I/O System

## Base Device Interface

````cpp
class DeviceInterface {
    virtual uint16_t read_port(uint16_t port) = 0;
    virtual void write_port(uint16_t port, uint16_t data) = 0;
    virtual void reset() = 0;
    virtual bool has_interrupt() = 0;
};
````

## Device Port Manager

````cpp
class PortManager {
private:
    struct PortMapping {
        uint16_t base_address;
        uint16_t port_count;
        DeviceInterface* device;
    };
    
    std::vector<PortMapping> port_map;

public:
    void register_device(uint16_t base, uint16_t count, DeviceInterface* dev) {
        port_map.push_back({base, count, dev});
    }

    uint16_t io_read(uint16_t port) {
        for (const auto& mapping : port_map) {
            if (port >= mapping.base_address && 
                port < mapping.base_address + mapping.port_count) {
                return mapping.device->read_port(port - mapping.base_address);
            }
        }
        return 0xFFFF;  // Unmapped port
    }
};
````

## Device Memory Map

````cpp
namespace DeviceMap {
    // UART Ports
    constexpr uint16_t UART0_BASE = 0xFFF0;
    constexpr uint16_t UART1_BASE = 0xFFE0;
    
    // Real-Time Clock
    constexpr uint16_t RTC_BASE = 0xFFD0;
    
    // CF Card Interface
    constexpr uint16_t CF_BASE = 0xFF98;
    
    // IDE Interface
    constexpr uint16_t IDE_BASE = 0xFFB0;
    
    // Front Panel
    constexpr uint16_t FP_BASE = 0xFFA0;
}
````

To test the I/O system in VS Code's integrated terminal:

```bash
cd src/devices
g++ -o test_io test_io.cpp port_manager.cpp device_interface.cpp
./test_io
```

# Magic-1 Emulator Technical Information - Part 10: System Debug Infrastructure

## Core Debug Interface

````cpp
class DebugInterface {
    struct DebugState {
        std::vector<uint16_t> breakpoints;
        bool single_step;
        bool trace_enabled;
        uint32_t instruction_count;
        std::vector<uint16_t> watch_addresses;
    };

    // Debug command handler
    enum Command {
        CMD_STEP,       // Single step
        CMD_CONTINUE,   // Continue execution
        CMD_BREAK,      // Set breakpoint
        CMD_WATCH,      // Watch memory
        CMD_DUMP,       // Dump state
        CMD_TRACE       // Toggle trace
    };
};
````

## CPU State Monitor

````cpp
class CPUMonitor {
public:
    struct CPUState {
        uint16_t registers[16];
        uint16_t msw;
        uint16_t pc;
        bool halted;
        uint64_t current_microinstruction;
    };

    void dump_state() {
        printf("CPU State:\n");
        printf("PC: %04X  MSW: %04X\n", state.pc, state.msw);
        printf("Registers:\n");
        for (int i = 0; i < 8; i++) {
            printf("R%d: %04X  ", i, state.registers[i]);
            if (i % 4 == 3) printf("\n");
        }
    }
};
````

## Memory Monitor

````cpp
class MemoryMonitor {
public:
    void dump_memory(uint16_t start, uint16_t length) {
        for (uint16_t addr = start; addr < start + length; addr += 16) {
            printf("%04X: ", addr);
            for (int i = 0; i < 16; i++) {
                printf("%02X ", memory->read_byte(addr + i));
                if (i == 7) printf(" ");
            }
            printf("\n");
        }
    }

    void set_watchpoint(uint16_t address) {
        watchpoints.push_back(address);
    }
};
````

To test the debug infrastructure in VS Code:

1. Open integrated terminal
2. Run these commands:

```bash
cd src/debug
g++ -o test_debug test_debug.cpp debug_interface.cpp cpu_monitor.cpp memory_monitor.cpp
./test_debug
```

# Magic-1 Emulator Technical Information - Part 11: System Configuration and Command Interface

## System Configuration Manager 

````cpp
class SystemConfig {
    struct Configuration {
        // Memory configuration
        uint32_t rom_size;
        uint32_t ram_size;
        uint32_t page_size;
        
        // Device settings
        uint32_t uart_baud_rate;
        bool uart_console_enabled;
        bool rtc_enabled;
        
        // Debug options
        bool debug_enabled;
        bool trace_enabled;
        std::string log_file;
    };

    bool load_config(const std::string& filename) {
        std::ifstream config_file(filename);
        if (!config_file.is_open()) {
            return false;
        }

        // Parse JSON configuration
        try {
            json config = json::parse(config_file);
            config_data.rom_size = config["memory"]["rom_size"];
            config_data.ram_size = config["memory"]["ram_size"];
            // ...parse other settings...
        } catch (json::exception& e) {
            return false;
        }
        return true;
    }
};
````

## Command Line Interface

````cpp
class CommandInterface {
private:
    enum Command {
        CMD_HELP,
        CMD_LOAD,
        CMD_RUN,
        CMD_STEP,
        CMD_BREAK,
        CMD_DUMP,
        CMD_QUIT
    };

    std::map<std::string, Command> command_map = {
        {"help", CMD_HELP},
        {"load", CMD_LOAD},
        {"run", CMD_RUN},
        {"step", CMD_STEP},
        {"break", CMD_BREAK},
        {"dump", CMD_DUMP},
        {"quit", CMD_QUIT}
    };

public:
    void process_command(const std::string& cmd_line) {
        std::vector<std::string> tokens = tokenize(cmd_line);
        if (tokens.empty()) return;

        auto it = command_map.find(tokens[0]);
        if (it == command_map.end()) {
            printf("Unknown command: %s\n", tokens[0].c_str());
            return;
        }

        execute_command(it->second, tokens);
    }
};
````

## Configuration File Example

Create a `config.json` in the project root:

````json
{
    "memory": {
        "rom_size": 16384,
        "ram_size": 131072,
        "page_size": 2048
    },
    "devices": {
        "uart": {
            "console_enabled": true,
            "baud_rate": 9600
        },
        "rtc_enabled": true
    },
    "debug": {
        "enabled": true,
        "trace": false,
        "log_file": "magic1.log"
    }
}
````

Test the configuration system in VS Code's integrated terminal:

```bash
cd src/config
g++ -o test_config test_config.cpp system_config.cpp
./test_config ../../config.json
```

# Magic-1 Emulator Technical Information - Part 12: Testing Infrastructure

## Unit Test Framework

Let's create a comprehensive test framework for the Magic-1 emulator:

````cpp
class Magic1TestFramework {
    struct TestCase {
        std::string name;
        std::function<bool()> test_func;
        std::string expected;
        std::string actual;
    };

    std::vector<TestCase> test_cases;
    int passed = 0;
    int failed = 0;

public:
    void add_test(const std::string& name, std::function<bool()> test) {
        test_cases.push_back({name, test, "", ""});
    }

    void run_all_tests() {
        for (auto& test : test_cases) {
            bool result = test.test_func();
            if (result) passed++; 
            else failed++;
            
            printf("%s: %s\n", test.name.c_str(), 
                   result ? "PASSED" : "FAILED");
        }
    }
};
````

## CPU Test Suite

````cpp
class CPUTests : public Magic1TestFramework {
public:
    CPUTests(Magic1CPU* cpu) : cpu(cpu) {
        add_test("Register Operations", [this]() {
            return test_registers();
        });
        
        add_test("ALU Operations", [this]() {
            return test_alu();
        });
        
        add_test("Memory Access", [this]() {
            return test_memory_access();
        });
    }

private:
    Magic1CPU* cpu;
    
    bool test_registers() {
        cpu->write_register(REG_A, 0x1234);
        return cpu->read_register(REG_A) == 0x1234;
    }
};
````

## Memory Test Suite

````cpp
class MemoryTests : public Magic1TestFramework {
public:
    void test_page_mapping() {
        // Setup test page
        uint16_t virt_addr = 0x1000;
        uint16_t phys_addr = 0x4000;
        mmu->map_page(virt_addr, phys_addr);
        
        // Test read/write through mapping
        memory->write_byte(virt_addr, 0x55);
        ASSERT_EQ(memory->read_byte(virt_addr), 0x55);
    }
};
````

Run the tests using VS Code's integrated terminal:

```bash
cd src/test
g++ -o run_tests test_main.cpp cpu_tests.cpp memory_tests.cpp
./run_tests
```

Test results will appear in VS Code's output pane.

# Magic-1 Emulator Technical Information - Part 13: System Performance Monitoring

## Performance Monitor Implementation

Create a performance monitoring system to track CPU, memory, and I/O metrics:

````cpp
class PerformanceMonitor {
private:
    struct Metrics {
        // CPU metrics
        uint64_t total_cycles;
        uint64_t instructions_executed;
        uint32_t interrupts_handled;
        
        // Memory metrics
        uint32_t memory_reads;
        uint32_t memory_writes;
        uint32_t page_faults;
        
        // Cache metrics
        uint32_t cache_hits;
        uint32_t cache_misses;
        
        // I/O metrics
        uint32_t io_operations;
        uint32_t uart_bytes;
        uint32_t cf_sectors;
    };

    Metrics current;
    std::vector<Metrics> history;
};
````

## Performance Data Collection

````cpp
class PerformanceCollector {
public:
    void sample_metrics() {
        auto now = std::chrono::steady_clock::now();
        
        // Collect CPU metrics
        metrics.instructions_per_second = 
            calculate_ips(cpu->get_instruction_count(), now);
            
        // Memory subsystem metrics
        metrics.page_fault_rate = 
            calculate_rate(mmu->get_page_faults(), now);
            
        // I/O metrics
        metrics.io_throughput = 
            calculate_throughput(io_controller->get_bytes_transferred(), now);
    }
    
    void generate_report(const std::string& filename) {
        std::ofstream report(filename);
        report << "Magic-1 Performance Report\n";
        report << "========================\n\n";
        report << "Instructions/sec: " << metrics.instructions_per_second << "\n";
        report << "Page fault rate: " << metrics.page_fault_rate << "/sec\n";
        report << "I/O throughput: " << metrics.io_throughput << " bytes/sec\n";
    }
};
````

Test the performance monitoring in VS Code:

1. Build the performance monitoring system:
```bash
cd src/perf
g++ -o perf_test performance_monitor.cpp perf_collector.cpp test_perf.cpp
```

2. Run performance tests:
```bash
./perf_test
cat perf_report.txt
```

The performance data will be displayed in VS Code's integrated terminal and written to perf_report.txt.

# Magic-1 Emulator Enhanced Features

## 1. Built-in Debugger Implementation

```cpp
class Magic1Debugger {
    enum DebugCommand {
        STEP,           // Single step
        CONTINUE,       // Continue execution
        BREAKPOINT,     // Set/clear breakpoint
        EXAMINE,        // Examine memory/registers
        MODIFY,         // Modify memory/registers
        DISASSEMBLE,    // Show disassembly
        MICROCODE      // Show current microinstruction
    };

    struct DebugState {
        bool running;
        bool single_step;
        std::vector<uint16_t> breakpoints;
        uint16_t last_pc;
        uint64_t current_micro;
    };
};
```

## 2. Instruction Set Editor

```cpp
class InstructionSetEditor {
public:
    struct Instruction {
        uint16_t opcode;
        std::string mnemonic;
        std::vector<uint64_t> microcode_sequence;
        bool privileged;
    };

    // Load current instruction set
    void load_instruction_set(const std::string& filename) {
        // Parse instruction definitions
        // Format: opcode,mnemonic,microcode_sequence,privileged
    }

    // Save modified instruction set
    void save_instruction_set(const std::string& filename) {
        // Write instruction definitions
    }
};
```

## 3. Microcode Editor

```cpp
class MicrocodeEditor {
public:
    // Edit microcode instruction
    void edit_microinstruction(uint16_t address, uint64_t new_instruction) {
        microcode_rom[address] = new_instruction;
        update_prom_files();
    }

    // Generate new PROM files
    void update_prom_files() {
        for(int prom = 0; prom < 5; prom++) {
            std::string filename = fmt::format("prom{}.hex", prom);
            write_prom_file(filename, prom);
        }
    }
};
```

## 4. Serial Communication Interface

```cpp
class Magic1SerialInterface {
private:
    static constexpr int BAUD_RATE = 9600;
    int serial_fd;

public:
    bool connect_to_magic1(const std::string& port) {
        serial_fd = open(port.c_str(), O_RDWR);
        if (serial_fd < 0) return false;

        // Configure serial port
        struct termios tty;
        tcgetattr(serial_fd, &tty);
        cfsetospeed(&tty, B9600);
        cfsetispeed(&tty, B9600);
        // 8N1 configuration
        tty.c_cflag &= ~PARENB;
        tty.c_cflag &= ~CSTOPB;
        tty.c_cflag &= ~CSIZE;
        tty.c_cflag |= CS8;
        
        return tcsetattr(serial_fd, TCSANOW, &tty) == 0;
    }

    void send_command(const std::string& cmd) {
        write(serial_fd, cmd.c_str(), cmd.length());
    }

    std::string receive_response() {
        char buffer[1024];
        ssize_t n = read(serial_fd, buffer, sizeof(buffer)-1);
        if (n > 0) {
            buffer[n] = '\0';
            return std::string(buffer);
        }
        return "";
    }
};
```

To test in VS Code's integrated terminal:

```bash
# Build enhanced features
cd src
g++ -o magic1_enhanced main.cpp debugger/*.cpp editor/*.cpp serial/*.cpp

# Run with serial connection
./magic1_enhanced --serial /dev/ttyUSB0
```

The debugger interface, instruction set editor, and serial communication can be accessed through the emulator's command interface.

# Magic-1 Emulator Enhanced Features - Part 1: Core Infrastructure

## Debugger Core Implementation

Let's create the base debugger infrastructure:

````cpp
#pragma once

#include <vector>
#include <string>
#include <map>

class DebuggerCore {
    // Debug states
    enum class State {
        RUNNING,
        STOPPED,
        STEPPING,
        WAITING_INPUT
    };

    // Breakpoint definition
    struct Breakpoint {
        uint16_t address;
        bool enabled;
        uint32_t hit_count;
        std::string condition;
    };

    // Register snapshot
    struct RegisterState {
        uint16_t msw;         // Machine Status Word
        uint16_t pc;          // Program Counter
        uint16_t sp;          // Stack Pointer
        uint16_t a, b, c;     // General Purpose Registers
        uint64_t microcode;   // Current microinstruction
    };

public:
    // Core debugger API
    bool set_breakpoint(uint16_t addr, const std::string& condition = "");
    bool step_instruction();
    bool run_until_break();
    RegisterState get_state();
    void dump_memory(uint16_t start, uint16_t length);
};
````

## Memory Inspector Module

````cpp
#pragma once

class MemoryInspector {
public:
    enum class Format {
        HEX,
        DECIMAL,
        ASCII,
        INSTRUCTION
    };

    // Memory view window
    struct MemoryView {
        uint16_t start_address;
        uint16_t length;
        Format display_format;
        bool show_symbols;
    };

    std::string format_memory(const MemoryView& view) {
        std::stringstream output;
        for(uint16_t addr = view.start_address; 
            addr < view.start_address + view.length; 
            addr += 16) {
            
            output << fmt::format("{:04X}: ", addr);
            
            // Format data according to view settings
            for(int i = 0; i < 16; i++) {
                uint8_t value = memory->read_byte(addr + i);
                switch(view.display_format) {
                    case Format::HEX:
                        output << fmt::format("{:02X} ", value);
                        break;
                    // ...other format handlers...
                }
            }
            output << "\n";
        }
        return output.str();
    }
};
````

To test in VS Code:

```bash
cd src/debugger
g++ -o test_debugger test_debugger.cpp core.cpp memory_inspector.cpp
./test_debugger
```

The output will appear in VS Code's integrated terminal.

# Magic-1 Emulator Enhanced Features - Part 2: Instruction Set Editor

### Main Editor Interface

````cpp
class InstructionSetEditor {
private:
    struct InstructionDef {
        uint16_t opcode;
        std::string mnemonic;
        std::vector<uint64_t> microcode;
        bool privileged;
        std::string description;
    };

    std::map<uint16_t, InstructionDef> instruction_set;
    std::string current_file;
    bool modified;

public:
    bool load_instruction_set(const std::string& filename) {
        std::ifstream file(filename);
        if (!file) return false;

        nlohmann::json j;
        file >> j;

        instruction_set.clear();
        for (const auto& inst : j["instructions"]) {
            InstructionDef def;
            def.opcode = inst["opcode"];
            def.mnemonic = inst["mnemonic"];
            def.microcode = inst["microcode"].get<std::vector<uint64_t>>();
            def.privileged = inst["privileged"];
            instruction_set[def.opcode] = def;
        }
        current_file = filename;
        modified = false;
        return true;
    }
};
````

### Instruction Validator

````cpp
class InstructionValidator {
public:
    struct ValidationResult {
        bool valid;
        std::string error;
    };

    ValidationResult validate_instruction(const InstructionDef& inst) {
        ValidationResult result;
        result.valid = true;

        // Check opcode range
        if (inst.opcode > 0xFF) {
            result.valid = false;
            result.error = "Opcode exceeds 8-bit range";
            return result;
        }

        // Validate microcode sequence
        for (const auto& micro : inst.microcode) {
            if (!validate_microinstruction(micro)) {
                result.valid = false;
                result.error = "Invalid microinstruction";
                return result;
            }
        }
        return result;
    }
};
````

### Command Line Interface

````cpp
class EditorCLI {
public:
    void run() {
        while (true) {
            std::string cmd = readline("ISE> ");
            if (cmd == "quit") break;
            
            if (cmd == "load") {
                std::string filename = readline("Filename: ");
                if (!editor.load_instruction_set(filename)) {
                    printf("Error loading instruction set\n");
                }
                continue;
            }

            if (cmd == "edit") {
                edit_instruction();
                continue;
            }

            if (cmd == "save") {
                editor.save_current();
                continue;
            }
        }
    }
};
````

To test the instruction set editor in VS Code:

```bash
cd src/editor
g++ -o ise instruction_editor.cpp instruction_validator.cpp editor_cli.cpp
./ise
```

The editor provides an interactive interface in VS Code's integrated terminal for modifying the Magic-1's instruction set.

# Magic-1 Emulator Enhanced Features - Part 3: Microcode Editor

## Microcode Editor Core

````cpp
class MicrocodeEditor {
private:
    // 56-bit microinstruction format
    struct MicroInstruction {
        uint8_t next;         // Next address field
        uint8_t control;      // Control signals
        uint8_t alu_op;       // ALU operation
        uint8_t bus_ctrl;     // Bus control
        uint8_t reg_ctrl;     // Register control
        uint8_t mem_ctrl;     // Memory control
        uint8_t misc;         // Miscellaneous control
    };

    // PROM storage
    struct PromContent {
        uint8_t data[512];    // 512 bytes per PROM
        bool modified;
        std::string filename;
    } proms[5];

public:
    void load_prom_files(const std::vector<std::string>& filenames) {
        for(int i = 0; i < 5; i++) {
            std::ifstream file(filenames[i], std::ios::binary);
            file.read((char*)proms[i].data, 512);
            proms[i].filename = filenames[i];
            proms[i].modified = false;
        }
    }

    MicroInstruction decode_instruction(uint16_t address) {
        MicroInstruction mi;
        mi.next = proms[0].data[address];
        mi.control = proms[1].data[address];
        mi.alu_op = proms[2].data[address];
        mi.bus_ctrl = proms[3].data[address];
        mi.misc = proms[4].data[address];
        return mi;
    }
};
````

## Microcode Visualization

````cpp
class MicrocodeVisualizer {
public:
    std::string format_instruction(const MicroInstruction& mi) {
        std::stringstream ss;
        ss << fmt::format("Address: {:03X}\n", mi.next);
        ss << "Control Signals:\n";
        ss << fmt::format("  ALU:     {:08b}\n", mi.alu_op);
        ss << fmt::format("  Bus:     {:08b}\n", mi.bus_ctrl);
        ss << fmt::format("  Reg:     {:08b}\n", mi.reg_ctrl);
        ss << fmt::format("  Memory:  {:08b}\n", mi.mem_ctrl);
        ss << fmt::format("  Misc:    {:08b}\n", mi.misc);
        return ss.str();
    }
};
````

Test the microcode editor in VS Code's integrated terminal:

```bash
cd src/microcode/editor
g++ -o micedit microcode_editor.cpp microcode_visualizer.cpp
./micedit
```

This will open an interactive microcode editor. You can:
1. Load PROM files
2. View and edit microinstructions
3. Save modified PROM contents
4. Visualize microcode execution flow

Type 'next' for Part 4: Serial Communication Implementation.

# Magic-1 Emulator Enhanced Features - Part 4: Serial Communication Interface

## Core Serial Communication Module

First, let's create the serial interface for communicating with the real Magic-1:

````cpp
#pragma once

#include <termios.h>
#include <fcntl.h>
#include <unistd.h>
#include <string>
#include <vector>

class Magic1Serial {
private:
    int serial_fd;
    struct termios original_tty;
    
    struct SerialConfig {
        std::string port;
        int baud_rate;
        int data_bits;
        int stop_bits;
        bool parity;
    } config;

public:
    bool connect(const std::string& port = "/dev/ttyUSB0") {
        serial_fd = open(port.c_str(), O_RDWR | O_NOCTTY);
        if (serial_fd < 0) return false;

        // Save original terminal settings
        tcgetattr(serial_fd, &original_tty);
        
        // Configure new settings
        struct termios tty = original_tty;
        cfsetospeed(&tty, B9600);
        cfsetispeed(&tty, B9600);
        
        // 8N1 configuration
        tty.c_cflag &= ~PARENB;  // No parity
        tty.c_cflag &= ~CSTOPB;  // 1 stop bit
        tty.c_cflag &= ~CSIZE;   
        tty.c_cflag |= CS8;      // 8 bits
        
        return tcsetattr(serial_fd, TCSANOW, &tty) == 0;
    }
};
````

## Command Protocol Implementation

````cpp
#pragma once

class Magic1Protocol {
public:
    enum CommandType {
        CMD_READ_MEMORY,
        CMD_WRITE_MEMORY,
        CMD_READ_REGISTER,
        CMD_WRITE_REGISTER,
        CMD_EXECUTE,
        CMD_HALT
    };

    struct Command {
        CommandType type;
        uint16_t address;
        uint16_t data;
        uint8_t length;
    };

    std::vector<uint8_t> encode_command(const Command& cmd) {
        std::vector<uint8_t> packet;
        packet.push_back(0xFF);  // Start marker
        packet.push_back(static_cast<uint8_t>(cmd.type));
        packet.push_back(cmd.address >> 8);
        packet.push_back(cmd.address & 0xFF);
        // ...encode remaining fields...
        return packet;
    }
};
````

## Serial Monitor Interface

````cpp
#pragma once

class SerialMonitor {
private:
    Magic1Serial* serial;
    Magic1Protocol* protocol;
    
    struct MonitorState {
        bool connected;
        std::vector<uint8_t> rx_buffer;
        std::vector<uint8_t> tx_buffer;
        uint32_t errors;
    } state;

public:
    void start_monitoring() {
        while (state.connected) {
            // Read from serial port
            uint8_t buffer[256];
            ssize_t n = read(serial->get_fd(), buffer, sizeof(buffer));
            
            if (n > 0) {
                process_received_data(buffer, n);
            }
            
            // Process any pending commands
            process_command_queue();
        }
    }
};
````

To test the serial communication in VS Code:

1. Create a test file:
````cpp
#include "magic1_serial.h"
#include "magic1_protocol.h"
#include "serial_monitor.h"

int main() {
    Magic1Serial serial;
    if (!serial.connect("/dev/ttyUSB0")) {
        fprintf(stderr, "Failed to connect to Magic-1\n");
        return 1;
    }
    
    // Test communication
    Magic1Protocol::Command cmd;
    cmd.type = Magic1Protocol::CMD_READ_MEMORY;
    cmd.address = 0x0000;
    cmd.length = 16;
    
    auto packet = protocol.encode_command(cmd);
    serial.send(packet);
    
    return 0;
}
````

2. Compile and run:
```bash
cd src/serial
g++ -o test_serial test_serial.cpp magic1_serial.cpp magic1_protocol.cpp serial_monitor.cpp
./test_serial
```

Type 'next' for Part 5: User Interface Implementation.

# Magic-1 Emulator Enhanced Features - Part 5: User Interface Implementation

## Terminal User Interface

Let's create a terminal-based UI for the Magic-1 emulator using ncurses:

````cpp
#pragma once

#include <ncurses.h>
#include <panel.h>
#include <vector>
#include <string>

class TerminalUI {
private:
    // Windows for different views
    WINDOW *reg_win;      // Register display
    WINDOW *code_win;     // Code/disassembly view
    WINDOW *micro_win;    // Microcode view
    WINDOW *mem_win;      // Memory dump
    WINDOW *cmd_win;      // Command input
    
    // Window dimensions and positions
    struct {
        int rows, cols;
        int reg_height;
        int code_height;
        int micro_height;
        int mem_height;
        int cmd_height;
    } layout;

public:
    void init() {
        // Initialize ncurses
        initscr();
        start_color();
        noecho();
        cbreak();
        keypad(stdscr, TRUE);

        // Create color pairs
        init_pair(1, COLOR_WHITE, COLOR_BLUE);    // Headers
        init_pair(2, COLOR_GREEN, COLOR_BLACK);   // Register values
        init_pair(3, COLOR_YELLOW, COLOR_BLACK);  // Memory addresses
        init_pair(4, COLOR_RED, COLOR_BLACK);     // Breakpoints
    }
};
````

## UI Layout Manager

````cpp
#pragma once

class LayoutManager {
public:
    void create_windows() {
        getmaxyx(stdscr, layout.rows, layout.cols);
        
        // Create register window
        reg_win = newwin(layout.reg_height, layout.cols, 0, 0);
        box(reg_win, 0, 0);
        mvwprintw(reg_win, 0, 2, " Registers ");
        
        // Create code window
        code_win = newwin(layout.code_height, layout.cols/2, 
                         layout.reg_height, 0);
        box(code_win, 0, 0);
        mvwprintw(code_win, 0, 2, " Disassembly ");
        
        // Create microcode window
        micro_win = newwin(layout.micro_height, layout.cols/2, 
                          layout.reg_height, layout.cols/2);
        box(micro_win, 0, 0);
        mvwprintw(micro_win, 0, 2, " Microcode ");
    }

    void update_display() {
        update_panels();
        doupdate();
    }
};
````

To test the UI in VS Code's integrated terminal:

```bash
# Install ncurses development package
sudo apt-get install libncurses5-dev

# Compile and run
cd src/ui
g++ -o magic1ui terminal_ui.cpp layout_manager.cpp -lncurses -lpanel
./magic1ui
```

# Magic-1 Emulator Enhanced Features - Part 6: Integration with Debugger

## Debugger UI Integration

Create a new file to integrate the debugger with the terminal UI:

````cpp
#pragma once

class DebuggerUI {
    struct {
        WINDOW* debug_win;     // Debugger control window
        WINDOW* watch_win;     // Watch window
        WINDOW* stack_win;     // Stack trace window
        WINDOW* vars_win;      // Variables window
    } windows;

    struct {
        bool running;
        bool stepping;
        std::vector<uint16_t> breakpoints;
        std::map<uint16_t, std::string> watches;
    } debug_state;

    void update_debug_display() {
        // Update debugger control window
        werase(windows.debug_win);
        box(windows.debug_win, 0, 0);
        mvwprintw(windows.debug_win, 0, 2, " Debug Control ");
        mvwprintw(windows.debug_win, 1, 2, "F5: Continue");
        mvwprintw(windows.debug_win, 2, 2, "F10: Step Over");
        mvwprintw(windows.debug_win, 3, 2, "F11: Step Into");
        wrefresh(windows.debug_win);

        // Update watch window
        werase(windows.watch_win);
        box(windows.watch_win, 0, 0);
        mvwprintw(windows.watch_win, 0, 2, " Watches ");
        int row = 1;
        for(const auto& watch : debug_state.watches) {
            mvwprintw(windows.watch_win, row++, 2, 
                     "0x%04X: %s", watch.first, watch.second.c_str());
        }
        wrefresh(windows.watch_win);
    }
};
````

## Key Command Handler

````cpp
#pragma once

class KeyHandler {
public:
    void process_debug_keys(int key) {
        switch(key) {
            case KEY_F(5):  // Continue
                debugger->continue_execution();
                break;
                
            case KEY_F(10): // Step Over
                debugger->step_over();
                break;
                
            case KEY_F(11): // Step Into
                debugger->step_into();
                break;
                
            case 'b':       // Toggle breakpoint
                uint16_t addr = get_current_address();
                debugger->toggle_breakpoint(addr);
                break;
        }
        update_display();
    }
};
````

Test the debugger UI integration in VS Code's integrated terminal:

```bash
cd src/ui
g++ -o debug_ui debugger_ui.cpp key_handler.cpp -lncurses
./debug_ui
```

# Magic-1 Emulator Enhanced Features - Part 7: Enhanced Memory Visualization

Let's create an advanced memory visualization system that integrates with our debugger.

## Memory View Implementation

````cpp
#include <ncurses.h>
#include <vector>
#include <string>

class MemoryVisualizer {
private:
    WINDOW* mem_window;
    uint16_t current_address;
    int view_mode;  // 0=hex, 1=disasm, 2=mixed

    struct MemoryRegion {
        uint16_t start;
        uint16_t end;
        std::string name;
        bool read_only;
    };

    std::vector<MemoryRegion> memory_map = {
        {0x0000, 0x3FFF, "ROM", true},
        {0x4000, 0x7FFF, "Device SRAM", false},
        {0x8000, 0xF7FF, "Main Memory", false},
        {0xF800, 0xFFFF, "Device Page", false}
    };

public:
    void draw_memory_view() {
        werase(mem_window);
        box(mem_window, 0, 0);
        mvwprintw(mem_window, 0, 2, " Memory View [%s] ", 
                  get_region_name(current_address).c_str());

        for(int i = 0; i < 16; i++) {
            // Address column
            mvwprintw(mem_window, i+1, 2, "%04X:", current_address + (i*16));
            
            // Hex dump
            for(int j = 0; j < 16; j++) {
                uint8_t byte = memory->read_byte(current_address + (i*16) + j);
                mvwprintw(mem_window, i+1, 8 + (j*3), "%02X", byte);
            }
            
            // ASCII representation
            for(int j = 0; j < 16; j++) {
                uint8_t byte = memory->read_byte(current_address + (i*16) + j);
                mvwaddch(mem_window, i+1, 57 + j, 
                        isprint(byte) ? byte : '.');
            }
        }
        wrefresh(mem_window);
    }
};
````

## Memory Region Highlighter

````cpp
class RegionHighlighter {
public:
    void highlight_region(uint16_t address) {
        init_pair(1, COLOR_WHITE, COLOR_BLUE);   // ROM
        init_pair(2, COLOR_GREEN, COLOR_BLACK);  // SRAM
        init_pair(3, COLOR_YELLOW, COLOR_BLACK); // Main Memory
        init_pair(4, COLOR_RED, COLOR_BLACK);    // Device Page

        int color = get_region_color(address);
        wattron(mem_window, COLOR_PAIR(color));
        // Draw highlighted region
        wattroff(mem_window, COLOR_PAIR(color));
    }
};
````

Test the memory visualization in VS Code's integrated terminal:

```bash
cd src/visualization
g++ -o memview memory_view.cpp region_highlighter.cpp -lncurses
./memview
```

# Magic-1 Emulator Enhanced Features - Part 8: Microcode Visualization and Analysis Tools

## Microcode Visualizer Implementation

Let's create tools to visualize and analyze microcode execution:

````cpp
class MicrocodeVisualizer {
    struct MicrocodeState {
        uint64_t current_instruction;
        uint16_t micro_pc;
        uint16_t next_address;
        bool executing;
    };

    WINDOW* micro_win;
    std::vector<std::string> field_names = {
        "Next Address", "Register Latch", "MAR Control",
        "MDR Control", "ALU Op", "Bus Control", "Misc Control"
    };

public:
    void display_current_microinstruction(const MicrocodeState& state) {
        werase(micro_win);
        box(micro_win, 0, 0);
        mvwprintw(micro_win, 0, 2, " Microcode View [PC: %03X] ", 
                  state.micro_pc);

        // Display all microinstruction fields
        int row = 1;
        for(const auto& field : decode_microinstruction(state.current_instruction)) {
            mvwprintw(micro_win, row++, 2, "%-12s: %08b", 
                     field.name.c_str(), field.value);
        }
        wrefresh(micro_win);
    }
};
````

## Microcode Flow Analyzer

````cpp
class MicrocodeFlowAnalyzer {
    struct FlowNode {
        uint16_t address;
        std::vector<uint16_t> next_addresses;
        bool is_conditional;
        bool is_terminal;
    };

    std::map<uint16_t, FlowNode> flow_graph;

public:
    void analyze_microcode_flow(uint16_t start_address) {
        flow_graph.clear();
        std::queue<uint16_t> to_analyze;
        to_analyze.push(start_address);

        while(!to_analyze.empty()) {
            uint16_t current = to_analyze.front();
            to_analyze.pop();

            if(flow_graph.count(current)) continue;

            FlowNode node;
            node.address = current;
            auto instruction = decode_microinstruction(
                microcode_rom[current]);

            // Analyze next address logic
            analyze_next_addresses(instruction, node);

            flow_graph[current] = node;
            
            // Queue discovered addresses
            for(auto next : node.next_addresses) {
                if(!flow_graph.count(next)) {
                    to_analyze.push(next);
                }
            }
        }
    }
};
````

To test these tools in VS Code's integrated terminal:

```bash
cd src/microcode
g++ -o mcview visualizer/microcode_view.cpp analyzer/flow_analyzer.cpp -lncurses
./mcview
```

# Magic-1 Emulator Enhanced Features - Part 9: Integrated Testing System

Let's create a comprehensive testing framework for the Magic-1 emulator.

## Test Framework Core

````cpp
#include <functional>
#include <vector>
#include <string>
#include <chrono>

class Magic1TestFramework {
private:
    struct TestCase {
        std::string name;
        std::string category;
        std::function<bool()> test_func;
        bool passed;
        std::string error_msg;
        std::chrono::milliseconds duration;
    };

    std::vector<TestCase> test_cases;
    bool verbose_output;

public:
    void add_test(const std::string& name, 
                 const std::string& category,
                 std::function<bool()> test) {
        test_cases.push_back({name, category, test, false, "", {}});
    }

    void run_all_tests() {
        int passed = 0, failed = 0;
        
        for(auto& test : test_cases) {
            auto start = std::chrono::steady_clock::now();
            try {
                test.passed = test.test_func();
                if(test.passed) passed++;
                else failed++;
            }
            catch(const std::exception& e) {
                test.passed = false;
                test.error_msg = e.what();
                failed++;
            }
            auto end = std::chrono::steady_clock::now();
            test.duration = std::chrono::duration_cast<std::chrono::milliseconds>
                          (end - start);
        }

        generate_test_report();
    }
};
````

## CPU Test Implementation

````cpp
#include "test_framework.h"

class CPUTest : public Magic1TestFramework {
public:
    CPUTest(Magic1CPU* cpu) : cpu(cpu) {
        add_test("Register Operations", "CPU", [this]() {
            return test_registers();
        });
        
        add_test("ALU Operations", "CPU", [this]() {
            return test_alu_operations();
        });
        
        add_test("Memory Access", "CPU", [this]() {
            return test_memory_access();
        });
    }

private:
    Magic1CPU* cpu;
    
    bool test_registers() {
        cpu->write_register(REG_A, 0x1234);
        return cpu->read_register(REG_A) == 0x1234;
    }
};
````

To run tests in VS Code:

1. Open the integrated terminal
2. Execute:

```bash
cd src/test
g++ -o run_tests test_main.cpp cpu_test.cpp memory_test.cpp microcode_test.cpp
./run_tests --verbose
```

The test results will appear in VS Code's output pane.

# Magic-1 Emulator Enhanced Features - Part 10: System State Analysis Tools

Let's create tools to analyze and monitor the Magic-1's system state.

## State Analyzer Implementation

````cpp
class SystemStateAnalyzer {
private:
    struct SystemState {
        // CPU State
        uint16_t msw;          // Machine Status Word
        uint16_t pc;           // Program Counter
        uint16_t registers[8]; // General registers
        
        // Memory State
        bool paging_enabled;
        uint16_t page_table_base;
        std::vector<bool> dirty_pages;
        
        // Device State
        bool uart_busy;
        bool rtc_interrupt_pending;
        bool cf_card_active;
    };

    // Track historical states for analysis
    std::vector<SystemState> state_history;
    size_t max_history_size = 1000;

public:
    void capture_current_state() {
        if (state_history.size() >= max_history_size) {
            state_history.erase(state_history.begin());
        }
        
        SystemState current;
        // Capture CPU state
        current.msw = cpu->get_msw();
        current.pc = cpu->get_pc();
        memcpy(current.registers, cpu->get_registers(), 
               sizeof(current.registers));
        
        state_history.push_back(current);
    }
    
    void analyze_transitions() {
        for (size_t i = 1; i < state_history.size(); i++) {
            detect_state_changes(state_history[i-1], state_history[i]);
        }
    }
};
````

## State Change Detector

````cpp
class StateChangeDetector {
public:
    struct StateChange {
        std::string component;
        std::string description;
        uint64_t timestamp;
        int severity;  // 0=info, 1=warning, 2=error
    };

    std::vector<StateChange> detect_state_changes(
        const SystemState& prev, 
        const SystemState& current) {
        
        std::vector<StateChange> changes;
        
        // Check mode changes
        if ((prev.msw & MSW_MODE_MASK) != 
            (current.msw & MSW_MODE_MASK)) {
            changes.push_back({
                "CPU",
                "Mode change: " + 
                mode_to_string(prev.msw) + " -> " +
                mode_to_string(current.msw),
                get_timestamp(),
                0
            });
        }
        
        // Check for unexpected transitions
        if (detect_anomaly(prev, current)) {
            changes.push_back({
                "System",
                "Anomalous state transition detected",
                get_timestamp(),
                2
            });
        }
        
        return changes;
    }
};
````

Test the state analysis tools in VS Code's integrated terminal:

```bash
cd src/analysis
g++ -o state_analyzer state_analyzer.cpp change_detector.cpp
./state_analyzer
```

The analyzer will show state transitions and any detected anomalies in the system's operation.

# Magic-1 Emulator Enhanced Features - Part 11: Performance Profiling Tools

Let's create a performance profiling system for the Magic-1 emulator.

## Core Performance Profiler

````cpp
#include <chrono>
#include <map>
#include <string>
#include <vector>

class Magic1Profiler {
private:
    struct ProfileMetric {
        uint64_t cycles;
        uint64_t instructions;
        uint64_t memory_reads;
        uint64_t memory_writes;
        uint64_t cache_hits;
        uint64_t cache_misses;
        std::chrono::microseconds execution_time;
    };

    struct FunctionProfile {
        std::string name;
        uint16_t start_address;
        uint16_t end_address;
        uint32_t call_count;
        ProfileMetric metrics;
    };

    std::map<uint16_t, FunctionProfile> function_profiles;
    ProfileMetric current_metrics;
    bool profiling_active;

public:
    void start_profiling() {
        profiling_active = true;
        reset_metrics();
    }

    void update_metrics() {
        if (!profiling_active) return;
        
        current_metrics.cycles++;
        if (cpu->is_instruction_complete()) {
            current_metrics.instructions++;
        }
    }
};
````

## Memory Access Profiler

````cpp
class MemoryProfiler {
private:
    struct AccessPattern {
        uint16_t address;
        bool is_read;
        uint64_t timestamp;
        uint16_t size;
    };

    std::vector<AccessPattern> access_history;
    std::map<uint16_t, uint32_t> hotspots;

public:
    void record_access(uint16_t addr, bool read, uint16_t size) {
        if (access_history.size() >= MAX_HISTORY) {
            access_history.erase(access_history.begin());
        }
        
        access_history.push_back({
            addr,
            read,
            get_timestamp(),
            size
        });

        // Update hotspots
        hotspots[addr & 0xFFF0]++;
    }

    void generate_heatmap() {
        // Generate memory access heatmap
        for (const auto& spot : hotspots) {
            printf("0x%04X: %s\n", 
                   spot.first, 
                   generate_heat_bar(spot.second));
        }
    }
};
````

Test the profiling tools in VS Code's integrated terminal:

```bash
cd src/profiler
g++ -o profiler_test core_profiler.cpp memory_profiler.cpp -O2
./profiler_test
```

# Magic-1 Emulator Enhanced Features - Part 12: Configuration Management System

Let's implement a flexible configuration system for the Magic-1 emulator.

## Core Configuration Manager

````cpp
#include <nlohmann/json.hpp>
#include <fstream>
#include <string>

class ConfigManager {
private:
    nlohmann/json config;
    std::string config_path;

    struct EmulatorConfig {
        // System Configuration
        struct {
            uint32_t rom_size;
            uint32_t ram_size;
            bool paging_enabled;
            std::string microcode_path;
        } system;

        // Device Configuration
        struct {
            std::string serial_port;
            int baud_rate;
            std::string cf_image_path;
        } devices;

        // Debug Configuration
        struct {
            bool debug_enabled;
            std::string log_level;
            std::string log_file;
            bool profile_enabled;
        } debug;
    } current_config;

public:
    bool load_config(const std::string& config_file) {
        try {
            std::ifstream f(config_file);
            config = nlohmann::json::parse(f);
            parse_config();
            return true;
        } catch (const std::exception& e) {
            return false;
        }
    }
};
````

## Configuration File Example

Create a `magic1_config.json` in your project root:

````json
{
    "system": {
        "rom_size": 16384,
        "ram_size": 131072,
        "paging_enabled": true,
        "microcode_path": "/path/to/proms/"
    },
    "devices": {
        "serial_port": "/dev/ttyUSB0",
        "baud_rate": 9600,
        "cf_image_path": "/path/to/cf_image.img"
    },
    "debug": {
        "enabled": true,
        "log_level": "INFO",
        "log_file": "magic1_emu.log",
        "profile_enabled": true
    }
}
````

Test the configuration system in VS Code:

1. Create test file:
````cpp
// filepath: src/config/test_config.cpp
#include "config_manager.h"
#include <iostream>

int main() {
    ConfigManager config;
    if (!config.load_config("../../magic1_config.json")) {
        std::cerr << "Failed to load configuration\n";
        return 1;
    }
    
    // Test configuration values
    config.print_current_config();
    return 0;
}
````

2. Build and run in VS Code's integrated terminal:
```bash
cd src/config
g++ -o test_config test_config.cpp -I/usr/include/nlohmann
./test_config
```

# Magic-1 Emulator Enhanced Features - Part 13: Logging and Error Handling System

Let's implement a robust logging and error handling system:

````cpp
#include <spdlog/spdlog.h>
#include <spdlog/sinks/rotating_file_sink.h>
#include <spdlog/sinks/stdout_color_sinks.h>

class Magic1Logger {
private:
    std::shared_ptr<spdlog::logger> logger;
    static constexpr size_t MAX_FILE_SIZE = 1048576 * 5;  // 5MB
    static constexpr size_t MAX_FILES = 3;

public:
    bool init(const std::string& log_file) {
        try {
            auto console_sink = std::make_shared<spdlog::sinks::stdout_color_sink_mt>();
            auto file_sink = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(
                log_file, MAX_FILE_SIZE, MAX_FILES);

            std::vector<spdlog::sink_ptr> sinks {console_sink, file_sink};
            logger = std::make_shared<spdlog::logger>("magic1", sinks.begin(), sinks.end());
            
            logger->set_pattern("[%Y-%m-%d %H:%M:%S.%e] [%^%l%$] [%t] %v");
            logger->set_level(spdlog::level::debug);
            
            return true;
        } catch (const spdlog::spdlog_ex& ex) {
            return false;
        }
    }
};
````

Create an error handling system:

````cpp
class Magic1ErrorHandler {
public:
    enum class ErrorSeverity {
        INFO,
        WARNING,
        ERROR,
        FATAL
    };

    struct Error {
        ErrorSeverity severity;
        std::string message;
        std::string component;
        uint64_t timestamp;
        uint16_t pc;           // CPU state when error occurred
        uint16_t instruction;  // Current instruction
    };

    void handle_error(const Error& error) {
        logger->log(
            get_log_level(error.severity),
            "[{}] {} (PC: {:04X}, Inst: {:04X})",
            error.component,
            error.message,
            error.pc,
            error.instruction
        );

        if (error.severity == ErrorSeverity::FATAL) {
            throw std::runtime_error(error.message);
        }
    }
};
````

Test the logging system in VS Code's integrated terminal:

```bash
# Install spdlog
sudo apt-get install libspdlog-dev

# Compile and run test
cd src/logging
g++ -o test_logging test_logging.cpp -lspdlog
./test_logging
```

Check the log file and console output in VS Code's terminal/output panes.

# Magic-1 Emulator Enhanced Features - Part 14: Real-time Monitoring System

Let's create a real-time monitoring system for the Magic-1 emulator.

## System Monitor Core

````cpp
#include <atomic>
#include <thread>
#include <queue>

class SystemMonitor {
private:
    struct MonitoringMetrics {
        // CPU Metrics
        uint32_t instructions_per_second;
        float cpu_utilization;
        uint16_t current_pc;
        
        // Memory Metrics
        uint32_t memory_reads;
        uint32_t memory_writes;
        float cache_hit_ratio;
        
        // Device Status
        bool uart_active;
        bool rtc_interrupt_pending;
        uint32_t cf_card_operations;
        
        // Timestamp
        std::chrono::system_clock::time_point timestamp;
    };

    std::atomic<bool> monitoring_active;
    std::thread monitor_thread;
    std::queue<MonitoringMetrics> metrics_queue;
    static constexpr size_t MAX_QUEUE_SIZE = 1000;

public:
    void start_monitoring() {
        monitoring_active = true;
        monitor_thread = std::thread([this]() {
            while(monitoring_active) {
                collect_metrics();
                std::this_thread::sleep_for(std::chrono::milliseconds(100));
            }
        });
    }
};
````

## Real-time Statistics Collector

````cpp
class StatisticsCollector {
public:
    struct SystemStatistics {
        // Performance Stats
        double avg_instructions_per_second;
        double avg_memory_operations_per_second;
        double avg_device_operations_per_second;
        
        // System Health
        float system_load;
        uint32_t error_count;
        uint32_t warning_count;
        
        // Time Window
        std::chrono::seconds window_size;
    };

    SystemStatistics collect_statistics() {
        SystemStatistics stats;
        auto now = std::chrono::steady_clock::now();
        
        // Calculate averages over time window
        stats.avg_instructions_per_second = 
            calculate_instruction_rate(now);
        stats.avg_memory_operations_per_second = 
            calculate_memory_operation_rate(now);
            
        return stats;
    }
};
````

To test the monitoring system in VS Code's integrated terminal:

```bash
cd src/monitor
g++ -o monitor_test system_monitor.cpp statistics_collector.cpp -pthread
./monitor_test
```

The monitoring system will display real-time statistics in VS Code's output pane.

# Magic-1 Emulator Enhanced Features - Part 15: System Recovery and State Persistence

Let's implement a system for saving and restoring emulator state and handling recovery scenarios.

## State Persistence Manager

````cpp
class StatePersistenceManager {
    struct SystemState {
        // CPU State
        struct {
            uint16_t msw;
            uint16_t pc;
            uint16_t sp;
            uint16_t registers[8];
            uint64_t cycle_count;
        } cpu;

        // Memory State 
        struct {
            std::vector<uint8_t> ram;
            std::vector<uint8_t> device_sram;
            bool paging_enabled;
            uint16_t page_table_base;
        } memory;

        // Device State
        struct {
            uint8_t uart_registers[8];
            uint8_t rtc_state;
            std::vector<uint8_t> cf_card_buffer;
        } devices;

        // Timestamp and metadata
        uint64_t timestamp;
        std::string version;
        std::string description;
    };

    bool save_state(const std::string& filename) {
        try {
            nlohmann::json state;
            capture_current_state(state);
            
            std::ofstream file(filename);
            file << state.dump(4);
            return true;
        } catch (const std::exception& e) {
            logger->error("Failed to save state: {}", e.what());
            return false;
        }
    }
};
````

## Recovery Handler

````cpp
class RecoveryHandler {
    enum class RecoveryAction {
        CONTINUE,
        RESTART,
        RESTORE_CHECKPOINT,
        HALT
    };

    struct RecoveryPoint {
        uint64_t timestamp;
        std::string description;
        std::string state_file;
        bool valid;
    };

    RecoveryAction handle_error(const std::string& error) {
        logger->warn("Handling error: {}", error);
        
        // Try to recover from last valid state
        if (auto checkpoint = find_latest_checkpoint()) {
            if (restore_checkpoint(*checkpoint)) {
                return RecoveryAction::CONTINUE;
            }
        }
        
        return RecoveryAction::HALT;
    }
};
````

Test the recovery system in VS Code's integrated terminal:

```bash
cd src/recovery
g++ -o recovery_test state_manager.cpp recovery_handler.cpp
./recovery_test
```

This will demonstrate state saving/loading and recovery from simulated errors.


# Magic-1 CF Card Image Editor

Let's create a system to edit the contents of CF card images while maintaining Magic-1 filesystem compatibility.

## CF Card Image Manager

````cpp
class CFCardImageManager {
private:
    struct FileEntry {
        char name[16];        // Magic-1 filename format
        uint16_t start_sector;
        uint16_t size;        // In sectors
        uint8_t attributes;   // File attributes
        uint8_t reserved[8];  // Reserved for filesystem
    };

    struct DirectoryBlock {
        uint16_t magic;       // Magic number for directory
        uint16_t num_entries;
        FileEntry entries[32];
        uint8_t reserved[32]; // Reserved for filesystem
    };

    std::vector<uint8_t> card_image;
    DirectoryBlock root_dir;
    static constexpr uint16_t SECTOR_SIZE = 512;
    static constexpr uint16_t DIR_START_SECTOR = 2;

public:
    bool mount_image(const std::string& filename) {
        std::ifstream file(filename, std::ios::binary);
        if (!file) return false;

        // Read entire CF card image
        card_image.assign(
            std::istreambuf_iterator<char>(file),
            std::istreambuf_iterator<char>());

        // Read root directory
        memcpy(&root_dir, 
               &card_image[DIR_START_SECTOR * SECTOR_SIZE],
               sizeof(DirectoryBlock));

        return root_dir.magic == 0x4D31; // "M1"
    }

    bool add_file(const std::string& host_path, 
                 const std::string& m1_filename) {
        // Validate filename length for Magic-1
        if (m1_filename.length() > 15) return false;

        // Read host file
        std::ifstream file(host_path, std::ios::binary);
        if (!file) return false;

        std::vector<uint8_t> contents(
            std::istreambuf_iterator<char>(file),
            std::istreambuf_iterator<char>());

        // Find free sectors
        uint16_t needed_sectors = 
            (contents.size() + SECTOR_SIZE - 1) / SECTOR_SIZE;
        uint16_t start_sector = find_free_sectors(needed_sectors);

        // Add directory entry
        FileEntry entry{};
        strncpy(entry.name, m1_filename.c_str(), 15);
        entry.start_sector = start_sector;
        entry.size = needed_sectors;

        // Write file contents to image
        for(uint16_t i = 0; i < needed_sectors; i++) {
            write_sector(start_sector + i,
                        &contents[i * SECTOR_SIZE]);
        }

        return true;
    }
};
````

## Interactive CF Card Editor

````cpp
class CFCardEditor {
public:
    void run_editor() {
        while(true) {
            std::cout << "CF Card Editor > ";
            std::string cmd;
            std::getline(std::cin, cmd);

            if(cmd == "ls") {
                list_files();
            }
            else if(cmd.substr(0,3) == "add") {
                add_file_interactive();
            }
            else if(cmd.substr(0,3) == "rm") {
                remove_file(cmd.substr(3));
            }
            else if(cmd == "help") {
                show_help();
            }
            else if(cmd == "exit") {
                break;
            }
        }
    }
};
````

Test the CF card editor in VS Code's integrated terminal:

```bash
cd src/cfcard
g++ -o cf_editor image_manager.cpp editor.cpp
./cf_editor system.img
```

This will open an interactive editor for the CF card image. You can:
- List files
- Add new files
- Remove files
- Extract files
- View file contents

The editor maintains Magic-1 filesystem compatibility while allowing easy modification of the CF card contents.

# Magic-1 Emulator Enhanced Features - Part 17: CF Card Filesystem Management

## CF Card Filesystem Implementation

First, let's create a proper filesystem manager for the Magic-1 CF card:

````cpp
#include <vector>
#include <string>
#include <cstdint>

class Magic1Filesystem {
private:
    // Magic-1 filesystem constants
    static constexpr uint16_t SECTOR_SIZE = 512;
    static constexpr uint16_t ROOT_DIR_SECTOR = 2;
    static constexpr uint16_t SECTORS_PER_IMAGE = 256;
    
    struct FileSystemHeader {
        uint16_t magic;           // Magic number 'M1'
        uint8_t version;          // Filesystem version
        uint8_t flags;            // Filesystem flags
        uint16_t total_sectors;   // Total sectors on device
        uint16_t free_sectors;    // Number of free sectors
        uint8_t reserved[8];      // Reserved for future use
    } __attribute__((packed));
    
    struct DirectoryEntry {
        char name[16];           // Zero-terminated filename
        uint16_t start_sector;   // Starting sector
        uint16_t sector_count;   // Number of sectors
        uint8_t attributes;      // File attributes
        uint8_t checksum;        // Entry checksum
        uint8_t reserved[8];     // Reserved for future use
    } __attribute__((packed));
    
public:
    bool mount(const std::vector<uint8_t>& image_data) {
        if (image_data.size() < SECTOR_SIZE * 3) {
            return false;
        }
        
        // Read filesystem header
        FileSystemHeader header;
        memcpy(&header, &image_data[SECTOR_SIZE], sizeof(header));
        
        // Verify magic number
        if (header.magic != 0x314D) { // '1M'
            return false;
        }
        
        // Read root directory
        read_directory(image_data);
        return true;
    }
    
    void list_files() {
        for (const auto& entry : directory) {
            if (entry.name[0] != 0) {
                printf("%-16s %5d sectors  %c%c%c\n",
                    entry.name,
                    entry.sector_count,
                    entry.attributes & 0x01 ? 'R' : '-',
                    entry.attributes & 0x02 ? 'W' : '-',
                    entry.attributes & 0x04 ? 'X' : '-');
            }
        }
    }
};
````

To test this implementation in VS Code:

1. Create a test file:
````cpp
#include "filesystem.h"
#include <iostream>

int main() {
    // Load CF card image
    std::ifstream cf_image("magic1.img", std::ios::binary);
    std::vector<uint8_t> image_data(
        (std::istreambuf_iterator<char>(cf_image)),
        std::istreambuf_iterator<char>()
    );
    
    Magic1Filesystem fs;
    if (!fs.mount(image_data)) {
        std::cerr << "Failed to mount filesystem\n";
        return 1;
    }
    
    fs.list_files();
    return 0;
}
````

2. Build and run in VS Code's integrated terminal:
```bash
cd src/cfcard
g++ -o test_fs test_filesystem.cpp -Wall -Wextra
./test_fs
```


# Magic-1 Emulator Enhanced Features - Part 18: File Operations Implementation

## File System Operations
Let's implement comprehensive file operations for the Magic-1 CF card filesystem.

### File Operations Manager

````cpp
class Magic1FileOperations {
private:
    struct FileDescriptor {
        DirectoryEntry* entry;
        uint16_t current_sector;
        uint16_t sector_offset;
        uint8_t access_mode;
        bool modified;
    };

    std::vector<FileDescriptor> open_files;
    Magic1Filesystem* fs;

public:
    enum AccessMode {
        READ = 0x01,
        WRITE = 0x02,
        APPEND = 0x04
    };

    bool create_file(const char* name, uint16_t initial_size) {
        // Validate filename against Magic-1 constraints
        if (strlen(name) > 15 || !is_valid_filename(name)) {
            return false;
        }

        DirectoryEntry entry{};
        strncpy(entry.name, name, 15);
        entry.start_sector = allocate_sectors(initial_size);
        entry.sector_count = initial_size;
        entry.attributes = 0x03;  // RW access
        entry.checksum = calculate_checksum(&entry);

        return add_directory_entry(entry);
    }

    FileDescriptor* open_file(const char* name, uint8_t mode) {
        auto* entry = find_directory_entry(name);
        if (!entry) return nullptr;

        // Validate access permissions
        if ((mode & WRITE) && !(entry->attributes & 0x02)) {
            return nullptr;
        }

        FileDescriptor fd{};
        fd.entry = entry;
        fd.current_sector = entry->start_sector;
        fd.sector_offset = 0;
        fd.access_mode = mode;
        fd.modified = false;

        open_files.push_back(fd);
        return &open_files.back();
    }
};
````

### File System Utility Functions

````cpp
class Magic1FSUtils {
public:
    static bool is_valid_filename(const char* name) {
        // Magic-1 filename constraints
        if (!name || !*name) return false;
        
        // Check length and valid characters
        size_t len = strlen(name);
        if (len > 15) return false;

        for (size_t i = 0; i < len; i++) {
            char c = name[i];
            if (!isalnum(c) && c != '.' && c != '_') {
                return false;
            }
        }
        return true;
    }

    static uint8_t calculate_checksum(const DirectoryEntry* entry) {
        uint8_t sum = 0;
        const uint8_t* data = (const uint8_t*)entry;
        // Skip checksum field itself
        for (size_t i = 0; i < sizeof(DirectoryEntry)-1; i++) {
            sum += data[i];
        }
        return ~sum + 1;  // Two's complement
    }
};
````

To test these implementations in VS Code:

1. Open integrated terminal
2. Run these commands:

```bash
cd src/cfcard
g++ -o test_ops test_file_operations.cpp file_operations.cpp fs_utils.cpp -Wall -Wextra
./test_ops
```

# Magic-1 Emulator Enhanced Features - Part 19: File Content Operations

## File Content Manager
Let's implement functions to manipulate file contents while maintaining Magic-1 compatibility:

````cpp
#include <vector>
#include <cstdint>
#include <string>

class FileContentManager {
private:
    static constexpr uint16_t SECTOR_SIZE = 512;
    static constexpr uint16_t MAX_FILE_SIZE = 65535;

    struct FileBuffer {
        std::vector<uint8_t> data;
        bool modified;
        uint16_t current_position;
    };

public:
    ssize_t read_file_content(FileDescriptor* fd, uint8_t* buffer, size_t count) {
        if (!(fd->access_mode & AccessMode::READ)) {
            return -1;
        }

        size_t bytes_read = 0;
        while (bytes_read < count) {
            // Read current sector
            uint8_t sector_buffer[SECTOR_SIZE];
            if (!read_sector(fd->current_sector, sector_buffer)) {
                break;
            }

            // Copy data from sector
            size_t remaining = SECTOR_SIZE - fd->sector_offset;
            size_t to_copy = std::min(remaining, count - bytes_read);
            memcpy(buffer + bytes_read, 
                   sector_buffer + fd->sector_offset, 
                   to_copy);

            bytes_read += to_copy;
            fd->sector_offset += to_copy;

            // Move to next sector if needed
            if (fd->sector_offset >= SECTOR_SIZE) {
                fd->current_sector++;
                fd->sector_offset = 0;
            }
        }

        return bytes_read;
    }

    bool write_file_content(FileDescriptor* fd, 
                          const uint8_t* buffer, 
                          size_t count) {
        if (!(fd->access_mode & AccessMode::WRITE)) {
            return false;
        }

        size_t bytes_written = 0;
        while (bytes_written < count) {
            uint8_t sector_buffer[SECTOR_SIZE];
            
            // Read existing sector if we're not overwriting completely
            if (fd->sector_offset > 0 || 
                (count - bytes_written) < SECTOR_SIZE) {
                read_sector(fd->current_sector, sector_buffer);
            }

            // Copy data to sector buffer
            size_t remaining = SECTOR_SIZE - fd->sector_offset;
            size_t to_copy = std::min(remaining, count - bytes_written);
            memcpy(sector_buffer + fd->sector_offset,
                   buffer + bytes_written,
                   to_copy);

            // Write sector back
            if (!write_sector(fd->current_sector, sector_buffer)) {
                return false;
            }

            bytes_written += to_copy;
            fd->sector_offset += to_copy;
            fd->modified = true;

            // Move to next sector if needed
            if (fd->sector_offset >= SECTOR_SIZE) {
                fd->current_sector++;
                fd->sector_offset = 0;
            }
        }

        return true;
    }
};
````

Test these operations in VS Code's integrated terminal:

```bash
cd src/cfcard
g++ -o test_content file_content_manager.cpp file_operations.cpp fs_utils.cpp
./test_content
```

The test program will demonstrate reading and writing file contents while maintaining Magic-1 filesystem compatibility.

# Magic-1 Emulator Enhanced Features - Part 20: File System Integrity

## File System Integrity Checker

Let's implement a comprehensive integrity checking and repair system for the Magic-1 CF card filesystem:

````cpp
class FilesystemIntegrityChecker {
private:
    struct IntegrityReport {
        uint32_t total_sectors;
        uint32_t used_sectors;
        uint32_t free_sectors;
        uint32_t bad_sectors;
        std::vector<std::string> errors;
        std::vector<std::string> warnings;
    };

    Magic1Filesystem* fs;
    IntegrityReport report;

public:
    bool check_filesystem_integrity() {
        report = IntegrityReport{};
        
        // Check filesystem header
        if (!verify_fs_header()) {
            report.errors.push_back("Invalid filesystem header");
            return false;
        }

        // Check directory structure
        verify_directory_entries();

        // Check sector allocation
        verify_sector_allocation();

        // Check file checksums
        verify_file_checksums();

        return report.errors.empty();
    }
};
````

## Repair Functions

````cpp
class FilesystemRepair {
public:
    enum class RepairAction {
        REBUILD_DIRECTORY,
        RECOVER_LOST_CLUSTERS,
        FIX_CHECKSUMS,
        REALLOCATE_BAD_SECTORS
    };

    bool repair_filesystem() {
        // Take backup before repairs
        if (!backup_filesystem()) {
            return false;
        }

        bool success = true;
        success &= rebuild_directory();
        success &= recover_lost_clusters();
        success &= fix_checksums();
        success &= reallocate_bad_sectors();

        return success;
    }

    bool rebuild_directory() {
        std::vector<DirectoryEntry> recovered_entries;
        
        // Scan all sectors for valid file headers
        for (uint32_t sector = 0; sector < fs->total_sectors; sector++) {
            if (is_valid_file_header(sector)) {
                DirectoryEntry entry = reconstruct_directory_entry(sector);
                recovered_entries.push_back(entry);
            }
        }

        return write_recovered_directory(recovered_entries);
    }
};
````

Test the integrity checker in VS Code's integrated terminal:

```bash
cd src/cfcard
g++ -o fsck fs_integrity.cpp fs_repair.cpp
./fsck magic1.img
```

This will check the filesystem integrity and attempt repairs if needed. The results will be shown in VS Code's output pane.

# Magic-1 Emulator Enhanced Features - Part 21: Filesystem Backup and Restore

Let's implement a robust backup and restore system for the Magic-1 CF card filesystem.

### Filesystem Backup Manager

First, let's create a backup manager that handles both full and incremental backups:

````cpp
class Magic1BackupManager {
private:
    struct BackupHeader {
        uint32_t magic;          // 'M1BK'
        uint8_t version;         // Backup format version
        uint8_t backup_type;     // 0=full, 1=incremental
        uint32_t timestamp;      // Unix timestamp
        uint16_t num_files;      // Number of files in backup
        uint8_t checksum[32];    // SHA-256 of backup content
    } __attribute__((packed));

    struct BackupFileEntry {
        char name[16];           // Original filename
        uint32_t size;          // File size in bytes
        uint32_t timestamp;     // File modification time
        uint16_t attributes;    // Original file attributes
        uint8_t checksum[32];   // SHA-256 of file content
    } __attribute__((packed));

public:
    bool create_backup(const std::string& backup_path) {
        try {
            // Open backup file
            std::ofstream backup(backup_path, std::ios::binary);
            if (!backup) return false;

            // Write backup header
            BackupHeader header{
                .magic = 0x4B42314D,  // 'M1BK'
                .version = 1,
                .backup_type = 0,     // Full backup
                .timestamp = static_cast<uint32_t>(time(nullptr)),
                .num_files = count_files()
            };

            backup.write(reinterpret_cast<char*>(&header), sizeof(header));

            // Backup each file
            for (const auto& file : enumerate_files()) {
                if (!backup_file(backup, file)) {
                    return false;
                }
            }

            return true;
        } catch (const std::exception& e) {
            logger->error("Backup failed: {}", e.what());
            return false;
        }
    }
};
````

### Restore Manager

Now let's implement the restore functionality:

````cpp
class Magic1RestoreManager {
private:
    // Tracks restore progress
    struct RestoreProgress {
        uint32_t total_files;
        uint32_t restored_files;
        uint32_t failed_files;
        std::vector<std::string> errors;
    } progress;

public:
    bool restore_from_backup(const std::string& backup_path) {
        try {
            // Open and validate backup
            std::ifstream backup(backup_path, std::ios::binary);
            if (!backup || !validate_backup_header(backup)) {
                return false;
            }

            // Clear filesystem if full restore
            BackupHeader header;
            backup.read(reinterpret_cast<char*>(&header), sizeof(header));
            if (header.backup_type == 0) {
                format_filesystem();
            }

            // Restore files
            for (uint16_t i = 0; i < header.num_files; i++) {
                if (!restore_file(backup)) {
                    progress.failed_files++;
                } else {
                    progress.restored_files++;
                }
            }

            return progress.failed_files == 0;
        } catch (const std::exception& e) {
            logger->error("Restore failed: {}", e.what());
            return false;
        }
    }
};
````

Test the backup and restore functionality in VS Code's integrated terminal:

```bash
cd src/cfcard
g++ -o backup_test backup_manager.cpp restore_manager.cpp -lcrypto
./backup_test magic1.img
```

This will create a backup of your Magic-1 CF card image and verify its integrity. The backup file can be used to restore the filesystem to a known good state.

# Magic-1 Emulator Enhanced Features - Part 22: Filesystem Versioning and Snapshots

## Snapshot Management System

First, let's implement a versioning system for the Magic-1 filesystem:

````cpp
class Magic1VersionControl {
private:
    struct SnapshotHeader {
        uint32_t magic;          // 'M1SN'
        uint32_t version;        // Snapshot version number
        uint32_t timestamp;      // Unix timestamp
        uint32_t parent_version; // Previous version (0 if none)
        uint8_t description[64]; // User-provided description
        uint8_t checksum[32];    // SHA-256 of snapshot content
    };

    struct FileVersion {
        char name[16];          // Magic-1 filename
        uint32_t version;       // File version number
        uint32_t size;          // File size in bytes
        uint8_t checksum[32];   // Content checksum
    };

public:
    bool create_snapshot(const std::string& description) {
        try {
            SnapshotHeader header{
                .magic = 0x4E53314D,  // 'M1SN'
                .version = get_next_version(),
                .timestamp = static_cast<uint32_t>(time(nullptr)),
                .parent_version = current_version
            };
            
            strncpy(reinterpret_cast<char*>(header.description), 
                   description.c_str(), 63);

            // Store snapshot in special system area
            uint32_t snapshot_sector = find_snapshot_sector();
            write_snapshot_header(snapshot_sector, header);
            
            // Save current file versions
            std::vector<FileVersion> files;
            for (const auto& file : enumerate_files()) {
                files.push_back(create_file_version(file));
            }
            
            write_file_versions(snapshot_sector + 1, files);
            update_current_version(header.version);
            
            return true;
        } catch (const std::exception& e) {
            logger->error("Snapshot creation failed: {}", e.what());
            return false;
        }
    }
};
````

To test the versioning system in VS Code's integrated terminal:

```bash
# Compile and run the version control test
cd src/cfcard
g++ -o version_test version_control.cpp -lcrypto
./version_test magic1.img
```

This will demonstrate:
1. Creating snapshots
2. Managing versions
3. Tracking file changes
4. Restoring previous versions

The snapshot system maintains compatibility with the Magic-1 filesystem by storing version data in reserved system sectors.

# Magic-1 Emulator SLIP Implementation

Let's implement SLIP (Serial Line Internet Protocol) support for the Magic-1 emulator to enable network connectivity similar to the real hardware.

## SLIP Protocol Implementation

````cpp
class SlipProtocol {
private:
    static constexpr uint8_t SLIP_END = 0xC0;
    static constexpr uint8_t SLIP_ESC = 0xDB;
    static constexpr uint8_t SLIP_ESC_END = 0xDC;
    static constexpr uint8_t SLIP_ESC_ESC = 0xDD;

    // Buffer for packet assembly
    std::vector<uint8_t> receive_buffer;
    std::vector<uint8_t> transmit_buffer;

public:
    // Encode packet for SLIP transmission
    std::vector<uint8_t> encode_packet(const std::vector<uint8_t>& packet) {
        std::vector<uint8_t> encoded;
        encoded.push_back(SLIP_END);  // Start packet

        for(uint8_t byte : packet) {
            if(byte == SLIP_END) {
                encoded.push_back(SLIP_ESC);
                encoded.push_back(SLIP_ESC_END);
            } else if(byte == SLIP_ESC) {
                encoded.push_back(SLIP_ESC);
                encoded.push_back(SLIP_ESC_ESC);
            } else {
                encoded.push_back(byte);
            }
        }

        encoded.push_back(SLIP_END);  // End packet
        return encoded;
    }

    // Decode received SLIP data
    std::optional<std::vector<uint8_t>> decode_packet(uint8_t byte) {
        static bool escape = false;
        
        if(byte == SLIP_END) {
            if(!receive_buffer.empty()) {
                auto packet = receive_buffer;
                receive_buffer.clear();
                return packet;
            }
            return std::nullopt;
        }

        if(byte == SLIP_ESC) {
            escape = true;
            return std::nullopt;
        }

        if(escape) {
            if(byte == SLIP_ESC_END) {
                receive_buffer.push_back(SLIP_END);
            } else if(byte == SLIP_ESC_ESC) {
                receive_buffer.push_back(SLIP_ESC);
            }
            escape = false;
        } else {
            receive_buffer.push_back(byte);
        }

        return std::nullopt;
    }
};
````

## UART Integration with SLIP

````cpp
class UartSlip : public UartDevice {
private:
    SlipProtocol slip;
    TunInterface tun;  // Virtual network interface
    bool slip_enabled;

public:
    UartSlip() : slip_enabled(false) {
        // Initialize TUN interface for network connectivity
        if(tun.create("magic1")) {
            slip_enabled = true;
        }
    }

    void write_data(uint8_t data) override {
        if(!slip_enabled) {
            UartDevice::write_data(data);
            return;
        }

        // Process SLIP data
        if(auto packet = slip.decode_packet(data)) {
            // Forward decoded packet to TUN interface
            tun.write_packet(*packet);
        }
    }

    uint8_t read_data() override {
        if(!slip_enabled) {
            return UartDevice::read_data();
        }

        // Check TUN interface for outgoing packets
        if(auto packet = tun.read_packet()) {
            auto encoded = slip.encode_packet(*packet);
            // Queue encoded data for transmission
            transmit_buffer.insert(
                transmit_buffer.end(),
                encoded.begin(),
                encoded.end()
            );
        }

        // Return next byte from transmit buffer
        if(!transmit_buffer.empty()) {
            uint8_t data = transmit_buffer.front();
            transmit_buffer.erase(transmit_buffer.begin());
            return data;
        }

        return 0;
    }
};
````

Test the SLIP implementation in VS Code's integrated terminal:

```bash
# Install TUN/TAP prerequisites
sudo apt-get install uml-utilities

# Build and test SLIP implementation
cd src/network
g++ -o slip_test slip.cpp uart_slip.cpp tun_interface.cpp
sudo ./slip_test

# Create TUN interface (needs root)
sudo ip tuntap add mode tun name magic1
sudo ip link set magic1 up
sudo ip addr add 192.168.7.1/24 dev magic1
```

This implementation allows the emulator to:
1. Communicate using SLIP protocol
2. Create a virtual network interface
3. Exchange packets with the host system
4. Maintain compatibility with the real Magic-1's networking capabilities

# Magic-1 Network Stack Implementation - TUN/TAP Interface

Let's implement the network stack for Magic-1 emulator using TUN/TAP interfaces.

## Core Network Interface

````cpp
#include <fcntl.h>
#include <linux/if.h>
#include <linux/if_tun.h>
#include <sys/ioctl.h>
#include <vector>

class TunInterface {
private:
    int tun_fd;
    std::string interface_name;
    static constexpr int MTU = 1500;

public:
    bool create(const std::string& name) {
        struct ifreq ifr;
        int err;

        tun_fd = open("/dev/net/tun", O_RDWR);
        if (tun_fd < 0) {
            return false;
        }

        memset(&ifr, 0, sizeof(ifr));
        ifr.ifr_flags = IFF_TUN | IFF_NO_PI;
        strncpy(ifr.ifr_name, name.c_str(), IFNAMSIZ);

        err = ioctl(tun_fd, TUNSETIFF, &ifr);
        if (err < 0) {
            close(tun_fd);
            return false;
        }

        interface_name = name;
        return true;
    }

    std::vector<uint8_t> read_packet() {
        std::vector<uint8_t> buffer(MTU);
        int len = read(tun_fd, buffer.data(), buffer.size());
        if (len > 0) {
            buffer.resize(len);
            return buffer;
        }
        return std::vector<uint8_t>();
    }

    bool write_packet(const std::vector<uint8_t>& packet) {
        return write(tun_fd, packet.data(), packet.size()) == 
               static_cast<ssize_t>(packet.size());
    }
};
````

## Network Configuration Script

Create a setup script for the TUN interface:

````bash
#!/bin/bash

# Create TUN interface
sudo ip tuntap add dev magic1 mode tun
sudo ip link set magic1 up

# Configure IP addressing
sudo ip addr add 192.168.7.1/24 dev magic1

# Enable IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1

# Setup NAT for internet access
sudo iptables -t nat -A POSTROUTING -s 192.168.7.0/24 -o eth0 -j MASQUERADE
````

Make the script executable and run it:

```bash
chmod +x scripts/setup_network.sh
sudo ./scripts/setup_network.sh
```

This creates the network interface and sets up routing for the Magic-1 emulator. The emulator will be able to communicate with the host system and access the internet through NAT, just like the real Magic-1.

# Magic-1 Network Stack - SLIP Handler Implementation

Let's implement a robust SLIP handler that integrates with both the emulator's UART and the host system's network stack.

### Core SLIP Handler

````cpp
#include <queue>
#include <mutex>
#include <condition_variable>

class SlipHandler {
private:
    enum class SlipState {
        IDLE,
        RECEIVING,
        ESCAPING
    };

    struct SlipStatistics {
        uint32_t packets_received;
        uint32_t packets_sent;
        uint32_t errors;
        uint32_t bytes_received;
        uint32_t bytes_sent;
    } stats;

    std::queue<std::vector<uint8_t>> tx_queue;
    std::vector<uint8_t> rx_buffer;
    SlipState state;
    std::mutex mutex;
    std::condition_variable cv;

public:
    void process_byte(uint8_t byte) {
        std::lock_guard<std::mutex> lock(mutex);
        
        switch(state) {
            case SlipState::IDLE:
                if(byte == SLIP_END) {
                    state = SlipState::RECEIVING;
                    rx_buffer.clear();
                }
                break;

            case SlipState::RECEIVING:
                if(byte == SLIP_END) {
                    if(!rx_buffer.empty()) {
                        handle_complete_packet();
                    }
                    state = SlipState::IDLE;
                } else if(byte == SLIP_ESC) {
                    state = SlipState::ESCAPING;
                } else {
                    rx_buffer.push_back(byte);
                }
                break;

            case SlipState::ESCAPING:
                if(byte == SLIP_ESC_END) {
                    rx_buffer.push_back(SLIP_END);
                } else if(byte == SLIP_ESC_ESC) {
                    rx_buffer.push_back(SLIP_ESC);
                }
                state = SlipState::RECEIVING;
                break;
        }
    }
};
````

### UART Integration Layer

````cpp
class UartSlipInterface {
private:
    SlipHandler slip;
    TunInterface tun;
    bool slip_enabled;
    std::thread network_thread;

public:
    void handle_uart_interrupt() {
        if(!slip_enabled) return;

        // Handle received data from UART
        while(uart->has_data()) {
            uint8_t data = uart->read_data();
            slip.process_byte(data);
        }

        // Check for network packets to send
        if(auto packet = tun.read_packet()) {
            enqueue_packet(*packet);
        }
    }
};
````

Test the SLIP implementation in VS Code's integrated terminal:

```bash
# Build the SLIP handler
cd src/network
g++ -o slip_test slip_handler.cpp uart_slip_interface.cpp -pthread

# Run tests
./slip_test
```

This implementation:
- Handles SLIP protocol encapsulation/decapsulation
- Manages packet queuing and transmission
- Provides statistics and error tracking
- Integrates with the Magic-1's UART emulation
- Maintains thread safety for concurrent operation

# Magic-1 Network Stack - Packet Handler Implementation

Let's create a robust packet handling system that integrates with the SLIP protocol and TUN interface.

First, create the packet handler:

````cpp
#include <atomic>
#include <thread>
#include <queue>
#include <mutex>

class PacketHandler {
    struct PacketStats {
        std::atomic<uint64_t> packets_received{0};
        std::atomic<uint64_t> packets_sent{0};
        std::atomic<uint64_t> bytes_received{0};
        std::atomic<uint64_t> bytes_sent{0};
        std::atomic<uint64_t> errors{0};
    } stats;

    struct NetworkPacket {
        std::vector<uint8_t> data;
        uint64_t timestamp;
        bool outbound;
    };

    std::queue<NetworkPacket> tx_queue;
    std::queue<NetworkPacket> rx_queue;
    std::mutex queue_mutex;
    std::atomic<bool> running{false};
    std::thread worker_thread;

public:
    void start() {
        running = true;
        worker_thread = std::thread([this]() {
            while (running) {
                process_queues();
                std::this_thread::sleep_for(std::chrono::milliseconds(1));
            }
        });
    }

    void queue_packet(const std::vector<uint8_t>& data, bool outbound) {
        std::lock_guard<std::mutex> lock(queue_mutex);
        auto& queue = outbound ? tx_queue : rx_queue;
        queue.push({data, get_timestamp(), outbound});
    }

private:
    void process_queues() {
        std::lock_guard<std::mutex> lock(queue_mutex);
        
        // Process outbound packets
        while (!tx_queue.empty()) {
            auto packet = tx_queue.front();
            if (send_packet(packet)) {
                stats.packets_sent++;
                stats.bytes_sent += packet.data.size();
            } else {
                stats.errors++;
            }
            tx_queue.pop();
        }

        // Process inbound packets
        while (!rx_queue.empty()) {
            auto packet = rx_queue.front();
            if (process_received_packet(packet)) {
                stats.packets_received++;
                stats.bytes_received += packet.data.size();
            } else {
                stats.errors++;
            }
            rx_queue.pop();
        }
    }
};
````

Create a test file to verify the packet handler:

````cpp
#include "packet_handler.h"
#include <gtest/gtest.h>

TEST(PacketHandlerTest, BasicPacketHandling) {
    PacketHandler handler;
    
    // Create test packet
    std::vector<uint8_t> test_data = {0x45, 0x00, 0x00, 0x28}; // IPv4 header
    
    // Queue outbound packet
    handler.queue_packet(test_data, true);
    
    // Verify statistics
    EXPECT_EQ(handler.get_stats().packets_sent, 1);
    EXPECT_EQ(handler.get_stats().bytes_sent, test_data.size());
    EXPECT_EQ(handler.get_stats().errors, 0);
}
````

Run the tests in VS Code's integrated terminal:

```bash
cd src/network
g++ -o test_packet test_packet_handler.cpp -lgtest -lgtest_main -pthread
./test_packet
```

# Magic-1 Network Stack - Statistics and Monitoring

Let's implement network monitoring and statistics tracking for the Magic-1 emulator's network stack.

### Network Statistics Manager

````cpp
#include <atomic>
#include <chrono>
#include <string>
#include <map>

class NetworkStats {
private:
    struct InterfaceStats {
        std::atomic<uint64_t> rx_packets{0};
        std::atomic<uint64_t> tx_packets{0};
        std::atomic<uint64_t> rx_bytes{0};
        std::atomic<uint64_t> tx_bytes{0};
        std::atomic<uint64_t> rx_errors{0};
        std::atomic<uint64_t> tx_errors{0};
        std::atomic<uint64_t> collisions{0};
        std::chrono::steady_clock::time_point last_update;
    };

    std::map<std::string, InterfaceStats> interfaces;
    std::mutex stats_mutex;

public:
    void update_stats(const std::string& interface, 
                     const std::vector<uint8_t>& packet, 
                     bool is_tx) {
        std::lock_guard<std::mutex> lock(stats_mutex);
        auto& stats = interfaces[interface];
        
        if (is_tx) {
            stats.tx_packets++;
            stats.tx_bytes += packet.size();
        } else {
            stats.rx_packets++;
            stats.rx_bytes += packet.size();
        }
        stats.last_update = std::chrono::steady_clock::now();
    }

    std::string get_stats_report() {
        std::stringstream ss;
        std::lock_guard<std::mutex> lock(stats_mutex);

        for (const auto& [iface, stats] : interfaces) {
            ss << fmt::format("Interface: {}\n", iface);
            ss << fmt::format("  RX: {} packets, {} bytes\n", 
                            stats.rx_packets.load(), 
                            stats.rx_bytes.load());
            ss << fmt::format("  TX: {} packets, {} bytes\n", 
                            stats.tx_packets.load(), 
                            stats.tx_bytes.load());
            ss << fmt::format("  Errors: RX={}, TX={}\n", 
                            stats.rx_errors.load(), 
                            stats.tx_errors.load());
        }
        return ss.str();
    }
};
````

### Network Monitor Implementation

````cpp
#include <ncurses.h>

class NetworkMonitor {
private:
    NetworkStats& stats;
    WINDOW* stats_win;
    bool running;
    std::thread update_thread;

public:
    NetworkMonitor(NetworkStats& stats) : stats(stats) {
        initscr();
        start_color();
        init_pair(1, COLOR_GREEN, COLOR_BLACK);
        init_pair(2, COLOR_RED, COLOR_BLACK);
        
        stats_win = newwin(LINES-2, COLS-2, 1, 1);
        box(stats_win, 0, 0);
    }

    void start() {
        running = true;
        update_thread = std::thread([this]() {
            while (running) {
                update_display();
                std::this_thread::sleep_for(
                    std::chrono::milliseconds(100));
            }
        });
    }

    void update_display() {
        werase(stats_win);
        box(stats_win, 0, 0);
        mvwprintw(stats_win, 0, 2, " Magic-1 Network Monitor ");
        
        std::string report = stats.get_stats_report();
        mvwprintw(stats_win, 2, 2, "%s", report.c_str());
        
        wrefresh(stats_win);
    }
};
````

Test the network monitoring in VS Code's integrated terminal:

```bash
cd src/network
g++ -o netmon network_monitor.cpp network_stats.cpp -lncurses -pthread
./netmon
```

This will show a real-time display of network statistics for the Magic-1 emulator's network interface.

# Magic-1 Network Stack - Packet Capture and Analysis

Let's implement packet capture and analysis capabilities for debugging the Magic-1's network communications:

````cpp
#include <pcap/pcap.h>
#include <thread>
#include <atomic>
#include <filesystem>

class PacketCapture {
private:
    pcap_t* pcap_handle;
    pcap_dumper_t* dumper;
    std::string capture_file;
    std::atomic<bool> capturing{false};
    std::thread capture_thread;
    
    struct CaptureStats {
        uint64_t packets_captured;
        uint64_t bytes_captured;
        std::chrono::steady_clock::time_point start_time;
    } stats;

public:
    bool start_capture(const std::string& interface_name) {
        char errbuf[PCAP_ERRBUF_SIZE];
        
        pcap_handle = pcap_create(interface_name.c_str(), errbuf);
        if (!pcap_handle) {
            return false;
        }

        // Set capture parameters
        pcap_set_snaplen(pcap_handle, 65535);
        pcap_set_promisc(pcap_handle, 1);
        pcap_set_timeout(pcap_handle, 1000);

        // Create output file
        capture_file = fmt::format("magic1_capture_{}.pcap", 
                                 std::time(nullptr));
        dumper = pcap_dump_open(pcap_handle, capture_file.c_str());

        capturing = true;
        capture_thread = std::thread(&PacketCapture::capture_loop, this);
        return true;
    }

    void capture_loop() {
        struct pcap_pkthdr* header;
        const u_char* packet;
        
        while (capturing) {
            int ret = pcap_next_ex(pcap_handle, &header, &packet);
            if (ret == 1) {
                pcap_dump((u_char*)dumper, header, packet);
                stats.packets_captured++;
                stats.bytes_captured += header->len;
            }
        }
    }
};
````

To build and test the packet capture:

1. Install required dependencies:
```bash
sudo apt-get install libpcap-dev
```

2. Create a test file:

````cpp
#include "packet_capture.h"
#include <gtest/gtest.h>

TEST(PacketCaptureTest, BasicCapture) {
    PacketCapture capture;
    ASSERT_TRUE(capture.start_capture("magic1"));
    
    // Wait for some packets
    std::this_thread::sleep_for(std::chrono::seconds(5));
    
    auto stats = capture.get_stats();
    EXPECT_GT(stats.packets_captured, 0);
    EXPECT_GT(stats.bytes_captured, 0);
}
````

3. Build and run in VS Code's integrated terminal:
```bash
cd src/network
g++ -o test_capture test_capture.cpp -lpcap -lgtest -lgtest_main -pthread
./test_capture
```

The captured packets can be analyzed using Wireshark or tcpdump to debug Magic-1's network communications.

# Magic-1 Protocol Analysis System

Let's implement a protocol analyzer specifically for Magic-1's SLIP and network communications:

````cpp
#include <memory>
#include <vector>
#include <string>

class ProtocolAnalyzer {
    struct Packet {
        uint64_t timestamp;
        std::vector<uint8_t> raw_data;
        uint16_t protocol;
        std::string source;
        std::string destination;
    };

    struct ProtocolStats {
        uint32_t slip_packets;
        uint32_t ip_packets;
        uint32_t tcp_packets;
        uint32_t udp_packets;
        uint32_t malformed;
    } stats;

public:
    enum class Protocol {
        SLIP = 0x1000,
        IP = 0x0800,
        TCP = 0x06,
        UDP = 0x11
    };

    std::string analyze_packet(const std::vector<uint8_t>& packet) {
        std::stringstream analysis;
        
        // SLIP frame analysis
        if (is_slip_frame(packet)) {
            stats.slip_packets++;
            analysis << format_slip_header(packet);
            
            // Extract IP packet from SLIP frame
            auto ip_packet = extract_ip_packet(packet);
            if (ip_packet) {
                stats.ip_packets++;
                analysis << format_ip_header(*ip_packet);
            }
        }
        
        return analysis.str();
    }
};
````

Create a live protocol analysis window:

````cpp
#include <ncurses.h>
#include <panel.h>

class ProtocolDisplay {
private:
    WINDOW* packet_win;
    WINDOW* stats_win;
    std::queue<std::string> packet_log;
    static constexpr size_t MAX_LOG_ENTRIES = 100;

public:
    void init() {
        // Setup ncurses windows
        initscr();
        start_color();
        init_pair(1, COLOR_GREEN, COLOR_BLACK);  // SLIP
        init_pair(2, COLOR_BLUE, COLOR_BLACK);   // IP
        init_pair(3, COLOR_YELLOW, COLOR_BLACK); // TCP/UDP
        
        int max_y, max_x;
        getmaxyx(stdscr, max_y, max_x);
        
        packet_win = newwin(max_y-5, max_x, 0, 0);
        stats_win = newwin(5, max_x, max_y-5, 0);
        
        scrollok(packet_win, TRUE);
    }

    void update_display(const std::string& packet_analysis) {
        packet_log.push(packet_analysis);
        if (packet_log.size() > MAX_LOG_ENTRIES) {
            packet_log.pop();
        }
        
        werase(packet_win);
        for (const auto& entry : packet_log) {
            waddstr(packet_win, entry.c_str());
        }
        wrefresh(packet_win);
    }
};
````

Test the protocol analyzer in VS Code's integrated terminal:

```bash
cd src/network
g++ -o protocol_test protocol_analyzer.cpp protocol_display.cpp -lncurses
./protocol_test
```

This will show a live display of analyzed packets, with color-coded protocol information and statistics.



# Magic-1 Protocol Analysis - SLIP-Specific Features

Let's enhance our protocol analyzer with SLIP-specific features for Magic-1's network communications.

First, create a dedicated SLIP analyzer:

````cpp
class SlipAnalyzer {
public:
    struct SlipFrame {
        uint64_t timestamp;
        std::vector<uint8_t> raw_data;
        std::vector<uint8_t> decoded_data;
        bool valid_checksum;
        uint16_t frame_length;
        std::string direction;  // "Magic-1 -> Host" or "Host -> Magic-1"
    };

    struct SlipAnalysis {
        uint32_t total_frames;
        uint32_t valid_frames;
        uint32_t invalid_frames;
        double average_frame_size;
        uint32_t escape_sequences;
        std::vector<SlipFrame> recent_frames;
    } analysis;

    SlipAnalysis analyze_stream(const std::vector<uint8_t>& stream) {
        SlipAnalysis current;
        SlipFrame frame;
        bool in_frame = false;
        bool in_escape = false;

        for(const auto& byte : stream) {
            switch(byte) {
                case SLIP_END:
                    if(in_frame && !frame.raw_data.empty()) {
                        finalize_frame(frame, current);
                    }
                    frame = SlipFrame();
                    in_frame = true;
                    break;

                case SLIP_ESC:
                    in_escape = true;
                    current.escape_sequences++;
                    break;

                default:
                    if(in_frame) {
                        if(in_escape) {
                            handle_escape_sequence(byte, frame);
                            in_escape = false;
                        } else {
                            frame.raw_data.push_back(byte);
                        }
                    }
            }
        }

        return current;
    }
};
````

Now create a SLIP-specific display component:

````cpp
class SlipDisplay {
private:
    WINDOW* main_win;
    WINDOW* detail_win;
    std::vector<SlipAnalyzer::SlipFrame> frame_history;
    static constexpr size_t MAX_HISTORY = 1000;

public:
    void update_display(const SlipAnalyzer::SlipAnalysis& analysis) {
        werase(main_win);
        box(main_win, 0, 0);
        mvwprintw(main_win, 0, 2, " Magic-1 SLIP Monitor ");

        // Display statistics
        mvwprintw(main_win, 2, 2, "Total Frames: %d", analysis.total_frames);
        mvwprintw(main_win, 3, 2, "Valid/Invalid: %d/%d", 
                 analysis.valid_frames, analysis.invalid_frames);
        mvwprintw(main_win, 4, 2, "Avg Frame Size: %.2f", 
                 analysis.average_frame_size);
        
        // Display recent frames
        int row = 6;
        for(const auto& frame : analysis.recent_frames) {
            display_frame(row++, frame);
        }
        
        wrefresh(main_win);
    }
};
````

Test the SLIP analyzer in VS Code's integrated terminal:

```bash
cd src/network
g++ -o slip_analyzer_test slip_analyzer.cpp slip_display.cpp -lncurses
./slip_analyzer_test
```

This implementation provides:
- Real-time SLIP frame analysis
- Frame validation and statistics
- Escape sequence handling
- Detailed frame inspection
- Historical frame tracking
