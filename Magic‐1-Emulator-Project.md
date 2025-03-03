Collecting workspace informationFiltering to most relevant information# Magic-1 Emulator Implementation Guide

I'll help you implement the Magic-1 emulator based on the specifications in the "Magic-1 Emulator Project - Cleaned Doc.c" document. Let's start by setting up the project structure.

## Project Setup

First, let's create our project directory structure:

```bash
mkdir -p Magic1-emu/{src,include}
```

Now, let's start implementing the emulator components. Looking at the files mentioned in the document, we need to create:

1. Header files in include:
   - cpu.h
   - memory.h
   - io.h
   - emulator.h
   - monitor.h

2. Implementation files in src:
   - main.c
   - cpu.c
   - memory.c
   - io.c
   - emulator.c
   - monitor.c

## First Step: Implementing the emulator_shutdown() Function

Let's focus first on implementing the `emulator_shutdown()` function in the emulator.c file:

```c
// File: Magic1-emu/src/emulator.c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "../include/emulator.h"

// Emulator state
static bool running = false;
static bool test_mode = false;
static int test_status = 0;

// Breakpoints
#define MAX_BREAKPOINTS 16
static word_t breakpoints[MAX_BREAKPOINTS];
static int num_breakpoints = 0;

// ... other functions and implementations ...

void emulator_shutdown(void) {
    // Stop execution first
    emulator_stop();
    
    // Close peripherals
    io_shutdown();
    
    // Any other cleanup needed
    printf("Magic-1 emulator shut down\n");
}

// ... rest of emulator.c implementation ...
```

To make this work, we also need to ensure that `io_shutdown()` is properly implemented in `io.c`:

```c
// File: Magic1-emu/src/io.c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <pthread.h>
#include <unistd.h>
#include "../include/io.h"

// ... other IO functions and state variables ...

void io_shutdown(void) {
    // If we've implemented any of these peripheral systems, close them
    // Otherwise, these can be stubs for now
    // audio_close();
    // display_close();
    // nic_close();
    // cf_close();
    
    // Shut down any active threads or resources
    // Stop and clean up UART thread if applicable
    
    printf("I/O subsystem shut down\n");
}

// ... rest of io.c implementation ...
```

And we need to ensure the function is declared in the emulator.h file:

```c
// File: Magic1-emu/include/emulator.h

#ifndef MAGIC1_EMULATOR_H
#define MAGIC1_EMULATOR_H

#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
#include "cpu.h"
#include "memory.h"
#include "io.h"

// Emulator control
void emulator_init(void);
void emulator_run(void);
void emulator_step(void);
void emulator_stop(void);
void emulator_reset(void);
void emulator_shutdown(void);  // The function we're implementing
int emulator_load_rom(const char* filename);
bool emulator_is_running(void);

// Debug interfaces
void emulator_dump_registers(void);
void emulator_dump_memory(word_t start, word_t length);
void emulator_disasm_memory(word_t start, word_t length);
void emulator_set_breakpoint(word_t address);
void emulator_clear_breakpoint(word_t address);
void emulator_list_breakpoints(void);

// Testing support
void emulator_enable_test_mode(void);
int emulator_get_test_status(void);
void emulator_print_test_report(void);

#endif // MAGIC1_EMULATOR_H
```

Similarly, we need to declare `io_shutdown()` in io.h:

```c
// File: Magic1-emu/include/io.h

#ifndef MAGIC1_IO_H
#define MAGIC1_IO_H

#include <stdint.h>
#include <stdbool.h>
#include "cpu.h"

// Device addresses
#define UART0_BASE      0xFFF0  // Primary serial port
#define UART1_BASE      0xFFE0  // Secondary serial port
#define RTC_BASE        0xFFD0  // Real-time clock
#define IDE_8255_BASE   0xFFB0  // IDE interface
#define POST_CODE       0xFFC0  // POST code output
#define SWITCHES_BASE   0xFFA0  // Front panel switches
#define CF_BASE         0xFF98  // Compact Flash interface

// I/O functions
void io_init(void);
byte_t io_read_byte(word_t address);
void io_write_byte(word_t address, byte_t value);
word_t io_read_word(word_t address);
void io_write_word(word_t address, word_t value);
void io_set_switches(byte_t value);
byte_t io_get_switches(void);
void io_shutdown(void);  // The function we need

// UART specific functions
void uart_putc(int uart_num, char c);
int uart_getc(int uart_num);
bool uart_has_data(int uart_num);
void uart_set_callback(int uart_num, void (*callback)(char));

#endif // MAGIC1_IO_H
```

This implementation ensures that:
1. The emulator stops execution first by calling `emulator_stop()`
2. It properly closes peripherals by calling `io_shutdown()`
3. It outputs a message indicating the emulator has been shut down

The function will need to be called from appropriate places such as:
- When the user quits the emulator via the monitor interface
- When the main program is shutting down
- In signal handlers that might be set up to handle program termination

To continue with the implementation of other parts of the emulator, let me know by saying "next step".


# Step 3: CPU Implementation

Let's implement the CPU components in `cpu.c`. The Magic-1 CPU has various registers and flags that need to be properly implemented:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "../include/cpu.h"
#include "../include/memory.h"

// CPU registers
cpu_registers_t registers;

// Machine status word (MSW)
static word_t msw = 0;

// Program counter
static word_t pc = 0;

// General purpose registers
static word_t r[8];

// Temporary register for instruction execution
static word_t temp_reg = 0;

// Initialize the CPU
void cpu_init(void) {
    // Reset all registers to zero
    cpu_reset();
    
    printf("CPU initialized\n");
}

// Reset the CPU state
void cpu_reset(void) {
    // Clear all registers
    for (int i = 0; i < 8; i++) {
        r[i] = 0;
    }
    
    // Reset program counter to ROM start
    pc = 0x0000;
    
    // Reset MSW flags
    msw = 0;
    
    // Clear page table base
    registers.ptb = 0;
    
    // Clear temp register
    temp_reg = 0;
    
    // Disable paging
    paging_off();
    
    printf("CPU reset\n");
}

// Set a CPU flag in the MSW
void cpu_set_flag(uint16_t flag, int value) {
    if (value) {
        msw |= flag;  // Set flag
    } else {
        msw &= ~flag; // Clear flag
    }
}

// Get a CPU flag from the MSW
int cpu_get_flag(uint16_t flag) {
    return (msw & flag) ? 1 : 0;
}

// Set the program counter
void cpu_set_pc(word_t address) {
    pc = address;
}

// Get the program counter
word_t cpu_get_pc(void) {
    return pc;
}

// Read a general purpose register
word_t cpu_read_register(int reg_num) {
    if (reg_num >= 0 && reg_num < 8) {
        return r[reg_num];
    }
    printf("Error: Invalid register number %d\n", reg_num);
    return 0;
}

// Write to a general purpose register
void cpu_write_register(int reg_num, word_t value) {
    if (reg_num >= 0 && reg_num < 8) {
        r[reg_num] = value;
    } else {
        printf("Error: Invalid register number %d\n", reg_num);
    }
}

// Get the current MSW
word_t cpu_get_msw(void) {
    return msw;
}

// Set the MSW
void cpu_set_msw(word_t value) {
    msw = value;
    
    // Update paging state based on MSW
    if (msw & FLAG_PAGING) {
        paging_on();
    } else {
        paging_off();
    }
}

// Fetch the next instruction byte
static byte_t fetch_byte(void) {
    byte_t value = memory_read_byte(pc);
    pc++;
    return value;
}

// Fetch the next instruction word
static word_t fetch_word(void) {
    word_t value = memory_read_word(pc);
    pc += 2;
    return value;
}

// Execute a single instruction and return number of cycles
int cpu_execute_instruction(void) {
    // Save the PC at the start of instruction for potential exception handling
    word_t start_pc = pc;
    
    // Fetch the instruction opcode
    byte_t opcode = fetch_byte();
    
    // Default cycle count (will be adjusted based on instruction)
    int cycles = 1;
    
    // Decode and execute the instruction based on opcode
    switch (opcode) {
        // For now, we'll implement a simple NOP as a placeholder
        case 0x00:  // NOP - No operation
            cycles = 1;
            break;
            
        // More instructions will be implemented in the next step
            
        default:
            printf("Error: Unknown opcode 0x%02X at PC=0x%04X\n", opcode, start_pc);
            // In real hardware this would cause an illegal instruction exception
            return -1;
    }
    
    return cycles;
}

// Dump CPU state for debugging
void cpu_dump_state(void) {
    printf("CPU State:\n");
    printf("PC: 0x%04X  MSW: 0x%04X (", pc, msw);
    
    // Print individual flags
    printf("%c", cpu_get_flag(FLAG_Z) ? 'Z' : '-');
    printf("%c", cpu_get_flag(FLAG_N) ? 'N' : '-');
    printf("%c", cpu_get_flag(FLAG_C) ? 'C' : '-');
    printf("%c", cpu_get_flag(FLAG_V) ? 'V' : '-');
    printf("%c", cpu_get_flag(MSW_INT_ENABLE) ? 'I' : '-');
    printf("%c", cpu_get_flag(MSW_SUPERVISOR) ? 'S' : '-');
    printf("%c", cpu_get_flag(MSW_TRAP_ENABLE) ? 'T' : '-');
    printf("%c", cpu_get_flag(FLAG_PAGING) ? 'P' : '-');
    printf(")\n");
    
    // Print general purpose registers
    for (int i = 0; i < 8; i += 2) {
        printf("R%d: 0x%04X  R%d: 0x%04X\n", i, r[i], i+1, r[i+1]);
    }
    
    printf("PTB: 0x%04X\n", registers.ptb);
}
```

Now let's update the `cpu.h` file to include all the functions and definitions we've implemented:

```c
#ifndef MAGIC1_CPU_H
#define MAGIC1_CPU_H

#include <stdint.h>
#include <stdbool.h>

// Magic-1 has 16-bit architecture
typedef uint16_t word_t;
typedef uint8_t byte_t;

// CPU Registers
typedef struct {
    word_t ptb;          // Page table base
} cpu_registers_t;

// Flag bits in MSW
#define FLAG_Z      0x01  // Zero
#define FLAG_N      0x02  // Negative
#define FLAG_C      0x04  // Carry
#define FLAG_V      0x08  // Overflow
#define FLAG_PAGING 0x80  // Paging enabled

// CPU flags in MSW register
#define MSW_INT_ENABLE  0x10    // Interrupt enable flag
#define MSW_SUPERVISOR  0x20    // Supervisor mode flag
#define MSW_TRAP_ENABLE 0x40    // Trap enable flag

// Function prototypes
void cpu_init(void);
void cpu_reset(void);
int cpu_execute_instruction(void);
void cpu_dump_state(void);
void cpu_set_flag(uint16_t flag, int value);
int cpu_get_flag(uint16_t flag);
void cpu_set_pc(word_t address);
word_t cpu_get_pc(void);
word_t cpu_read_register(int reg_num);
void cpu_write_register(int reg_num, word_t value);
word_t cpu_get_msw(void);
void cpu_set_msw(word_t value);

extern cpu_registers_t registers;

#endif // MAGIC1_CPU_H
```

This implementation provides the fundamental CPU components:

1. CPU initialization and reset
2. Flag handling functions
3. Register access and manipulation
4. Basic instruction execution structure (with a placeholder NOP instruction)
5. Program counter management
6. CPU state dump for debugging

In the next step, we'll implement the emulator controller and I/O subsystem, which will allow us to run the CPU, manage memory, and handle input/output operations. Let me know when you're ready by saying "next step".