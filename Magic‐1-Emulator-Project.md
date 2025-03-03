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

# Step 4: I/O Subsystem Implementation

Let's implement the I/O subsystem in `io.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <pthread.h>
#include <unistd.h>
#include "../include/io.h"

// I/O device memory
static byte_t io_memory[256];  // 256 bytes of I/O space (0xFF00-0xFFFF)

// UART state
typedef struct {
    byte_t data;          // Data register
    byte_t status;        // Status register
    byte_t control;       // Control register
    bool has_data;        // Flag to indicate data is available
    void (*callback)(char); // Character received callback
    pthread_t thread;     // Thread for UART input simulation
    bool thread_active;   // Flag to control thread
} uart_t;

static uart_t uart[2];  // Two UARTs: 0 and 1

// Front panel switches state
static byte_t switches_value = 0;

// POST code value
static byte_t post_code_value = 0;

// UART status register bits
#define UART_STATUS_RX_READY  0x01  // Data available to read
#define UART_STATUS_TX_READY  0x02  // Transmitter ready to send

// UART control register bits
#define UART_CONTROL_RX_INT  0x01  // Enable receive interrupts
#define UART_CONTROL_TX_INT  0x02  // Enable transmit interrupts

// Thread function for simulating UART input
static void* uart_input_thread(void* arg) {
    int uart_num = *((int*)arg);
    free(arg);  // Free the argument memory
    
    while (uart[uart_num].thread_active) {
        // Check if there's a character available from stdin (non-blocking)
        fd_set readfds;
        struct timeval tv;
        
        FD_ZERO(&readfds);
        FD_SET(STDIN_FILENO, &readfds);
        tv.tv_sec = 0;
        tv.tv_usec = 100000;  // 100ms timeout
        
        if (select(STDIN_FILENO+1, &readfds, NULL, NULL, &tv) > 0) {
            char c;
            if (read(STDIN_FILENO, &c, 1) > 0) {
                // Store the character in the UART data register
                uart[uart_num].data = c;
                uart[uart_num].has_data = true;
                uart[uart_num].status |= UART_STATUS_RX_READY;
                
                // Call the callback if registered
                if (uart[uart_num].callback) {
                    uart[uart_num].callback(c);
                }
            }
        }
        
        // Small delay to prevent tight loop
        usleep(10000);  // 10ms
    }
    
    return NULL;
}

// Initialize the I/O subsystem
void io_init(void) {
    // Clear all I/O memory
    memset(io_memory, 0, sizeof(io_memory));
    
    // Initialize UARTs
    for (int i = 0; i < 2; i++) {
        uart[i].data = 0;
        uart[i].status = UART_STATUS_TX_READY;  // TX always ready initially
        uart[i].control = 0;
        uart[i].has_data = false;
        uart[i].callback = NULL;
        uart[i].thread_active = false;
    }
    
    // Start UART0 input thread (console)
    uart[0].thread_active = true;
    int* uart_num = malloc(sizeof(int));
    *uart_num = 0;
    pthread_create(&uart[0].thread, NULL, uart_input_thread, uart_num);
    
    // Initialize switches and POST code
    switches_value = 0;
    post_code_value = 0;
    
    printf("I/O subsystem initialized\n");
}

// Clean up resources
void io_shutdown(void) {
    // Stop UART threads
    for (int i = 0; i < 2; i++) {
        if (uart[i].thread_active) {
            uart[i].thread_active = false;
            pthread_join(uart[i].thread, NULL);
        }
    }
    
    printf("I/O subsystem shut down\n");
}

// Read a byte from an I/O address
byte_t io_read_byte(word_t address) {
    // Convert global address to I/O space offset (0xFF00-0xFFFF -> 0x00-0xFF)
    byte_t io_addr = (byte_t)address;
    
    // Handle specific device reads
    if (address >= UART0_BASE && address < UART0_BASE + 4) {
        // UART0 registers
        switch (address - UART0_BASE) {
            case 0: // Data register
                uart[0].has_data = false;
                uart[0].status &= ~UART_STATUS_RX_READY;
                return uart[0].data;
            case 1: // Status register
                return uart[0].status;
            case 2: // Control register
                return uart[0].control;
        }
    }
    else if (address >= UART1_BASE && address < UART1_BASE + 4) {
        // UART1 registers
        switch (address - UART1_BASE) {
            case 0: // Data register
                uart[1].has_data = false;
                uart[1].status &= ~UART_STATUS_RX_READY;
                return uart[1].data;
            case 1: // Status register
                return uart[1].status;
            case 2: // Control register
                return uart[1].control;
        }
    }
    else if (address == POST_CODE) {
        return post_code_value;
    }
    else if (address == SWITCHES_BASE) {
        return switches_value;
    }
    
    // Default behavior for other addresses
    return io_memory[io_addr];
}

// Write a byte to an I/O address
void io_write_byte(word_t address, byte_t value) {
    // Convert global address to I/O space offset
    byte_t io_addr = (byte_t)address;
    
    // Handle specific device writes
    if (address >= UART0_BASE && address < UART0_BASE + 4) {
        // UART0 registers
        switch (address - UART0_BASE) {
            case 0: // Data register
                // Write to data register sends a character
                uart[0].data = value;
                putchar(value);
                fflush(stdout);
                return;
            case 1: // Status register (read-only)
                return;
            case 2: // Control register
                uart[0].control = value;
                return;
        }
    }
    else if (address >= UART1_BASE && address < UART1_BASE + 4) {
        // UART1 registers
        switch (address - UART1_BASE) {
            case 0: // Data register
                uart[1].data = value;
                // For UART1, we might log to a file or handle differently
                printf("[UART1] Output: %c (0x%02X)\n", value, value);
                return;
            case 1: // Status register (read-only)
                return;
            case 2: // Control register
                uart[1].control = value;
                return;
        }
    }
    else if (address == POST_CODE) {
        post_code_value = value;
        printf("[POST] Code: 0x%02X\n", value);
        return;
    }
    
    // Default behavior for other addresses
    io_memory[io_addr] = value;
}

// Read a word from I/O (big-endian)
word_t io_read_word(word_t address) {
    byte_t high = io_read_byte(address);
    byte_t low = io_read_byte(address + 1);
    return (high << 8) | low;
}

// Write a word to I/O (big-endian)
void io_write_word(word_t address, word_t value) {
    io_write_byte(address, (value >> 8) & 0xFF);
    io_write_byte(address + 1, value & 0xFF);
}

// Set front panel switches value
void io_set_switches(byte_t value) {
    switches_value = value;
    printf("[SWITCHES] Set to: 0x%02X\n", value);
}

// Get front panel switches value
byte_t io_get_switches(void) {
    return switches_value;
}

// UART interface functions
void uart_putc(int uart_num, char c) {
    if (uart_num < 0 || uart_num > 1) {
        printf("Error: Invalid UART number %d\n", uart_num);
        return;
    }
    
    // Write to the data register
    if (uart_num == 0) {
        io_write_byte(UART0_BASE, c);
    } else {
        io_write_byte(UART1_BASE, c);
    }
}

int uart_getc(int uart_num) {
    if (uart_num < 0 || uart_num > 1) {
        printf("Error: Invalid UART number %d\n", uart_num);
        return -1;
    }
    
    // Check if data is available
    if (!uart_has_data(uart_num)) {
        return -1;  // No data available
    }
    
    // Read from the data register
    if (uart_num == 0) {
        return io_read_byte(UART0_BASE);
    } else {
        return io_read_byte(UART1_BASE);
    }
}

bool uart_has_data(int uart_num) {
    if (uart_num < 0 || uart_num > 1) {
        printf("Error: Invalid UART number %d\n", uart_num);
        return false;
    }
    
    return uart[uart_num].has_data;
}

void uart_set_callback(int uart_num, void (*callback)(char)) {
    if (uart_num < 0 || uart_num > 1) {
        printf("Error: Invalid UART number %d\n", uart_num);
        return;
    }
    
    uart[uart_num].callback = callback;
}
```

This implementation includes:

1. I/O memory space for device registers
2. UART emulation with input/output handling
3. Front panel switches emulation
4. POST code display
5. Multi-threading for handling asynchronous UART input
6. Functions for reading and writing bytes/words to I/O devices

Next, we'll implement the main emulator controller which ties everything together. Let me know when you're ready by saying "next step".

# Step 5: Emulator Controller Implementation

Let's implement the emulator controller in `emulator.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>
#include "../include/emulator.h"

// Emulator state
static bool running = false;
static bool test_mode = false;
static int test_status = 0;

// Debug-related info
static int total_instructions_executed = 0;
static int cycles_executed = 0;

// Breakpoints
#define MAX_BREAKPOINTS 16
static word_t breakpoints[MAX_BREAKPOINTS];
static int num_breakpoints = 0;

// Emulation speed control
static int emulation_speed = 1;  // Default speed (1 = normal, >1 = faster)

// Initialization
void emulator_init(void) {
    // Initialize CPU and memory subsystems
    cpu_init();
    memory_init();
    io_init();
    
    // Reset breakpoints
    num_breakpoints = 0;
    
    // Reset execution stats
    total_instructions_executed = 0;
    cycles_executed = 0;
    
    // Start with the emulator stopped
    running = false;
    
    printf("Magic-1 Emulator initialized\n");
}

// Check if a specific address has a breakpoint
static bool is_breakpoint(word_t address) {
    for (int i = 0; i < num_breakpoints; i++) {
        if (breakpoints[i] == address) {
            return true;
        }
    }
    return false;
}

// Main execution loop
void emulator_run(void) {
    if (running) {
        printf("Emulator is already running\n");
        return;
    }
    
    running = true;
    printf("Starting emulation at PC=0x%04X\n", cpu_get_pc());
    
    while (running) {
        word_t current_pc = cpu_get_pc();
        
        // Check for breakpoints
        if (is_breakpoint(current_pc)) {
            printf("Breakpoint hit at 0x%04X\n", current_pc);
            running = false;
            break;
        }
        
        // Execute one instruction
        int cycles = cpu_execute_instruction();
        
        // Check for execution errors
        if (cycles < 0) {
            printf("Execution error at PC=0x%04X\n", current_pc);
            running = false;
            break;
        }
        
        // Update execution stats
        total_instructions_executed++;
        cycles_executed += cycles;
        
        // Optional: Add delay to control emulation speed
        if (emulation_speed == 1) {
            // Normal speed - add a tiny delay to prevent CPU from running at full speed
            usleep(1);  // 1 microsecond
        } else if (emulation_speed < 1) {
            // Slow speed for debugging
            usleep(1000 * (1 - emulation_speed));  // Delay proportional to slowdown
        }
        // For emulation_speed > 1, we don't add any delays (run as fast as possible)
    }
}

// Execute a single instruction
void emulator_step(void) {
    word_t current_pc = cpu_get_pc();
    printf("Executing single instruction at PC=0x%04X\n", current_pc);
    
    int cycles = cpu_execute_instruction();
    
    // Update execution stats
    if (cycles > 0) {
        total_instructions_executed++;
        cycles_executed += cycles;
        printf("Executed instruction, new PC=0x%04X\n", cpu_get_pc());
    } else {
        printf("Execution error at PC=0x%04X\n", current_pc);
    }
}

// Stop execution
void emulator_stop(void) {
    if (running) {
        running = false;
        printf("Emulation stopped at PC=0x%04X\n", cpu_get_pc());
        printf("Instructions executed: %d\n", total_instructions_executed);
    } else {
        printf("Emulator is already stopped\n");
    }
}

// Reset the emulator to initial state
void emulator_reset(void) {
    // Stop execution first
    running = false;
    
    // Reset CPU, which will reset PC and registers
    cpu_reset();
    
    // Reset execution stats
    total_instructions_executed = 0;
    cycles_executed = 0;
    
    printf("Emulator reset\n");
}

// Load a ROM/binary file
int emulator_load_rom(const char* filename) {
    // Default loading address is 0 (ROM area)
    return memory_load_binary(filename, 0);
}

// Load a binary file at a specific address
int emulator_load_binary(const char* filename, word_t address) {
    return memory_load_binary(filename, address);
}

// Return current execution state
bool emulator_is_running(void) {
    return running;
}

// Set execution speed
void emulator_set_speed(int speed) {
    if (speed < 0) {
        printf("Invalid emulation speed %d\n", speed);
        return;
    }
    
    emulation_speed = speed;
    printf("Emulation speed set to %d\n", speed);
}

// Shutdown the emulator
void emulator_shutdown(void) {
    // Stop execution first
    emulator_stop();
    
    // Close peripherals
    io_shutdown();
    
    // Any other cleanup needed
    printf("Magic-1 emulator shut down\n");
}

// Debugging interfaces
void emulator_dump_registers(void) {
    cpu_dump_state();
}

void emulator_dump_memory(word_t start, word_t length) {
    memory_dump(start, length);
}

// Breakpoint management
void emulator_set_breakpoint(word_t address) {
    if (num_breakpoints >= MAX_BREAKPOINTS) {
        printf("Maximum number of breakpoints reached\n");
        return;
    }
    
    // Check if breakpoint already exists
    for (int i = 0; i < num_breakpoints; i++) {
        if (breakpoints[i] == address) {
            printf("Breakpoint already set at 0x%04X\n", address);
            return;
        }
    }
    
    // Add breakpoint
    breakpoints[num_breakpoints++] = address;
    printf("Breakpoint set at 0x%04X\n", address);
}

void emulator_clear_breakpoint(word_t address) {
    for (int i = 0; i < num_breakpoints; i++) {
        if (breakpoints[i] == address) {
            // Remove this breakpoint by shifting the rest down
            for (int j = i; j < num_breakpoints - 1; j++) {
                breakpoints[j] = breakpoints[j + 1];
            }
            num_breakpoints--;
            printf("Breakpoint cleared at 0x%04X\n", address);
            return;
        }
    }
    
    printf("No breakpoint found at 0x%04X\n", address);
}

void emulator_clear_all_breakpoints(void) {
    num_breakpoints = 0;
    printf("All breakpoints cleared\n");
}

void emulator_list_breakpoints(void) {
    if (num_breakpoints == 0) {
        printf("No breakpoints set\n");
        return;
    }
    
    printf("Current breakpoints:\n");
    for (int i = 0; i < num_breakpoints; i++) {
        printf("  %d: 0x%04X\n", i, breakpoints[i]);
    }
}

// Test mode support
void emulator_enable_test_mode(void) {
    test_mode = true;
    test_status = 0;
    printf("Test mode enabled\n");
}

int emulator_get_test_status(void) {
    return test_status;
}

// Set test status (called by test ROM to indicate pass/fail)
void emulator_set_test_status(int status) {
    if (test_mode) {
        test_status = status;
        printf("Test status set to %d\n", status);
    }
}

void emulator_print_test_report(void) {
    if (!test_mode) {
        printf("Not in test mode\n");
        return;
    }
    
    printf("Test report:\n");
    printf("  Status: %s (%d)\n", test_status == 0 ? "PASS" : "FAIL", test_status);
    printf("  Instructions executed: %d\n", total_instructions_executed);
    printf("  Cycles executed: %d\n", cycles_executed);
}
```

Now let's update the `emulator.h` file to include all the functions we've implemented:

```c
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
void emulator_shutdown(void);
int emulator_load_rom(const char* filename);
int emulator_load_binary(const char* filename, word_t address);
bool emulator_is_running(void);
void emulator_set_speed(int speed);

// Debug interfaces
void emulator_dump_registers(void);
void emulator_dump_memory(word_t start, word_t length);
void emulator_set_breakpoint(word_t address);
void emulator_clear_breakpoint(word_t address);
void emulator_clear_all_breakpoints(void);
void emulator_list_breakpoints(void);

// Testing support
void emulator_enable_test_mode(void);
void emulator_set_test_status(int status);
int emulator_get_test_status(void);
void emulator_print_test_report(void);

#endif // MAGIC1_EMULATOR_H
```

Next, let's implement a simple main program with command-line interface. Let me know when you're ready by saying "next step".

# Step 6: Implementing Main Program and Command-Line Interface

Now let's implement the main program that will provide a command-line interface for interacting with the emulator:

```c
src/main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>
#include <readline/readline.h>
#include <readline/history.h>
#include "../include/emulator.h"

// Function prototypes
void handle_signal(int sig);
void setup_signal_handlers(void);
void command_loop(void);
void process_command(char *line);
void print_help(void);
word_t parse_hex(const char *str);

// Flag to indicate if we're exiting
static bool exiting = false;

int main(int argc, char *argv[]) {
    printf("Magic-1 Emulator\n");
    printf("Copyright (c) 2025\n\n");
    
    // Initialize the emulator
    emulator_init();
    
    // Set up signal handlers
    setup_signal_handlers();
    
    // Process command line arguments
    for (int i = 1; i < argc; i++) {
        if (strcmp(argv[i], "-h") == 0 || strcmp(argv[i], "--help") == 0) {
            printf("Usage: %s [options] [rom_file]\n", argv[0]);
            printf("Options:\n");
            printf("  -h, --help      Show this help message\n");
            printf("  -r, --run       Run emulation after loading ROM\n");
            printf("  -t, --test      Enable test mode\n");
            printf("  -s, --speed N   Set emulation speed (default: 1)\n");
            return 0;
        } else if (strcmp(argv[i], "-r") == 0 || strcmp(argv[i], "--run") == 0) {
            // Auto-run flag
            emulator_run();
        } else if (strcmp(argv[i], "-t") == 0 || strcmp(argv[i], "--test") == 0) {
            // Enable test mode
            emulator_enable_test_mode();
        } else if (strcmp(argv[i], "-s") == 0 || strcmp(argv[i], "--speed") == 0) {
            // Set speed
            if (i + 1 < argc) {
                int speed = atoi(argv[++i]);
                if (speed > 0) {
                    emulator_set_speed(speed);
                } else {
                    printf("Invalid speed value: %s\n", argv[i]);
                }
            } else {
                printf("Missing speed value after -s/--speed\n");
            }
        } else if (i == argc - 1 && argv[i][0] != '-') {
            // Last argument might be a ROM file
            if (emulator_load_rom(argv[i]) < 0) {
                printf("Failed to load ROM file: %s\n", argv[i]);
                return 1;
            }
        } else {
            printf("Unknown option: %s\n", argv[i]);
            return 1;
        }
    }
    
    // Enter command loop
    command_loop();
    
    // Cleanup and exit
    emulator_shutdown();
    printf("Goodbye!\n");
    
    return 0;
}

// Set up signal handlers
void setup_signal_handlers(void) {
    signal(SIGINT, handle_signal);
    signal(SIGTERM, handle_signal);
}

// Signal handler
void handle_signal(int sig) {
    if (sig == SIGINT) {
        // Ctrl-C, stop emulation
        emulator_stop();
        printf("\n[Interrupted]\n");
    } else if (sig == SIGTERM) {
        // Terminate signal, exit
        exiting = true;
        printf("\n[Terminated]\n");
    }
}

// Main command loop
void command_loop(void) {
    char *line;
    
    printf("Type 'help' for a list of commands.\n");
    
    while (!exiting && (line = readline("Magic-1> ")) != NULL) {
        if (*line) {
            add_history(line);
            process_command(line);
        }
        free(line);
    }
}

// Process a command
void process_command(char *line) {
    char cmd[32];
    char arg1[256];
    char arg2[256];
    
    // Parse the command and up to two arguments
    arg1[0] = arg2[0] = '\0';
    sscanf(line, "%31s %255s %255s", cmd, arg1, arg2);
    
    if (strcmp(cmd, "help") == 0 || strcmp(cmd, "?") == 0) {
        print_help();
    }
    else if (strcmp(cmd, "quit") == 0 || strcmp(cmd, "exit") == 0) {
        exiting = true;
    }
    else if (strcmp(cmd, "reset") == 0) {
        emulator_reset();
    }
    else if (strcmp(cmd, "run") == 0 || strcmp(cmd, "r") == 0) {
        emulator_run();
    }
    else if (strcmp(cmd, "step") == 0 || strcmp(cmd, "s") == 0) {
        // Single step one instruction
        emulator_step();
    }
    else if (strcmp(cmd, "stop") == 0) {
        emulator_stop();
    }
    else if (strcmp(cmd, "load") == 0 || strcmp(cmd, "l") == 0) {
        if (arg1[0]) {
            if (arg2[0]) {
                // Load binary at specific address
                word_t addr = parse_hex(arg2);
                if (emulator_load_binary(arg1, addr) < 0) {
                    printf("Failed to load file %s at address 0x%04X\n", arg1, addr);
                }
            } else {
                // Load ROM at default address
                if (emulator_load_rom(arg1) < 0) {
                    printf("Failed to load ROM file: %s\n", arg1);
                }
            }
        } else {
            printf("Usage: load <filename> [address]\n");
        }
    }
    else if (strcmp(cmd, "registers") == 0 || strcmp(cmd, "reg") == 0) {
        emulator_dump_registers();
    }
    else if (strcmp(cmd, "memory") == 0 || strcmp(cmd, "mem") == 0) {
        if (arg1[0]) {
            word_t addr = parse_hex(arg1);
            word_t length = 64;  // Default dump length
            
            if (arg2[0]) {
                length = parse_hex(arg2);
            }
            
            emulator_dump_memory(addr, length);
        } else {
            printf("Usage: memory <start_addr> [length]\n");
        }
    }
    else if (strcmp(cmd, "disasm") == 0 || strcmp(cmd, "d") == 0) {
        if (arg1[0]) {
            word_t addr = parse_hex(arg1);
            word_t length = 16;  // Default disassembly length
            
            if (arg2[0]) {
                length = parse_hex(arg2);
            }
            
            emulator_disasm_memory(addr, length);
        } else {
            printf("Usage: disasm <start_addr> [length]\n");
        }
    }
    else if (strcmp(cmd, "break") == 0 || strcmp(cmd, "b") == 0) {
        if (arg1[0]) {
            word_t addr = parse_hex(arg1);
            emulator_set_breakpoint(addr);
        } else {
            printf("Usage: break <address>\n");
        }
    }
    else if (strcmp(cmd, "clear") == 0 || strcmp(cmd, "c") == 0) {
        if (arg1[0]) {
            word_t addr = parse_hex(arg1);
            emulator_clear_breakpoint(addr);
        } else {
            // Clear all breakpoints
            emulator_clear_all_breakpoints();
        }
    }
    else if (strcmp(cmd, "list") == 0) {
        emulator_list_breakpoints();
    }
    else if (strcmp(cmd, "speed") == 0) {
        if (arg1[0]) {
            int speed = atoi(arg1);
            if (speed > 0) {
                emulator_set_speed(speed);
            } else {
                printf("Invalid speed value: %s\n", arg1);
            }
        } else {
            printf("Usage: speed <value>\n");
        }
    }
    else if (strcmp(cmd, "test") == 0) {
        if (strcmp(arg1, "enable") == 0) {
            emulator_enable_test_mode();
        } else if (strcmp(arg1, "status") == 0) {
            printf("Test status: %d\n", emulator_get_test_status());
        } else if (strcmp(arg1, "report") == 0) {
            emulator_print_test_report();
        } else {
            printf("Usage: test [enable|status|report]\n");
        }
    }
    else {
        printf("Unknown command: %s\nType 'help' for a list of commands.\n", cmd);
    }
}

// Print help
void print_help(void) {
    printf("Available commands:\n");
    printf("  help, ?               Show this help message\n");
    printf("  quit, exit            Exit the emulator\n");
    printf("  reset                 Reset the CPU\n");
    printf("  run, r                Start emulation\n");
    printf("  step, s               Execute a single instruction\n");
    printf("  stop                  Stop emulation\n");
    printf("  load, l <file> [addr] Load a binary file, optionally at address\n");
    printf("  registers, reg        Display CPU registers\n");
    printf("  memory, mem <addr> [len]  Dump memory content\n");
    printf("  disasm, d <addr> [len]    Disassemble memory\n");
    printf("  break, b <addr>       Set a breakpoint at address\n");
    printf("  clear, c [addr]       Clear breakpoint(s)\n");
    printf("  list                  List all breakpoints\n");
    printf("  speed <value>         Set emulation speed\n");
    printf("  test <subcmd>         Test commands (enable|status|report)\n");
}

// Parse a hex string to a word
word_t parse_hex(const char *str) {
    word_t value = 0;
    
    // Check for 0x prefix
    if (str[0] == '0' && (str[1] == 'x' || str[1] == 'X')) {
        sscanf(str + 2, "%hx", &value);
    } else {
        sscanf(str, "%hx", &value);
    }
    
    return value;
}
```

Now, let's implement the memory.h file which is referenced by the other files:

```c
#ifndef MAGIC1_MEMORY_H
#define MAGIC1_MEMORY_H

#include <stdint.h>
#include "cpu.h"

// Memory size definitions
#define MEMORY_SIZE (64*1024)   // 64KB total memory
#define ROM_SIZE    (8*1024)    // 8KB ROM at the beginning

// Page table entry flags
#define PAGE_PRESENT     0x8000  // Page is present
#define PAGE_NOT_PRESENT 0x0000  // Page is not present
#define PAGE_WRITABLE    0x4000  // Page is writable
#define PAGE_EXECUTABLE  0x2000  // Page is executable

// Memory access functions
void memory_init(void);
byte_t memory_read_byte(word_t address);
void memory_write_byte(word_t address, byte_t value);
word_t memory_read_word(word_t address);
void memory_write_word(word_t address, word_t value);
int memory_load_binary(const char* filename, word_t address);
void memory_dump(word_t start, word_t length);

// Paging functions
void write_code_pte(word_t address, word_t value);
void write_data_pte(word_t address, word_t value);
word_t read_code_pte(word_t address);
word_t read_data_pte(word_t address);
void paging_on(void);
void paging_off(void);

#endif // MAGIC1_MEMORY_H
```

Finally, we need to add the disassembly function that was referenced but not implemented:

```c
// Add this function to the existing emulator.c file

void emulator_disasm_memory(word_t start, word_t length) {
    printf("Disassembly from 0x%04X for %d bytes:\n", start, length);
    
    word_t address = start;
    while (address < start + length) {
        // Read opcode
        byte_t opcode = memory_read_byte(address);
        
        // Print address
        printf("%04X: ", address);
        
        // Basic disassembly (this would be expanded based on Magic-1 instruction set)
        switch (opcode) {
            case 0x00:
                printf("NOP");
                address++;
                break;
            // Add more instructions here based on the Magic-1 instruction set
            default:
                printf("DB %02X", opcode);  // Unknown opcode
                address++;
        }
        printf("\n");
    }
}
```

To complete the emulator, we should also create a Makefile for building the project:

```makefile
CC = gcc
CFLAGS = -Wall -Werror -g -O2 -Iinclude
LDFLAGS = -lreadline

SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin

SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(patsubst $(SRC_DIR)/%.c, $(OBJ_DIR)/%.o, $(SRCS))
TARGET = $(BIN_DIR)/magic1-emu

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJS) | $(BIN_DIR)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c | $(OBJ_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

$(BIN_DIR) $(OBJ_DIR):
	mkdir -p $@

clean:
	rm -rf $(OBJ_DIR) $(BIN_DIR)

# Dependencies
$(OBJ_DIR)/main.o: $(SRC_DIR)/main.c $(INC_DIR)/emulator.h
$(OBJ_DIR)/cpu.o: $(SRC_DIR)/cpu.c $(INC_DIR)/cpu.h $(INC_DIR)/memory.h
$(OBJ_DIR)/memory.o: $(SRC_DIR)/memory.c $(INC_DIR)/memory.h $(INC_DIR)/io.h
$(OBJ_DIR)/io.o: $(SRC_DIR)/io.c $(INC_DIR)/io.h $(INC_DIR)/cpu.h
$(OBJ_DIR)/emulator.o: $(SRC_DIR)/emulator.c $(INC_DIR)/emulator.h $(INC_DIR)/cpu.h $(INC_DIR)/memory.h $(INC_DIR)/io.h
```

Let me know when you're ready to proceed to the next step, which will involve implementing the instruction set decoder for the Magic-1 CPU.

# Step 7: Implementing the Magic-1 Instruction Set

Now let's implement the Magic-1 instruction set in the CPU core. We'll need to expand our `cpu_execute_instruction()` function to handle the Magic-1 instruction set:

```c
// This replaces/expands the existing cpu_execute_instruction() function

// Instruction opcodes
#define OP_NOP      0x00  // No operation
#define OP_LD_IMM   0x10  // Load immediate
#define OP_LD_MEM   0x20  // Load from memory
#define OP_ST       0x30  // Store to memory
#define OP_ADD      0x40  // Add
#define OP_SUB      0x50  // Subtract
#define OP_AND      0x60  // Logical AND
#define OP_OR       0x70  // Logical OR
#define OP_XOR      0x80  // Logical XOR
#define OP_JMP      0x90  // Jump
#define OP_JZ       0xA0  // Jump if zero
#define OP_JNZ      0xB0  // Jump if not zero
#define OP_CALL     0xC0  // Call subroutine
#define OP_RET      0xD0  // Return from subroutine
#define OP_IN       0xE0  // Input from port
#define OP_OUT      0xF0  // Output to port

// Register codes
#define R0 0
#define R1 1
#define R2 2
#define R3 3
#define R4 4
#define R5 5
#define R6 6
#define R7 7

// Stack operations
static void push(word_t value) {
    // R7 is the stack pointer in Magic-1
    r[R7] -= 2;  // Decrement SP (stack grows downward)
    memory_write_word(r[R7], value);
}

static word_t pop() {
    word_t value = memory_read_word(r[R7]);
    r[R7] += 2;  // Increment SP
    return value;
}

// Update flags based on result
static void update_flags(word_t result) {
    // Zero flag
    cpu_set_flag(FLAG_Z, result == 0);
    
    // Negative flag
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    
    // Note: Carry and Overflow flags would require more context
    // They are not updated here for simplicity
}

// Execute a single instruction and return number of cycles
int cpu_execute_instruction(void) {
    // Save the PC at the start of instruction for potential exception handling
    word_t start_pc = pc;
    
    // Fetch the instruction opcode
    byte_t opcode = fetch_byte();
    
    // Default cycle count (will be adjusted based on instruction)
    int cycles = 1;
    
    // Base opcode is the high nibble
    byte_t base_op = opcode & 0xF0;
    
    // Register or immediate value (from low nibble)
    byte_t reg_or_imm = opcode & 0x0F;
    
    // Decode and execute the instruction based on opcode
    switch (base_op) {
        case OP_NOP:
            // No operation
            cycles = 1;
            break;
            
        case OP_LD_IMM: {
            // Load immediate value into register
            // Format: LD Rx, imm16
            word_t immediate = fetch_word();
            cpu_write_register(reg_or_imm, immediate);
            update_flags(immediate);
            cycles = 3;  // Fetch opcode + fetch 16-bit immediate
            break;
        }
            
        case OP_LD_MEM: {
            // Load from memory into register
            // Format: LD Rx, [Ry]
            byte_t addr_reg = fetch_byte();
            word_t addr = cpu_read_register(addr_reg);
            word_t value = memory_read_word(addr);
            cpu_write_register(reg_or_imm, value);
            update_flags(value);
            cycles = 4;  // Memory access is slower
            break;
        }
            
        case OP_ST: {
            // Store register to memory
            // Format: ST [Rx], Ry
            byte_t data_reg = fetch_byte();
            word_t addr = cpu_read_register(reg_or_imm);
            word_t value = cpu_read_register(data_reg);
            memory_write_word(addr, value);
            cycles = 4;  // Memory write
            break;
        }
            
        case OP_ADD: {
            // Add register or immediate to register
            // Format: ADD Rx, Ry or ADD Rx, imm8
            byte_t src = fetch_byte();
            word_t operand;
            
            if (src & 0x80) {  // Immediate mode
                operand = src & 0x7F;  // 7-bit immediate
            } else {  // Register mode
                operand = cpu_read_register(src & 0x07);
            }
            
            word_t dest_val = cpu_read_register(reg_or_imm);
            word_t result = dest_val + operand;
            
            // Set carry flag if needed
            cpu_set_flag(FLAG_C, (result < dest_val) || (result < operand));
            
            cpu_write_register(reg_or_imm, result);
            update_flags(result);
            cycles = 2;
            break;
        }
            
        case OP_SUB: {
            // Subtract register or immediate from register
            // Format: SUB Rx, Ry or SUB Rx, imm8
            byte_t src = fetch_byte();
            word_t operand;
            
            if (src & 0x80) {  // Immediate mode
                operand = src & 0x7F;  // 7-bit immediate
            } else {  // Register mode
                operand = cpu_read_register(src & 0x07);
            }
            
            word_t dest_val = cpu_read_register(reg_or_imm);
            word_t result = dest_val - operand;
            
            // Set carry flag (borrow) if needed
            cpu_set_flag(FLAG_C, dest_val < operand);
            
            cpu_write_register(reg_or_imm, result);
            update_flags(result);
            cycles = 2;
            break;
        }
            
        case OP_AND: {
            // Logical AND
            // Format: AND Rx, Ry or AND Rx, imm8
            byte_t src = fetch_byte();
            word_t operand;
            
            if (src & 0x80) {  // Immediate mode
                operand = src & 0x7F;  // 7-bit immediate
            } else {  // Register mode
                operand = cpu_read_register(src & 0x07);
            }
            
            word_t dest_val = cpu_read_register(reg_or_imm);
            word_t result = dest_val & operand;
            
            cpu_write_register(reg_or_imm, result);
            update_flags(result);
            cycles = 2;
            break;
        }
            
        case OP_OR: {
            // Logical OR
            // Format: OR Rx, Ry or OR Rx, imm8
            byte_t src = fetch_byte();
            word_t operand;
            
            if (src & 0x80) {  // Immediate mode
                operand = src & 0x7F;  // 7-bit immediate
            } else {  // Register mode
                operand = cpu_read_register(src & 0x07);
            }
            
            word_t dest_val = cpu_read_register(reg_or_imm);
            word_t result = dest_val | operand;
            
            cpu_write_register(reg_or_imm, result);
            update_flags(result);
            cycles = 2;
            break;
        }
            
        case OP_XOR: {
            // Logical XOR
            // Format: XOR Rx, Ry or XOR Rx, imm8
            byte_t src = fetch_byte();
            word_t operand;
            
            if (src & 0x80) {  // Immediate mode
                operand = src & 0x7F;  // 7-bit immediate
            } else {  // Register mode
                operand = cpu_read_register(src & 0x07);
            }
            
            word_t dest_val = cpu_read_register(reg_or_imm);
            word_t result = dest_val ^ operand;
            
            cpu_write_register(reg_or_imm, result);
            update_flags(result);
            cycles = 2;
            break;
        }
            
        case OP_JMP: {
            // Unconditional jump
            // Format: JMP addr16
            word_t target = fetch_word();
            pc = target;  // Set PC directly
            cycles = 3;
            break;
        }
            
        case OP_JZ: {
            // Jump if zero
            // Format: JZ addr16
            word_t target = fetch_word();
            if (cpu_get_flag(FLAG_Z)) {
                pc = target;
                cycles = 3;
            } else {
                // Jump not taken
                cycles = 2;
            }
            break;
        }
            
        case OP_JNZ: {
            // Jump if not zero
            // Format: JNZ addr16
            word_t target = fetch_word();
            if (!cpu_get_flag(FLAG_Z)) {
                pc = target;
                cycles = 3;
            } else {
                // Jump not taken
                cycles = 2;
            }
            break;
        }
            
        case OP_CALL: {
            // Call subroutine
            // Format: CALL addr16
            word_t target = fetch_word();
            push(pc);  // Push return address
            pc = target;  // Jump to subroutine
            cycles = 5;  // Call is expensive
            break;
        }
            
        case OP_RET: {
            // Return from subroutine
            // Format: RET
            pc = pop();  // Pop return address
            cycles = 4;
            break;
        }
            
        case OP_IN: {
            // Input from port
            // Format: IN Rx, port
            byte_t port = fetch_byte();
            word_t value = io_read_byte(0xFF00 | port);  // I/O ports are in 0xFF00-0xFFFF range
            cpu_write_register(reg_or_imm, value);
            update_flags(value);
            cycles = 3;
            break;
        }
            
        case OP_OUT: {
            // Output to port
            // Format: OUT port, Rx
            byte_t port = fetch_byte();
            word_t value = cpu_read_register(reg_or_imm);
            io_write_byte(0xFF00 | port, value & 0xFF);  // Only low byte for OUT
            cycles = 3;
            break;
        }
            
        default:
            printf("Error: Unknown opcode 0x%02X at PC=0x%04X\n", opcode, start_pc);
            // In real hardware this would cause an illegal instruction exception
            return -1;
    }
    
    return cycles;
}

// Add this updated disassembly function to the emulator.c file
// Note: You would need to move this code to emulator.c
void emulator_disasm_memory(word_t start, word_t length) {
    printf("Disassembly from 0x%04X for %d bytes:\n", start, length);
    
    word_t address = start;
    while (address < start + length) {
        // Read opcode
        byte_t opcode = memory_read_byte(address);
        
        // Print address
        printf("%04X: ", address);
        
        // Base opcode is the high nibble
        byte_t base_op = opcode & 0xF0;
        // Register or immediate value (from low nibble)
        byte_t reg_or_imm = opcode & 0x0F;
        
        // Basic disassembly
        switch (base_op) {
            case OP_NOP:
                printf("NOP");
                address++;
                break;
                
            case OP_LD_IMM: {
                word_t immediate = memory_read_word(address + 1);
                printf("LD R%d, 0x%04X", reg_or_imm, immediate);
                address += 3;  // Opcode + 16-bit immediate
                break;
            }
                
            case OP_LD_MEM: {
                byte_t addr_reg = memory_read_byte(address + 1);
                printf("LD R%d, [R%d]", reg_or_imm, addr_reg);
                address += 2;
                break;
            }
                
            case OP_ST: {
                byte_t data_reg = memory_read_byte(address + 1);
                printf("ST [R%d], R%d", reg_or_imm, data_reg);
                address += 2;
                break;
            }
                
            case OP_ADD: {
                byte_t src = memory_read_byte(address + 1);
                if (src & 0x80) {  // Immediate mode
                    printf("ADD R%d, #%d", reg_or_imm, src & 0x7F);
                } else {  // Register mode
                    printf("ADD R%d, R%d", reg_or_imm, src & 0x07);
                }
                address += 2;
                break;
            }
                
            case OP_SUB: {
                byte_t src = memory_read_byte(address + 1);
                if (src & 0x80) {  // Immediate mode
                    printf("SUB R%d, #%d", reg_or_imm, src & 0x7F);
                } else {  // Register mode
                    printf("SUB R%d, R%d", reg_or_imm, src & 0x07);
                }
                address += 2;
                break;
            }
                
            case OP_AND: {
                byte_t src = memory_read_byte(address + 1);
                if (src & 0x80) {  // Immediate mode
                    printf("AND R%d, #%d", reg_or_imm, src & 0x7F);
                } else {  // Register mode
                    printf("AND R%d, R%d", reg_or_imm, src & 0x07);
                }
                address += 2;
                break;
            }
                
            case OP_OR: {
                byte_t src = memory_read_byte(address + 1);
                if (src & 0x80) {  // Immediate mode
                    printf("OR R%d, #%d", reg_or_imm, src & 0x7F);
                } else {  // Register mode
                    printf("OR R%d, R%d", reg_or_imm, src & 0x07);
                }
                address += 2;
                break;
            }
                
            case OP_XOR: {
                byte_t src = memory_read_byte(address + 1);
                if (src & 0x80) {  // Immediate mode
                    printf("XOR R%d, #%d", reg_or_imm, src & 0x7F);
                } else {  // Register mode
                    printf("XOR R%d, R%d", reg_or_imm, src & 0x07);
                }
                address += 2;
                break;
            }
                
            case OP_JMP: {
                word_t target = memory_read_word(address + 1);
                printf("JMP 0x%04X", target);
                address += 3;
                break;
            }
                
            case OP_JZ: {
                word_t target = memory_read_word(address + 1);
                printf("JZ 0x%04X", target);
                address += 3;
                break;
            }
                
            case OP_JNZ: {
                word_t target = memory_read_word(address + 1);
                printf("JNZ 0x%04X", target);
                address += 3;
                break;
            }
                
            case OP_CALL: {
                word_t target = memory_read_word(address + 1);
                printf("CALL 0x%04X", target);
                address += 3;
                break;
            }
                
            case OP_RET:
                printf("RET");
                address++;
                break;
                
            case OP_IN: {
                byte_t port = memory_read_byte(address + 1);
                printf("IN R%d, 0x%02X", reg_or_imm, port);
                address += 2;
                break;
            }
                
            case OP_OUT: {
                byte_t port = memory_read_byte(address + 1);
                printf("OUT 0x%02X, R%d", port, reg_or_imm);
                address += 2;
                break;
            }
                
            default:
                printf("DB %02X", opcode);  // Unknown opcode
                address++;
        }
        printf("\n");
    }
}
```

Now let's create a test ROM that we can use to verify basic functionality:

```c
// This is a C representation of what the binary ROM would contain
// We'll use a small program to test basic CPU functionality

#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

// Instruction opcodes
#define OP_NOP      0x00
#define OP_LD_IMM   0x10
#define OP_LD_MEM   0x20
#define OP_ST       0x30
#define OP_ADD      0x40
#define OP_SUB      0x50
#define OP_JMP      0x90
#define OP_OUT      0xF0

// Register numbers
#define R0 0
#define R1 1
#define R2 2
#define R3 3
#define R4 4
#define R5 5
#define R6 6
#define R7 7

// Test program - calculates first 10 Fibonacci numbers and outputs them
uint8_t test_rom[] = {
    // Initialize registers
    OP_LD_IMM | R0, 0x00, 0x01,  // R0 = 1 (first Fibonacci number)
    OP_LD_IMM | R1, 0x00, 0x01,  // R1 = 1 (second Fibonacci number)
    OP_LD_IMM | R2, 0x00, 0x00,  // R2 = 0 (counter)
    OP_LD_IMM | R3, 0x00, 0x0A,  // R3 = 10 (max count)
    
    // Output first Fibonacci number
    OP_OUT | R0, 0xC0,  // Output R0 to port 0xC0 (POST code)
    
    // Increment counter
    OP_ADD | R2, 0x81,  // R2 += 1 (immediate mode)
    
    // Check if we've reached the limit
    OP_SUB | R4, 0x02,  // R4 = R2 (copy counter)
    OP_SUB | R4, 0x03,  // R4 = R4 - R3 (compare with max)
    OP_JMP | 0x90, 0x00, 0x20,  // If R4 == 0, jump to end (would be JZ in real code)
    
    // Calculate next Fibonacci number
    OP_ADD | R4, 0x00,  // R4 = R0 (copy first number)
    OP_ADD | R4, 0x01,  // R4 = R4 + R1 (add second number)
    
    // Shift numbers
    OP_LD_MEM | R0, 0x01,  // R0 = R1
    OP_LD_MEM | R1, 0x04,  // R1 = R4
    
    // Output next Fibonacci number
    OP_OUT | R1, 0xC0,  // Output R1 to port 0xC0
    
    // Loop back
    OP_JMP | 0x00, 0x00, 0x08,  // Jump back to counter increment
    
    // End
    OP_NOP,  // End of program
    
    // Infinite loop
    OP_JMP | 0x00, 0x00, 0x21,  // Jump to self (infinite loop)
};

// Function to save the ROM to a binary file
void save_rom(const char* filename) {
    FILE* file = fopen(filename, "wb");
    if (!file) {
        perror("Failed to open file");
        return;
    }
    
    fwrite(test_rom, 1, sizeof(test_rom), file);
    fclose(file);
    
    printf("ROM saved to %s (%zu bytes)\n", filename, sizeof(test_rom));
}

// Main function to generate the ROM file
int main(int argc, char* argv[]) {
    const char* filename = (argc > 1) ? argv[1] : "test_rom.bin";
    save_rom(filename);
    return 0;
}
```

Now, let's create a small script to compile and build the test ROM:

```bash
#!/bin/bash

# Compile the test ROM generator
gcc -o rom_gen test_rom.c

# Generate the ROM file
./rom_gen test_rom.bin

echo "Test ROM has been built"
```

To run the emulator with the test ROM, you would:

1. Build the main emulator
2. Build the test ROM
3. Run the emulator with the test ROM

For the next steps, we would need to implement:
1. More instructions specific to Magic-1
2. Better interrupt handling
3. Memory-mapped I/O for peripherals
4. Debugging features

Let me know when you're ready to proceed with these steps by saying "next step".

# Step 8: Implementing Interrupts and Exception Handling

Now let's implement interrupt handling and exception mechanisms for the Magic-1 CPU. This will be crucial for supporting operating systems and handling errors properly.

```c
// Add these definitions and functions to the existing cpu.c file

// Interrupt vector addresses
#define INT_VECTOR_RESET     0x0000  // Reset vector
#define INT_VECTOR_NMI       0x0004  // Non-maskable interrupt
#define INT_VECTOR_IRQ       0x0008  // Normal interrupt
#define INT_VECTOR_TRAP      0x000C  // Software trap/syscall
#define INT_VECTOR_PAGEFAULT 0x0010  // Page fault exception
#define INT_VECTOR_ILLOP     0x0014  // Illegal opcode exception

// Interrupt types
typedef enum {
    INT_TYPE_RESET,      // System reset
    INT_TYPE_NMI,        // Non-maskable interrupt
    INT_TYPE_IRQ,        // Regular interrupt
    INT_TYPE_TRAP,       // Software trap
    INT_TYPE_PAGEFAULT,  // Page fault
    INT_TYPE_ILLOP       // Illegal opcode
} interrupt_type_t;

// Pending interrupt flags
static bool nmi_pending = false;
static bool irq_pending = false;
static bool trap_pending = false;
static word_t fault_address = 0;  // Address that caused page fault

// Trigger an interrupt or exception
void cpu_interrupt(interrupt_type_t type, word_t fault_addr) {
    // Save fault address if applicable
    if (type == INT_TYPE_PAGEFAULT) {
        fault_address = fault_addr;
    }
    
    // Set appropriate pending flag
    switch (type) {
        case INT_TYPE_NMI:
            nmi_pending = true;
            break;
            
        case INT_TYPE_IRQ:
            irq_pending = true;
            break;
            
        case INT_TYPE_TRAP:
            trap_pending = true;
            break;
            
        case INT_TYPE_PAGEFAULT:
        case INT_TYPE_ILLOP:
            // These are handled immediately
            break;
            
        case INT_TYPE_RESET:
            cpu_reset();  // Reset handles everything directly
            return;
    }
    
    // For immediate exceptions, process them now
    if (type == INT_TYPE_PAGEFAULT || type == INT_TYPE_ILLOP) {
        process_interrupt(type);
    }
    
    // Other interrupt types will be checked at the start of each instruction
}

// Check and process pending interrupts
// Returns true if an interrupt was processed
static bool check_interrupts(void) {
    // NMI has highest priority and can't be masked
    if (nmi_pending) {
        nmi_pending = false;
        process_interrupt(INT_TYPE_NMI);
        return true;
    }
    
    // Check regular interrupts, which can be masked
    if (irq_pending && cpu_get_flag(MSW_INT_ENABLE)) {
        irq_pending = false;
        process_interrupt(INT_TYPE_IRQ);
        return true;
    }
    
    // Check for software traps
    if (trap_pending && cpu_get_flag(MSW_TRAP_ENABLE)) {
        trap_pending = false;
        process_interrupt(INT_TYPE_TRAP);
        return true;
    }
    
    return false;  // No interrupt processed
}

// Process an interrupt
static void process_interrupt(interrupt_type_t type) {
    // Get current program status
    word_t status = cpu_get_msw();
    word_t current_pc = pc;
    
    // Enter supervisor mode and disable interrupts
    cpu_set_flag(MSW_SUPERVISOR, 1);
    cpu_set_flag(MSW_INT_ENABLE, 0);
    
    // Save context on the stack
    push(status);     // Save MSW
    push(current_pc); // Save PC
    
    // Jump to the appropriate interrupt vector
    switch (type) {
        case INT_TYPE_NMI:
            pc = memory_read_word(INT_VECTOR_NMI);
            break;
            
        case INT_TYPE_IRQ:
            pc = memory_read_word(INT_VECTOR_IRQ);
            break;
            
        case INT_TYPE_TRAP:
            pc = memory_read_word(INT_VECTOR_TRAP);
            break;
            
        case INT_TYPE_PAGEFAULT:
            // For page faults, save the fault address somewhere accessible
            cpu_write_register(R0, fault_address);
            pc = memory_read_word(INT_VECTOR_PAGEFAULT);
            break;
            
        case INT_TYPE_ILLOP:
            pc = memory_read_word(INT_VECTOR_ILLOP);
            break;
            
        default:
            // Shouldn't get here
            printf("Error: Unknown interrupt type %d\n", type);
            pc = memory_read_word(INT_VECTOR_RESET);
            break;
    }
    
    printf("Interrupt: type=%d, jumped to 0x%04X\n", type, pc);
}

// Add an RTI (Return from Interrupt) instruction
static void execute_rti(void) {
    // Restore PC and MSW from stack
    pc = pop();          // Restore PC
    word_t status = pop(); // Restore MSW
    cpu_set_msw(status);   // This also updates paging and other status flags
}

// Modify the cpu_execute_instruction function to check for interrupts at the beginning
// and add the RTI instruction

int cpu_execute_instruction(void) {
    // Check for pending interrupts first
    if (check_interrupts()) {
        return 5;  // Interrupt processing takes cycles
    }
    
    // Save the PC at the start of instruction for error handling
    word_t start_pc = pc;
    
    // Fetch the instruction opcode
    byte_t opcode = fetch_byte();
    
    // ... existing instruction decode logic ...
    
    // Add RTI instruction (0xE0 for example)
    if (opcode == 0xE0) {
        execute_rti();
        return 4;  // RTI typically takes several cycles
    }
    
    // ... rest of the instruction execution logic ...
}
```

Next, let's add memory-mapped I/O capabilities for more realistic peripheral handling:

```c
// Add these definitions and functions to the existing memory.c file

// Memory-mapped I/O regions
#define MMIO_START 0xF000  // Start of memory-mapped I/O region
#define MMIO_END   0xFFFF  // End of memory-mapped I/O region

// Check if an address is in the memory-mapped I/O range
static bool is_mmio(word_t address) {
    return address >= MMIO_START && address <= MMIO_END;
}

// Update memory_read_byte and memory_write_byte to handle MMIO

byte_t memory_read_byte(word_t address) {
    // Translate virtual address to physical
    word_t physical_addr = translate_address(address, false);
    
    // Check if this is memory-mapped I/O
    if (is_mmio(physical_addr)) {
        return io_read_byte(physical_addr);
    }
    
    // Regular memory access
    if (physical_addr < MEMORY_SIZE) {
        return physical_memory[physical_addr];
    }
    
    printf("Warning: Read from invalid address 0x%04X\n", address);
    // Trigger a page fault exception
    cpu_interrupt(INT_TYPE_PAGEFAULT, address);
    return 0xFF;  // Return 0xFF for invalid reads
}

void memory_write_byte(word_t address, byte_t value) {
    // Translate virtual address to physical
    word_t physical_addr = translate_address(address, false);
    
    // Check if this is memory-mapped I/O
    if (is_mmio(physical_addr)) {
        io_write_byte(physical_addr, value);
        return;
    }
    
    // Check if this is ROM area and prevent writes if so
    if (physical_addr < ROM_SIZE) {
        printf("Warning: Attempt to write to ROM at 0x%04X\n", address);
        return;
    }
    
    // Regular RAM write
    if (physical_addr < MEMORY_SIZE) {
        physical_memory[physical_addr] = value;
        return;
    }
    
    printf("Warning: Write to invalid address 0x%04X\n", address);
    // Trigger a page fault exception
    cpu_interrupt(INT_TYPE_PAGEFAULT, address);
}
```

Now, let's update the CPU header file to include the new interrupt functions:

```c
// Add these declarations to the existing cpu.h file

// Interrupt types
typedef enum {
    INT_TYPE_RESET,      // System reset
    INT_TYPE_NMI,        // Non-maskable interrupt
    INT_TYPE_IRQ,        // Regular interrupt
    INT_TYPE_TRAP,       // Software trap
    INT_TYPE_PAGEFAULT,  // Page fault
    INT_TYPE_ILLOP       // Illegal opcode
} interrupt_type_t;

// Interrupt handling functions
void cpu_interrupt(interrupt_type_t type, word_t fault_addr);
void cpu_set_irq(bool state);  // Set IRQ line state (high/low)
bool cpu_get_irq(void);        // Get IRQ line state
```

Finally, let's create a monitor module for debugging and interactive control:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <readline/readline.h>
#include <readline/history.h>
#include "../include/emulator.h"
#include "../include/monitor.h"

// Monitor state
static bool monitor_active = false;
static char last_command[256] = "";

// Forward declarations
static void execute_monitor_command(const char *cmd);
static void print_monitor_help(void);

// Initialize the monitor
void monitor_init(void) {
    // Nothing to initialize yet
    printf("Monitor initialized\n");
}

// Enter the monitor
void monitor_enter(void) {
    if (monitor_active) {
        return;  // Already in monitor mode
    }
    
    monitor_active = true;
    printf("\nEntering monitor mode. Type 'help' for commands.\n");
    
    char *line;
    while (monitor_active && (line = readline("Monitor> ")) != NULL) {
        if (*line) {
            add_history(line);
            strcpy(last_command, line);  // Save for repeats
            execute_monitor_command(line);
        } else if (last_command[0]) {
            // Empty line repeats last command
            execute_monitor_command(last_command);
        }
        
        free(line);
    }
    
    if (monitor_active) {
        // If we got here with monitor still active, it means EOF was received
        monitor_active = false;
        printf("Exiting monitor mode\n");
    }
}

// Exit the monitor
void monitor_exit(void) {
    if (monitor_active) {
        monitor_active = false;
        printf("Exiting monitor mode\n");
    }
}

// Execute a monitor command
static void execute_monitor_command(const char *cmd) {
    char command[32];
    char args[224];  // Total 256 bytes
    
    args[0] = '\0';
    if (sscanf(cmd, "%31s %223[^\n]", command, args) < 1) {
        return;  // Empty command
    }
    
    if (strcmp(command, "help") == 0 || strcmp(command, "?") == 0) {
        print_monitor_help();
    }
    else if (strcmp(command, "exit") == 0 || strcmp(command, "x") == 0) {
        monitor_exit();
    }
    else if (strcmp(command, "quit") == 0 || strcmp(command, "q") == 0) {
        // Exit both monitor and emulator
        monitor_exit();
        emulator_shutdown();
        exit(0);
    }
    else if (strcmp(command, "continue") == 0 || strcmp(command, "c") == 0) {
        monitor_exit();
        emulator_run();  // Resume execution
    }
    else if (strcmp(command, "step") == 0 || strcmp(command, "s") == 0) {
        emulator_step();
        emulator_dump_registers();
    }
    else if (strcmp(command, "registers") == 0 || strcmp(command, "r") == 0) {
        emulator_dump_registers();
    }
    else if (strcmp(command, "memory") == 0 || strcmp(command, "m") == 0) {
        word_t addr = 0;
        word_t len = 64;  // Default length
        
        if (sscanf(args, "%hx %hu", &addr, &len) >= 1) {
            emulator_dump_memory(addr, len);
        } else {
            printf("Usage: memory <address> [length]\n");
        }
    }
    else if (strcmp(command, "disasm") == 0 || strcmp(command, "d") == 0) {
        word_t addr = 0;
        word_t len = 16;  // Default length
        
        if (sscanf(args, "%hx %hu", &addr, &len) >= 1) {
            emulator_disasm_memory(addr, len);
        } else {
            printf("Usage: disasm <address> [length]\n");
        }
    }
    else if (strcmp(command, "break") == 0 || strcmp(command, "b") == 0) {
        word_t addr = 0;
        
        if (sscanf(args, "%hx", &addr) == 1) {
            emulator_set_breakpoint(addr);
        } else {
            printf("Usage: break <address>\n");
        }
    }
    else if (strcmp(command, "delete") == 0 || strcmp(command, "del") == 0) {
        if (args[0]) {
            word_t addr = 0;
            if (sscanf(args, "%hx", &addr) == 1) {
                emulator_clear_breakpoint(addr);
            } else {
                printf("Usage: delete <address>\n");
            }
        } else {
            // With no arguments, clear all breakpoints
            emulator_clear_all_breakpoints();
        }
    }
    else if (strcmp(command, "list") == 0 || strcmp(command, "l") == 0) {
        emulator_list_breakpoints();
    }
    else if (strcmp(command, "write") == 0 || strcmp(command, "w") == 0) {
        word_t addr = 0;
        word_t value = 0;
        
        if (sscanf(args, "%hx %hx", &addr, &value) == 2) {
            memory_write_byte(addr, (byte_t)value);
            printf("Wrote 0x%02X to address 0x%04X\n", (byte_t)value, addr);
        } else {
            printf("Usage: write <address> <value>\n");
        }
    }
    else if (strcmp(command, "reset") == 0) {
        emulator_reset();
        printf("CPU reset\n");
    }
    else if (strcmp(command, "load") == 0) {
        char filename[200];
        word_t addr = 0;
        
        if (sscanf(args, "%199s %hx", filename, &addr) >= 1) {
            // If no address specified, load as ROM at 0
            int bytes = (addr == 0) ? 
                emulator_load_rom(filename) : 
                emulator_load_binary(filename, addr);
                
            if (bytes < 0) {
                printf("Failed to load file %s\n", filename);
            } else {
                printf("Loaded %d bytes from %s to 0x%04X\n", bytes, filename, addr);
            }
        } else {
            printf("Usage: load <filename> [address]\n");
        }
    }
    else if (strcmp(command, "irq") == 0) {
        if (strcmp(args, "1") == 0 || strcmp(args, "on") == 0) {
            cpu_set_irq(true);
            printf("IRQ line set high\n");
        } else if (strcmp(args, "0") == 0 || strcmp(args, "off") == 0) {
            cpu_set_irq(false);
            printf("IRQ line set low\n");
        } else {
            printf("IRQ line state: %s\n", cpu_get_irq() ? "high" : "low");
        }
    }
    else {
        printf("Unknown command: %s\nType 'help' for a list of commands.\n", command);
    }
}

// Print help for monitor commands
static void print_monitor_help(void) {
    printf("Monitor commands:\n");
    printf("  help, ?               Show this help\n");
    printf("  exit, x               Exit monitor (return to emulation)\n");
    printf("  quit, q               Quit emulator\n");
    printf("  continue, c           Continue execution\n");
    printf("  step, s               Step one instruction\n");
    printf("  registers, r          Show CPU registers\n");
    printf("  memory, m <addr> [len]   Dump memory contents\n");
    printf("  disasm, d <addr> [len]   Disassemble memory\n");
    printf("  break, b <addr>       Set breakpoint at address\n");
    printf("  delete, del [addr]    Delete breakpoint(s)\n");
    printf("  list, l               List breakpoints\n");
    printf("  write, w <addr> <val> Write byte to memory\n");
    printf("  reset                 Reset the CPU\n");
    printf("  load <file> [addr]    Load binary file\n");
    printf("  irq [on|off]          Set or query IRQ line state\n");
}
```

And let's create the corresponding monitor header file:

```c
#ifndef MAGIC1_MONITOR_H
#define MAGIC1_MONITOR_H

// Monitor functions
void monitor_init(void);
void monitor_enter(void);
void monitor_exit(void);

#endif // MAGIC1_MONITOR_H
```

Finally, update the main emulator to use the monitor:

```c
// Add this function to the existing emulator.c file

void emulator_enter_monitor(void) {
    // First stop the emulator if it's running
    bool was_running = emulator_is_running();
    if (was_running) {
        emulator_stop();
    }
    
    // Enter the monitor
    monitor_enter();
    
    // If the emulator was running before, resume execution
    if (was_running && emulator_is_running()) {
        emulator_run();
    }
}

// Add to emulator.h header:
void emulator_enter_monitor(void);
```

In the next step, we'll implement specific Magic-1 instructions and architectural features, plus improve the test ROM to exercise more of the CPU's capabilities.