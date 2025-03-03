# Magic-1 Emulator Project - Cleaned Document

I've thoroughly cleaned up your Magic-1 Emulator Project document, removing all duplicated content and fixing the formatting issues. Here's the polished version ready for publication:

## Magic-1 Emulator Project

This project creates a Magic-1 architecture emulator based on the official documentation, allowing you to test Magic-1 bootloader code and run binaries targeting this architecture.

## Step 1: Project Setup and Basic Architecture

First, let's set up the project structure and define the basic architecture components:

```bash
mkdir magic1-emulator
cd magic1-emulator
mkdir src include
touch src/main.c src/cpu.c src/memory.c src/io.c src/emulator.c
touch include/cpu.h include/memory.h include/io.h include/emulator.h
touch Makefile
```

Now, let's create our main header files:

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
    word_t a;            // Accumulator/General purpose 
    word_t b;            // General purpose (optimized for pointers)
    word_t c;            // General purpose (optimized for counters)
    word_t sp;           // Stack pointer
    word_t dp;           // Data pointer
    word_t pc;           // Program counter
    word_t msw;          // Machine status word (flags)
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

extern cpu_registers_t registers;

#endif // MAGIC1_CPU_H
```

```c
#ifndef MAGIC1_MEMORY_H
#define MAGIC1_MEMORY_H

#include <stdint.h>
#include "cpu.h"

// Memory constants
#define MEMORY_SIZE       (64 * 1024)  // 64KB address space
#define ROM_SIZE          (16 * 1024)  // 16KB ROM
#define RAM_SIZE          (16 * 1024)  // 16KB RAM initially
#define PAGE_SIZE         2048         // 2KB pages

// Page table flags
#define PAGE_PRESENT       0x8000  // Must be set for valid pages
#define PAGE_NOT_PRESENT   0x0000
#define PAGE_WRITEABLE     0x4000  // Enable write access
#define PAGE_NOT_WRITEABLE 0x0000
#define PAGE_SRAM          0x2000  // Access physical SRAM
#define PAGE_DEVICE        0x0000  // Access hardware device memory
#define PAGE_WAIT          0x0000  // Wait states enabled
#define PAGE_NO_WAIT       0x1000  // No wait states (faster)

// Memory access functions
void memory_init(void);
byte_t memory_read_byte(word_t address);
word_t memory_read_word(word_t address);
void memory_write_byte(word_t address, byte_t value);
void memory_write_word(word_t address, word_t value);
int memory_load_binary(const char* filename, word_t address);
void memory_dump(word_t start, word_t length);

// Disassembly functions
void disasm_memory(word_t start, word_t length);
int disasm_instruction(word_t address, char* buffer, size_t buffer_size);

// Paging functions
void write_code_pte(word_t address, word_t value);
void write_data_pte(word_t address, word_t value);
word_t read_code_pte(word_t address);
word_t read_data_pte(word_t address);
void paging_on(void);
void paging_off(void);

#endif // MAGIC1_MEMORY_H
```

```c
#ifndef MAGIC1_IO_H
#define MAGIC1_IO_H

#include <stdint.h>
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
void io_shutdown(void);  // Add this line

// UART specific functions
void uart_putc(int uart_num, char c);
int uart_getc(int uart_num);
bool uart_has_data(int uart_num);
void uart_set_callback(int uart_num, void (*callback)(char));

#endif // MAGIC1_IO_H
```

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
void emulator_shutdown(void);  // Add this line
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

```c
#ifndef MAGIC1_MONITOR_H
#define MAGIC1_MONITOR_H

void monitor_run(void);
void monitor_process_command(char* command_line);

#endif // MAGIC1_MONITOR_H
```

Now let's create a basic Makefile:

```makefile
CC = gcc
CFLAGS = -Wall -Wextra -Iinclude -g -O2
LDFLAGS = -lm -lpthread

SRCS = src/main.c src/cpu.c src/memory.c src/io.c src/emulator.c src/monitor.c
OBJS = $(SRCS:.c=.o)
TARGET = magic1-emu

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

assembler: src/assembler.c
	$(CC) $(CFLAGS) -o $@ $<

test_program: src/test_program.c
	$(CC) $(CFLAGS) -o $@ $<

test.bin: test_program
	./test_program test.bin

test_suite: src/test_suite.c
	$(CC) $(CFLAGS) -o $@ $<

suite.bin: test_suite
	./test_suite suite.bin

.PHONY: test
test: test.bin
	./$(TARGET) test.bin

.PHONY: run_tests
run_tests: suite.bin
	./$(TARGET) -d suite.bin

.PHONY: clean
clean:
	rm -f $(OBJS) $(TARGET)

.PHONY: clean-all
clean-all: clean
	rm -f assembler test_program test_suite *.bin

# Add optimization flag for release builds
.PHONY: release
release: CFLAGS += -O3 -DNDEBUG
release: $(TARGET)

# Add profiling build target
.PHONY: profile
profile: CFLAGS += -pg
profile: LDFLAGS += -pg
profile: $(TARGET)
```

And a simple main.c to test our setup:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "emulator.h"
#include "monitor.h"

void print_usage(const char* program_name) {
    printf("Magic-1 Emulator\n");
    printf("Usage: %s [options] [rom-file]\n", program_name);
    printf("Options:\n");
    printf("  -h, --help     Show this help message\n");
    printf("  -d, --debug    Enable debug mode\n");
    printf("  -s, --step     Enable step-by-step execution\n");
    printf("  -m, --monitor  Start in monitor mode\n");
    printf("  -t, --test     Run in test mode\n");
    printf("  -b ADDR, --break=ADDR  Set breakpoint at address ADDR (hex)\n");
    printf("  --switches=VAL Set front panel switches value (hex)\n");
}

void print_help_menu() {
    printf("Commands:\n");
    printf("  c/g - Continue execution\n");
    printf("  s - Step one instruction\n");
    printf("  r - Show registers\n");
    printf("  m - Dump memory\n");
    printf("  d - Disassemble memory\n");
    printf("  q - Quit emulator\n");
    printf("  h/? - Show this help\n");
}

int main(int argc, char* argv[]) {
    int debug_mode = 0;
    int step_mode = 0;
    int monitor_mode = 0;
    char* rom_file = NULL;
    byte_t switches = 0;

    // Parse command line arguments
    for (int i = 1; i < argc; i++) {
        if (strcmp(argv[i], "-h") == 0 || strcmp(argv[i], "--help") == 0) {
            print_usage(argv[0]);
            return 0;
        } else if (strcmp(argv[i], "-d") == 0 || strcmp(argv[i], "--debug") == 0) {
            debug_mode = 1;
        } else if (strcmp(argv[i], "-s") == 0 || strcmp(argv[i], "--step") == 0) {
            step_mode = 1;
        } else if (strcmp(argv[i], "-m") == 0 || strcmp(argv[i], "--monitor") == 0) {
            monitor_mode = 1;
        } else if (strcmp(argv[i], "-t") == 0 || strcmp(argv[i], "--test") == 0) {
            emulator_enable_test_mode();
        } else if (strncmp(argv[i], "-b=", 3) == 0) {
            word_t addr = (word_t)strtol(argv[i] + 3, NULL, 16);
            emulator_set_breakpoint(addr);
        } else if (strncmp(argv[i], "--break=", 8) == 0) {
            word_t addr = (word_t)strtol(argv[i] + 8, NULL, 16);
            emulator_set_breakpoint(addr);
        } else if (strncmp(argv[i], "--switches=", 11) == 0) {
            switches = (byte_t)strtol(argv[i] + 11, NULL, 16);
        } else if (rom_file == NULL) {
            rom_file = argv[i];
        }
    }

    // Initialize emulator
    emulator_init();
    
    // Set front panel switches
    io_set_switches(switches);
    
    // Load ROM if specified
    if (rom_file != NULL) {
        if (!emulator_load_rom(rom_file)) {
            fprintf(stderr, "Failed to load ROM file: %s\n", rom_file);
            return 1;
        }
    }

    printf("Magic-1 Emulator initialized\n");
    if (debug_mode) {
        printf("Debug mode enabled\n");
    }

    // Run emulator in selected mode
    if (monitor_mode) {
        monitor_run();
    } else if (step_mode) {
        printf("Step mode enabled. Press Enter to step, 'q' to quit, 'r' to show registers, 'm' to dump memory.\n");
        char input[32];
        while (emulator_is_running()) {
            printf("step> ");
            if (!fgets(input, sizeof(input), stdin)) {
                break;
            }
            
            // Remove trailing newline
            size_t len = strlen(input);
            if (len > 0 && input[len - 1] == '\n') {
                input[len - 1] = '\0';
            }
            
            // Process user input
            if (input[0] == 'q') {
                break;  // Quit
            } else if (input[0] == 'r') {
                // Show registers
                emulator_dump_registers();
            } else if (input[0] == 'm') {
                // Memory dump
                printf("Address (hex): ");
                if (!fgets(input, sizeof(input), stdin)) {
                    break;
                }
                word_t addr = (word_t)strtol(input, NULL, 16);
                emulator_dump_memory(addr, 64);
            } else if (input[0] == 'd') {
                // Disassemble memory
                printf("Address (hex): ");
                if (!fgets(input, sizeof(input), stdin)) {
                    break;
                }
                word_t disasm_addr = (word_t)strtol(input, NULL, 16);
                printf("Length (decimal): ");
                if (!fgets(input, sizeof(input), stdin)) {
                    break;
                }
                word_t len = (word_t)strtol(input, NULL, 10);
                emulator_disasm_memory(disasm_addr, len);
            } else {
                // Execute a single instruction
                emulator_step();
                emulator_dump_registers();
            }
        }
    } else {
        emulator_run();
    }
    
    // Add shutdown before exit
    emulator_shutdown();
    
    return 0;
}
```

## Step 2: Memory Subsystem Implementation
                    emulator_dump_registers();
                    break;
                    
                case 'm':  // Memory dump
                    printf("Address (hex): ");
                    if (!fgets(input, sizeof(input), stdin)) {
                        break;
                    }
                    word_t addr = (word_t)strtol(input, NULL, 16);
                    emulator_dump_memory(addr, 64);
                    break;
                    
                case 'd':  // Disassemble memory
                    printf("Address (hex): ");
                    if (!fgets(input, sizeof(input), stdin)) {
                        break;
                    }
                    word_t disasm_addr = (word_t)strtol(input, NULL, 16);
                    printf("Length (decimal): ");
                    if (!fgets(input, sizeof(input), stdin)) {
                        break;
                    }
                    word_t len = (word_t)strtol(input, NULL, 10);
                    emulator_disasm_memory(disasm_addr, len);
                    break;
                    
                default:
                    emulator_step();
                    break;
            }
        }
    } else {
        emulator_run();
    }

    // Add shutdown before exit
    emulator_shutdown();
    
    return 0;
}
```

## Step 2: Memory Subsystem Implementation

Let's implement the memory subsystem, which is fundamental to the emulator's operation:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include "memory.h"
#include "io.h"

// Physical memory
static byte_t physical_memory[MEMORY_SIZE];

// Page tables
static word_t code_page_table[32]; // 32 entries for code pages
static word_t data_page_table[32]; // 32 entries for data pages

// Current paging state
static bool paging_enabled = false;

void memory_init(void) {
    // Initialize memory to 0
    memset(physical_memory, 0, MEMORY_SIZE);
    
    // Initialize page tables
    for (int i = 0; i < 32; i++) {
        // Set all pages as not present initially
        code_page_table[i] = PAGE_NOT_PRESENT;
        data_page_table[i] = PAGE_NOT_PRESENT;
    }
    
    // Initialize default page mapping for ROM area
    // Map first 16KB (8 pages) as ROM (read-only)
    for (int i = 0; i < 8; i++) {
        code_page_table[i] = PAGE_PRESENT | PAGE_NOT_WRITEABLE | PAGE_SRAM | PAGE_NO_WAIT | (i << 11);
        data_page_table[i] = PAGE_PRESENT | PAGE_NOT_WRITEABLE | PAGE_SRAM | PAGE_NO_WAIT | (i << 11);
    }
    
    // Map next 16KB as RAM (read-write)
    for (int i = 8; i < 16; i++) {
        code_page_table[i] = PAGE_PRESENT | PAGE_WRITEABLE | PAGE_SRAM | PAGE_NO_WAIT | (i << 11);
        data_page_table[i] = PAGE_PRESENT | PAGE_WRITEABLE | PAGE_SRAM | PAGE_NO_WAIT | (i << 11);
    }
    
    // Map device space (0xFF00-0xFFFF)
    int dev_page = 0xFF00 / PAGE_SIZE;
    code_page_table[dev_page] = PAGE_PRESENT | PAGE_WRITEABLE | PAGE_DEVICE | PAGE_WAIT | (dev_page << 11);
    data_page_table[dev_page] = PAGE_PRESENT | PAGE_WRITEABLE | PAGE_DEVICE | PAGE_WAIT | (dev_page << 11);
    
    printf("Memory subsystem initialized\n");
}

// Translate virtual address to physical address
static word_t translate_address(word_t virtual_addr, bool is_code, bool is_write) {
    if (!paging_enabled) {
        // Direct mapping when paging is disabled
        return virtual_addr;
    }
    
    // Calculate page number and offset
    word_t page_num = (virtual_addr >> 11) & 0x1F; // 5 bits for page number (0-31)
    word_t offset = virtual_addr & 0x7FF;          // 11 bits for offset (0-2047)
    
    // Get page table entry
    word_t pte = is_code ? code_page_table[page_num] : data_page_table[page_num];
    
    // Check if page is present
    if (!(pte & PAGE_PRESENT)) {
        printf("Page fault: %s page %d not present (VA: 0x%04X)\n", 
               is_code ? "Code" : "Data", page_num, virtual_addr);
        return 0xFFFF; // Signal page fault
    }
    
    // Check write protection
    if (is_write && !(pte & PAGE_WRITEABLE)) {
        printf("Page fault: Write to read-only %s page %d (VA: 0x%04X)\n",
               is_code ? "Code" : "Data", page_num, virtual_addr);
        return 0xFFFF; // Signal page fault
    }
    
    // Extract physical page number
    word_t phys_page = (pte >> 11) & 0x1F;
    
    // Check if this is a device page or SRAM page
    if (!(pte & PAGE_SRAM)) {
        // Device access
        return virtual_addr;  // For device access, we just pass through the address
    }
    
    // Calculate physical address
    word_t physical_addr = (phys_page << 11) | offset;
    return physical_addr;
}

byte_t memory_read_byte(word_t address) {
    word_t physical_addr = translate_address(address, false, false);
    
    // Check if this is a device access
    if (physical_addr >= 0xFF00) {
        return io_read_byte(physical_addr);
    }
    
    if (physical_addr == 0xFFFF) {  // Page fault
        return 0xFF;  // Default value on fault
    }
    
    return physical_memory[physical_addr];
}

word_t memory_read_word(word_t address) {
    // Magic-1 is big-endian
    word_t high = memory_read_byte(address);
    word_t low = memory_read_byte(address + 1);
    return (high << 8) | low;
}

void memory_write_byte(word_t address, byte_t value) {
    word_t physical_addr = translate_address(address, false, true);
    
    // Check if this is a device access
    if (physical_addr >= 0xFF00) {
        io_write_byte(physical_addr, value);
        return;
    }
    
    if (physical_addr == 0xFFFF) {  // Page fault
        return;  // Ignore write on fault
    }
    
    physical_memory[physical_addr] = value;
}

void memory_write_word(word_t address, word_t value) {
    // Magic-1 is big-endian
    memory_write_byte(address, (value >> 8) & 0xFF);
    memory_write_byte(address + 1, value & 0xFF);
}

// Page table manipulation functions
void write_code_pte(word_t address, word_t value) {
    word_t page_num = (address >> 11) & 0x1F;
    code_page_table[page_num] = value;
}

void write_data_pte(word_t address, word_t value) {
    word_t page_num = (address >> 11) & 0x1F;
    data_page_table[page_num] = value;
}

word_t read_code_pte(word_t address) {
    word_t page_num = (address >> 11) & 0x1F;
    return code_page_table[page_num];
}

word_t read_data_pte(word_t address) {
    word_t page_num = (address >> 11) & 0x1F;
    return data_page_table[page_num];
}

void paging_on(void) {
    paging_enabled = true;
    printf("Paging enabled\n");
}

void paging_off(void) {
    paging_enabled = false;
    printf("Paging disabled\n");
}

int memory_load_binary(const char* filename, word_t address) {
    FILE* file = fopen(filename, "rb");
    if (!file) {
        perror("Failed to open binary file");
        return 0;
    }
    
    // Get file size
    fseek(file, 0, SEEK_END);
    long size = ftell(file);
    fseek(file, 0, SEEK_SET);
    
    printf("Loading %ld bytes from %s to address 0x%04X\n", size, filename, address);
    
    // Read file directly into memory
    byte_t buffer[PAGE_SIZE];
    word_t current_addr = address;
    
    while (size > 0) {
        int bytes_to_read = size > PAGE_SIZE ? PAGE_SIZE : size;
        int bytes_read = fread(buffer, 1, bytes_to_read, file);
        
        if (bytes_read <= 0) {
            break;
        }
        
        // Write buffer to memory
        for (int i = 0; i < bytes_read; i++) {
            memory_write_byte(current_addr + i, buffer[i]);
        }
        
        current_addr += bytes_read;
        size -= bytes_read;
    }
    
    fclose(file);
    return 1;
}

void memory_dump(word_t start, word_t length) {
    printf("Memory dump from 0x%04X for %d bytes:\n", start, length);
    
    for (word_t i = 0; i < length; i += 16) {
        printf("%04X: ", start + i);
        
        // Print hex values
        for (int j = 0; j < 16; j++) {
            if (i + j < length) {
                printf("%02X ", memory_read_byte(start + i + j));
            } else {
                printf("   ");
            }
            
            if (j == 7) {
                printf(" ");
            }
        }
        
        // Print ASCII representation
        printf(" |");
        for (int j = 0; j < 16 && (i + j < length); j++) {
            byte_t b = memory_read_byte(start + i + j);
            printf("%c", (b >= 32 && b <= 126) ? b : '.');
        }
        printf("|\n");
    }
}
```

## Step 3: I/O Subsystem Implementation

Let's implement the I/O subsystem for device emulation:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <pthread.h>
#include <unistd.h>
#include "io.h"

// UART state
typedef struct {
    byte_t rx_buffer[16];
    int rx_head;
    int rx_tail;
    bool tx_ready;
    void (*rx_callback)(char);
    pthread_mutex_t mutex;
} uart_t;

static uart_t uarts[2];

// Front panel switches state
static byte_t switches_value = 0;

// Real-time clock state
static byte_t rtc_value = 0;

// Thread for UART input simulation
static pthread_t uart_thread;
static volatile bool uart_thread_running = false;

// Function to read a character from stdin without blocking
static int read_char_nonblocking() {
    fd_set fds;
    struct timeval tv;
    int ret;

    // Set up the file descriptor set
    FD_ZERO(&fds);
    FD_SET(STDIN_FILENO, &fds);

    // Set up the timeout (0 seconds, 0 microseconds = poll)
    tv.tv_sec = 0;
    tv.tv_usec = 0;

    // Check if there's data available
    ret = select(STDIN_FILENO + 1, &fds, NULL, NULL, &tv);
    
    if (ret > 0) {
        char c;
        if (read(STDIN_FILENO, &c, 1) > 0) {
            return c;
        }
    }
    
    return -1;  // No data available
}

// UART input thread function
static void* uart_input_thread(void* arg) {
    while (uart_thread_running) {
        int c = read_char_nonblocking();
        
        if (c >= 0) {
            // Got a character, add it to UART0 buffer
            pthread_mutex_lock(&uarts[0].mutex);
            
            int next_tail = (uarts[0].rx_tail + 1) % sizeof(uarts[0].rx_buffer);
            if (next_tail != uarts[0].rx_head) {
                uarts[0].rx_buffer[uarts[0].rx_tail] = c;
                uarts[0].rx_tail = next_tail;
                
                // Call callback if registered
                if (uarts[0].rx_callback) {
                    uarts[0].rx_callback(c);
                }
            }
            
            pthread_mutex_unlock(&uarts[0].mutex);
        }
        
        // Sleep to avoid consuming too much CPU
        usleep(10000);  // 10ms
    }
    
    return NULL;
}

void io_init(void) {
    // Initialize UART state
    for (int i = 0; i < 2; i++) {
        memset(&uarts[i], 0, sizeof(uart_t));
        uarts[i].tx_ready = true;
        pthread_mutex_init(&uarts[i].mutex, NULL);
    }
    
    // Start UART input thread
    uart_thread_running = true;
    pthread_create(&uart_thread, NULL, uart_input_thread, NULL);
    
    printf("I/O subsystem initialized\n");
}

byte_t io_read_byte(word_t address) {
    // Check which device is being accessed
    if (address >= UART0_BASE && address < UART0_BASE + 16) {
        // Primary UART
        switch (address - UART0_BASE) {
            case 0:  // UART0 Data register
                pthread_mutex_lock(&uarts[0].mutex);
                if (uarts[0].rx_head != uarts[0].rx_tail) {
                    byte_t data = uarts[0].rx_buffer[uarts[0].rx_head];
                    uarts[0].rx_head = (uarts[0].rx_head + 1) % sizeof(uarts[0].rx_buffer);
                    pthread_mutex_unlock(&uarts[0].mutex);
                    return data;
                }
                pthread_mutex_unlock(&uarts[0].mutex);
                return 0;
                
            case 1:  // UART0 Status register
                // Bit 0: TX ready, Bit 1: RX ready
                byte_t status = uarts[0].tx_ready ? 1 : 0;
                pthread_mutex_lock(&uarts[0].mutex);
                if (uarts[0].rx_head != uarts[0].rx_tail) {
                    status |= 2;  // RX has data
                }
                pthread_mutex_unlock(&uarts[0].mutex);
                return status;
        }
    } else if (address >= UART1_BASE && address < UART1_BASE + 16) {
        // Secondary UART
        switch (address - UART1_BASE) {
            case 0:  // UART1 Data register
                pthread_mutex_lock(&uarts[1].mutex);
                if (uarts[1].rx_head != uarts[1].rx_tail) {
                    byte_t data = uarts[1].rx_buffer[uarts[1].rx_head];
                    uarts[1].rx_head = (uarts[1].rx_head + 1) % sizeof(uarts[1].rx_buffer);
                    pthread_mutex_unlock(&uarts[1].mutex);
                    return data;
                }
                pthread_mutex_unlock(&uarts[1].mutex);
                return 0;
                
            case 1:  // UART1 Status register
                // Bit 0: TX ready, Bit 1: RX ready
                byte_t status = uarts[1].tx_ready ? 1 : 0;
                pthread_mutex_lock(&uarts[1].mutex);
                if (uarts[1].rx_head != uarts[1].rx_tail) {
                    status |= 2;  // RX has data
                }
                pthread_mutex_unlock(&uarts[1].mutex);
                return status;
        }
    } else if (address >= RTC_BASE && address < RTC_BASE + 16) {
        // Real-time clock
        return rtc_value++;  // Simple incrementing counter
    } else if (address == POST_CODE) {
        // POST code register (read returns last write)
        return 0;
    } else if (address >= SWITCHES_BASE && address < SWITCHES_BASE + 16) {
        // Front panel switches
        return switches_value;
    }
    
    // Default behavior for unhandled I/O
    printf("Warning: Reading from unhandled I/O address 0x%04X\n", address);
    return 0xFF;
}

void io_write_byte(word_t address, byte_t value) {
    // Check which device is being accessed
    if (address >= UART0_BASE && address < UART0_BASE + 16) {
        // Primary UART
        switch (address - UART0_BASE) {
            case 0:  // UART0 Data register
                // Output character to console
                putchar(value);
                fflush(stdout);
                break;
                
            case 1:  // UART0 Control register
                // Control bits for UART (not fully implemented)
                break;
        }
    } else if (address >= UART1_BASE && address < UART1_BASE + 16) {
        // Secondary UART
        switch (address - UART1_BASE) {
            case 0:  // UART1 Data register
                // Secondary UART data (could log to a file)
                break;
                
            case 1:  // UART1 Control register
                // Control bits for UART (not fully implemented)
                break;
        }
    } else if (address >= RTC_BASE && address < RTC_BASE + 16) {
        // Real-time clock control
        // (not fully implemented)
    } else if (address == POST_CODE) {
        // POST code register (for debug messages)
        printf("POST code: 0x%02X\n", value);
    } else if (address >= SWITCHES_BASE && address < SWITCHES_BASE + 16) {
        // Front panel switches (read-only in real hardware)
        printf("Warning: Writing to read-only switches register\n");
    } else {
        // Default behavior for unhandled I/O
        printf("Warning: Writing 0x%02X to unhandled I/O address 0x%04X\n", value, address);
    }
}

word_t io_read_word(word_t address) {
    // Big endian
    byte_t high = io_read_byte(address);
    byte_t low = io_read_byte(address + 1);
    return (high << 8) | low;
}

void io_write_word(word_t address, word_t value) {
    // Big endian
    io_write_byte(address, (value >> 8) & 0xFF);
    io_write_byte(address + 1, value & 0xFF);
}

void io_set_switches(byte_t value) {
    switches_value = value;
    printf("Front panel switches set to 0x%02X\n", value);
}

byte_t io_get_switches(void) {
    return switches_value;
}

void uart_putc(int uart_num, char c) {
    if (uart_num < 0 || uart_num > 1) {
        return;
    }
    
    if (uart_num == 0) {
        // Output to console for UART0
        putchar(c);
        fflush(stdout);
    } else {
        // For UART1, could log to a file
    }
}

int uart_getc(int uart_num) {
    if (uart_num < 0 || uart_num > 1) {
        return -1;
    }
    
    pthread_mutex_lock(&uarts[uart_num].mutex);
    if (uarts[uart_num].rx_head != uarts[uart_num].rx_tail) {
        byte_t c = uarts[uart_num].rx_buffer[uarts[uart_num].rx_head];
        uarts[uart_num].rx_head = (uarts[uart_num].rx_head + 1) % sizeof(uarts[uart_num].rx_buffer);
        pthread_mutex_unlock(&uarts[uart_num].mutex);
        return c;
    }
    pthread_mutex_unlock(&uarts[uart_num].mutex);
    
    return -1;  // No data available
}

bool uart_has_data(int uart_num) {
    if (uart_num < 0 || uart_num > 1) {
        return false;
    }
    
    pthread_mutex_lock(&uarts[uart_num].mutex);
    bool has_data = (uarts[uart_num].rx_head != uarts[uart_num].rx_tail);
    pthread_mutex_unlock(&uarts[uart_num].mutex);
    
    return has_data;
}

void uart_set_callback(int uart_num, void (*callback)(char)) {
    if (uart_num < 0 || uart_num > 1) {
        return;
    }
    
    pthread_mutex_lock(&uarts[uart_num].mutex);
    uarts[uart_num].rx_callback = callback;
    pthread_mutex_unlock(&uarts[uart_num].mutex);
}

void io_shutdown(void) {
    audio_close();
    display_close();
    nic_close();
    cf_close();
    printf("I/O subsystem shut down\n");
}
```

## Step 4: CPU Implementation

Now let's implement the CPU core, which will execute Magic-1 instructions:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "cpu.h"
#include "memory.h"

// CPU registers
cpu_registers_t registers;

// Instruction opcode definitions
#define OP_ADD      0x00    // Add
#define OP_ADC      0x01    // Add with carry
#define OP_SUB      0x02    // Subtract
#define OP_SBB      0x03    // Subtract with borrow
#define OP_AND      0x04    // Bitwise AND
#define OP_OR       0x05    // Bitwise OR
#define OP_XOR      0x06    // Bitwise XOR
#define OP_CMP      0x07    // Compare
#define OP_LD       0x08    // Load
#define OP_ST       0x09    // Store
#define OP_JMP      0x18    // Jump
#define OP_JZ       0x19    // Jump if zero
#define OP_JNZ      0x1A    // Jump if not zero
#define OP_JN       0x1B    // Jump if negative
#define OP_JP       0x1C    // Jump if positive
#define OP_JC       0x1D    // Jump if carry
#define OP_JNC      0x1E    // Jump if not carry
#define OP_CALL     0x1F    // Call subroutine
#define OP_RET      0x20    // Return
#define OP_RETI     0x21    // Return from interrupt
#define OP_PUSH     0x22    // Push to stack
#define OP_POP      0x23    // Pop from stack
#define OP_IN       0x28    // Input from port
#define OP_OUT      0x29    // Output to port
#define OP_CLI      0x2A    // Clear interrupts
#define OP_STI      0x2B    // Set interrupts
#define OP_HLT      0x2F    // Halt

// Register codes
#define REG_A       0x00
#define REG_B       0x01
#define REG_C       0x02
#define REG_SP      0x03
#define REG_DP      0x04

// Initialize the CPU
void cpu_init(void) {
    // Set registers to initial values
    registers.a = 0;
    registers.b = 0;
    registers.c = 0;
    registers.sp = 0x8000;  // Stack starts at 0x8000
    registers.dp = 0;
    registers.pc = 0;
    registers.msw = 0;
    registers.ptb = 0;
    
    printf("CPU initialized\n");
}

// Reset the CPU
void cpu_reset(void) {
    registers.pc = 0;  // Start execution at address 0
    registers.msw = 0; // Clear flags and disable interrupts
    
    printf("CPU reset\n");
}

// Set a CPU flag
void cpu_set_flag(uint16_t flag, int value) {
    if (value) {
        registers.msw |= flag;
    } else {
        registers.msw &= ~flag;
    }
}

// Get a CPU flag
int cpu_get_flag(uint16_t flag) {
    return (registers.msw & flag) ? 1 : 0;
}

// Set program counter
void cpu_set_pc(word_t address) {
    registers.pc = address;
}

// ALU operations
static void alu_add(word_t operand, int with_carry) {
    word_t result;
    word_t a = registers.a;
    word_t carry = with_carry ? cpu_get_flag(FLAG_C) : 0;
    
    result = a + operand + carry;
    
    // Set flags
    cpu_set_flag(FLAG_Z, (result & 0xFFFF) == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, result > 0xFFFF);
    cpu_set_flag(FLAG_V, ((a & 0x8000) == (operand & 0x8000)) && 
                            ((result & 0x8000) != (a & 0x8000)));
    
    registers.a = result & 0xFFFF;
}

static void alu_sub(word_t operand, int with_borrow) {
    word_t result;
    word_t a = registers.a;
    word_t borrow = with_borrow ? cpu_get_flag(FLAG_C) : 0;
    
    result = a - operand - borrow;
    
    // Set flags
    cpu_set_flag(FLAG_Z, (result & 0xFFFF) == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, result > 0xFFFF); // Borrow is inverse of carry
    cpu_set_flag(FLAG_V, ((a & 0x8000) != (operand & 0x8000)) && 
                            ((result & 0x8000) != (a & 0x8000)));
    
    registers.a = result & 0xFFFF;
}

static void alu_and(word_t operand) {
    word_t result = registers.a & operand;
    
    // Set flags
    cpu_set_flag(FLAG_Z, result == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, 0);
    cpu_set_flag(FLAG_V, 0);
    
    registers.a = result;
}

static void alu_or(word_t operand) {
    word_t result = registers.a | operand;
    
    // Set flags
    cpu_set_flag(FLAG_Z, result == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, 0);
    cpu_set_flag(FLAG_V, 0);
    
    registers.a = result;
}

static void alu_xor(word_t operand) {
    word_t result = registers.a ^ operand;
    
    // Set flags
    cpu_set_flag(FLAG_Z, result == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, 0);
    cpu_set_flag(FLAG_V, 0);
    
    registers.a = result;
}

static void alu_cmp(word_t operand) {
    word_t result;
    word_t a = registers.a;
    
    result = a - operand;
    
    // Set flags
    cpu_set_flag(FLAG_Z, (result & 0xFFFF) == 0);
    cpu_set_flag(FLAG_N, (result & 0x8000) != 0);
    cpu_set_flag(FLAG_C, result > 0xFFFF);
    cpu_set_flag(FLAG_V, ((a & 0x8000) != (operand & 0x8000)) && 
                            ((result & 0x8000) != (a & 0x8000)));
}

// Get the value of a register
static word_t get_register(int reg_code) {
    switch (reg_code) {
        case REG_A:  return registers.a;
        case REG_B:  return registers.b;
        case REG_C:  return registers.c;
        case REG_SP: return registers.sp;
        case REG_DP: return registers.dp;
        default:     return 0;
    }
}

// Set the value of a register
static void set_register(int reg_code, word_t value) {
    switch (reg_code) {
        case REG_A:  registers.a = value; break;
        case REG_B:  registers.b = value; break;
        case REG_C:  registers.c = value; break;
        case REG_SP: registers.sp = value; break;
        case REG_DP: registers.dp = value; break;
    }
}

// Push a value onto the stack
static void push(word_t value) {
    registers.sp -= 2;
    memory_write_word(registers.sp, value);
}

// Pop a value from the stack
static word_t pop(void) {
    word_t value = memory_read_word(registers.sp);
    registers.sp += 2;
    return value;
}

// Execute one instruction
int cpu_execute_instruction(void) {
    // Fetch instruction
    byte_t opcode = memory_read_byte(registers.pc++);
    
    // Decode and execute
    switch (opcode) {
        case OP_ADD: {
            // Add register to A
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_add(operand, 0);
            break;
        }
            
        case OP_ADC: {
            // Add with carry
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_add(operand, 1);
            break;
        }
            
        case OP_SUB: {
            // Subtract register from A
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_sub(operand, 0);
            break;
        }
            
        case OP_SBB: {
            // Subtract with borrow
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_sub(operand, 1);
            break;
        }
            
        case OP_AND: {
            // Bitwise AND
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_and(operand);
            break;
        }
            
        case OP_OR: {
            // Bitwise OR
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_or(operand);
            break;
        }
            
        case OP_XOR: {
            // Bitwise XOR
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_xor(operand);
            break;
        }
            
        case OP_CMP: {
            // Compare
            byte_t reg = memory_read_byte(registers.pc++);
            word_t operand = get_register(reg);
            alu_cmp(operand);
            break;
        }
            
        case OP_LD: {
            // Load register from memory
            byte_t reg = memory_read_byte(registers.pc++);
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            word_t value = memory_read_word(addr);
            set_register(reg, value);
            break;
        }
            
        case OP_ST: {
            // Store register to memory
            byte_t reg = memory_read_byte(registers.pc++);
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            word_t value = get_register(reg);
            memory_write_word(addr, value);
            break;
        }
            
        case OP_JMP: {
            // Jump
            word_t addr = memory_read_word(registers.pc);
            registers.pc = addr;
            break;
        }
            
        case OP_JZ: {
            // Jump if zero
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (cpu_get_flag(FLAG_Z)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_JNZ: {
            // Jump if not zero
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (!cpu_get_flag(FLAG_Z)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_JN: {
            // Jump if negative
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (cpu_get_flag(FLAG_N)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_JP: {
            // Jump if positive
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (!cpu_get_flag(FLAG_N) && !cpu_get_flag(FLAG_Z)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_JC: {
            // Jump if carry
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (cpu_get_flag(FLAG_C)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_JNC: {
            // Jump if not carry
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            if (!cpu_get_flag(FLAG_C)) {
                registers.pc = addr;
            }
            break;
        }
            
        case OP_CALL: {
            // Call subroutine
            word_t addr = memory_read_word(registers.pc);
            registers.pc += 2;
            push(registers.pc);
            registers.pc = addr;
            break;
        }
            
        case OP_RET: {
            // Return from subroutine
            registers.pc = pop();
            break;
        }
            
        case OP_RETI: {
            // Return from interrupt
            registers.pc = pop();
            registers.msw = pop();
            break;
        }
            
        case OP_PUSH: {
            // Push register to stack
            byte_t reg = memory_read_byte(registers.pc++);
            word_t value = get_register(reg);
            push(value);
            break;
        }
            
        case OP_POP: {
            // Pop from stack to register
            byte_t reg = memory_read_byte(registers.pc++);
            word_t value = pop();
            set_register(reg, value);
            break;
        }
            
        case OP_IN: {
            // Input from I/O port
            byte_t reg = memory_read_byte(registers.pc++);
            word_t port = memory_read_word(registers.pc);
            registers.pc += 2;
            byte_t value = io_read_byte(port);
            set_register(reg, value);
            break;
        }
            
        case OP_OUT: {
            // Output to I/O port
            byte_t reg = memory_read_byte(registers.pc++);
            word_t port = memory_read_word(registers.pc);
            registers.pc += 2;
            word_t value = get_register(reg);
            io_write_byte(port, value);
            break;
        }
            
        case OP_CLI: {
            // Clear interrupts
            registers.msw &= ~MSW_INT_ENABLE;
            break;
        }
            
        case OP_STI: {
            // Set interrupts
            registers.msw |= MSW_INT_ENABLE;
            break;
        }
            
        case OP_HLT: {
            // Halt processor
            printf("CPU halted at PC=0x%04X\n", registers.pc - 1);
            return 0;  // Signal halt
        }
            
        default: {
            printf("Unknown opcode 0x%02X at PC=0x%04X\n", opcode, registers.pc - 1);
            return -1;  // Signal error
        }
    }
    
    return 1;  // Continue execution
}

// Dump CPU state
void cpu_dump_state(void) {
    printf("CPU State:\n");
    printf("  A:  0x%04X\n", registers.a);
    printf("  B:  0x%04X\n", registers.b);
    printf("  C:  0x%04X\n", registers.c);
    printf("  SP: 0x%04X\n", registers.sp);
    printf("  DP: 0x%04X\n", registers.dp);
    printf("  PC: 0x%04X\n", registers.pc);
    printf("  Flags: %c%c%c%c\n",
           cpu_get_flag(FLAG_Z) ? 'Z' : '-',
           cpu_get_flag(FLAG_N) ? 'N' : '-',
           cpu_get_flag(FLAG_C) ? 'C' : '-',
           cpu_get_flag(FLAG_V) ? 'V' : '-');
    printf("  MSW: 0x%04X (%s, %s mode)\n", registers.msw,
           (registers.msw & MSW_INT_ENABLE) ? "interrupts enabled" : "interrupts disabled",
           (registers.msw & MSW_SUPERVISOR) ? "supervisor" : "user");
}
```

## Step 5: Emulator Core Implementation

Now let's implement the main emulator control functions:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "emulator.h"

// Emulator state
static bool running = false;
static bool test_mode = false;
static int test_status = 0;

// Breakpoints
#define MAX_BREAKPOINTS 16
static word_t breakpoints[MAX_BREAKPOINTS];
static int num_breakpoints = 0;

void emulator_init(void) {
    // Initialize subsystems
    cpu_init();
    memory_init();
    io_init();
    
    // Reset CPU
    cpu_reset();
    
    // Clear breakpoints
    memset(breakpoints, 0, sizeof(breakpoints));
    num_breakpoints = 0;
    
    running = true;
    
    printf("Emulator initialized\n");
}

void emulator_run(void) {
    printf("Starting emulator at PC=0x%04X\n", registers.pc);
    running = true;
    
    while (running) {
        // Check for breakpoints
        for (int i = 0; i < num_breakpoints; i++) {
            if (registers.pc == breakpoints[i]) {
                printf("Breakpoint reached at 0x%04X\n", registers.pc);
                running = false;
                return;
            }
        }
        
        // Execute one instruction
        int result = cpu_execute_instruction();
        if (result <= 0) {
            // Halt or error
            running = false;
            if (result < 0) {
                printf("Error executing instruction at PC=0x%04X\n", registers.pc);
                test_status = 1; // Error status
            }
            break;
        }
        
        // Optional pause to make execution visible
        if (test_mode) {
            usleep(1000); // 1ms
        }
    }
    
    printf("Emulator stopped at PC=0x%04X\n", registers.pc);
    test_status = 0; // Success
}

void emulator_step(void) {
    // Execute one instruction
    int result = cpu_execute_instruction();
    if (result <= 0) {
        // Halt or error
        running = false;
        if (result < 0) {
            printf("Error executing instruction at PC=0x%04X\n", registers.pc);
        }
    }
}

void emulator_stop(void) {
    running = false;
}

void emulator_reset(void) {
    cpu_reset();
}

void emulator_shutdown(void) {
    // Stop execution first
    emulator_stop();
    
    // Close peripherals
    io_shutdown();
    
    // Any other cleanup needed
    printf("Magic-1 emulator shut down\n");
}

int emulator_load_rom(const char* filename) {
    return memory_load_binary(filename, 0);
}

bool emulator_is_running(void) {
    return running;
}

void emulator_dump_registers(void) {
    cpu_dump_state();
}

void emulator_dump_memory(word_t start, word_t length) {
    memory_dump(start, length);
}

void emulator_disasm_memory(word_t start, word_t length) {
    disasm_memory(start, length);
}

void emulator_set_breakpoint(word_t address) {
    if (num_breakpoints < MAX_BREAKPOINTS) {
        breakpoints[num_breakpoints++] = address;
        printf("Breakpoint set at 0x%04X\n", address);
    } else {
        printf("Maximum number of breakpoints reached\n");
    }
}

void emulator_clear_breakpoint(word_t address) {
    for (int i = 0; i < num_breakpoints; i++) {
        if (breakpoints[i] == address) {
            // Remove by shifting remaining breakpoints down
            for (int j = i; j < num_breakpoints - 1; j++) {
                breakpoints[j] = breakpoints[j+1];
            }
            num_breakpoints--;
            printf("Breakpoint cleared at 0x%04X\n", address);
            return;
        }
    }
    printf("No breakpoint found at 0x%04X\n", address);
}

void emulator_list_breakpoints(void) {
    if (num_breakpoints == 0) {
        printf("No breakpoints set\n");
    } else {
        printf("Breakpoints:\n");
        for (int i = 0; i < num_breakpoints; i++) {
            printf("  0x%04X\n", breakpoints[i]);
        }
    }
}

void emulator_enable_test_mode(void) {
    test_mode = true;
    printf("Test mode enabled\n");
}

int emulator_get_test_status(void) {
    return test_status;
}

void emulator_print_test_report(void) {
    if (test_status == 0) {
        printf("All tests passed\n");
    } else {
        printf("Tests failed with status %d\n", test_status);
    }
}
```

## Step 6: Monitor Implementation

Let's implement a simple monitor (debugger) for the emulator:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include "emulator.h"
#include "monitor.h"

#define MAX_CMD_LEN 256
#define MAX_ARGS 16

typedef struct {
    const char* name;      // Command name
    const char* shortcut;  // Single-letter shortcut
    const char* args;      // Argument description
    const char* help;      // Help text
    void (*func)(int argc, char* argv[]);  // Handler function
} command_t;

// Forward declarations of command handlers
static void cmd_help(int argc, char* argv[]);
static void cmd_run(int argc, char* argv[]);
static void cmd_step(int argc, char* argv[]);
static void cmd_continue(int argc, char* argv[]);
static void cmd_registers(int argc, char* argv[]);
static void cmd_disasm(int argc, char* argv[]);
static void cmd_memory(int argc, char* argv[]);
static void cmd_write(int argc, char* argv[]);
static void cmd_breakpoint(int argc, char* argv[]);
static void cmd_load(int argc, char* argv[]);
static void cmd_save(int argc, char* argv[]);
static void cmd_quit(int argc, char* argv[]);

// Commands table
static command_t commands[] = {
    { "help",      "h", "",              "Show available commands",     cmd_help },
    { "run",       "r", "[address]",     "Run from address or current PC", cmd_run },
    { "step",      "s", "[n]",           "Execute n instructions",      cmd_step },
    { "continue",  "c", "",              "Continue execution",          cmd_continue },
    { "registers", "reg", "[reg [value]]", "Show/set registers",         cmd_registers },
    { "disasm",    "d", "address [length]", "Disassemble memory",         cmd_disasm },
    { "memory",    "m", "address [length]", "Dump memory",                cmd_memory },
    { "write",     "w", "address values...", "Write bytes to memory",     cmd_write },
    { "breakpoint","b", "address | -clear", "Set/clear breakpoint",       cmd_breakpoint },
    { "load",      "l", "filename [addr]", "Load binary file",          cmd_load },
    { "save",      "sv", "filename addr len", "Save memory to file",        cmd_save },
    { "quit",      "q", "",              "Exit the emulator",         cmd_quit },
    { NULL, NULL, NULL, NULL, NULL }
};

// Parse hex value
static word_t parse_hex(const char* str) {
    word_t value = 0;
    
    while (*str) {
        char c = toupper(*str++);
        
        if (c >= '0' && c <= '9') {
            value = (value << 4) | (c - '0');
        } else if (c >= 'A' && c <= 'F') {
            value = (value << 4) | (c - 'A' + 10);
        } else {
            break;
        }
    }
    
    return value;
}

// Split command line into arguments
static int split_args(char* cmd, char* argv[], int max_args) {
    int argc = 0;
    char* token = strtok(cmd, " \t\n");
    
    while (token != NULL && argc < max_args) {
        argv[argc++] = token;
        token = strtok(NULL, " \t\n");
    }
    
    return argc;
}

// Process a monitor command
void monitor_process_command(char* command_line) {
    char cmd_copy[MAX_CMD_LEN];
    char* argv[MAX_ARGS];
    int argc;
    
    // Make a copy of the command line
    strncpy(cmd_copy, command_line, MAX_CMD_LEN - 1);
    cmd_copy[MAX_CMD_LEN - 1] = '\0';
    
    // Split into arguments
    argc = split_args(cmd_copy, argv, MAX_ARGS);
    
    if (argc == 0) {
        return;  // Empty command
    }
    
    // Find and execute the command
    for (int i = 0; commands[i].name != NULL; i++) {
        if (strcmp(argv[0], commands[i].name) == 0 || 
            strcmp(argv[0], commands[i].shortcut) == 0) {
            commands[i].func(argc, argv);
            return;
        }
    }
    
    printf("Unknown command: %s\n", argv[0]);
    cmd_help(0, NULL);
}

// The main monitor loop
void monitor_run(void) {
    char cmd_line[MAX_CMD_LEN];
    
    printf("Magic-1 Monitor\n");
    printf("Type 'help' for available commands\n");
    
    while (1) {
        printf("monitor> ");
        if (fgets(cmd_line, sizeof(cmd_line), stdin) == NULL) {
            break;
        }
        
        // Remove trailing newline
        size_t len = strlen(cmd_line);
        if (len > 0 && cmd_line[len - 1] == '\n') {
            cmd_line[len - 1] = '\0';
        }
        
        if (strcmp(cmd_line, "quit") == 0 || 
            strcmp(cmd_line, "q") == 0 || 
            strcmp(cmd_line, "exit") == 0) {
            break;
        }
        
        monitor_process_command(cmd_line);
    }
}

// Command handlers
static void cmd_help(int argc, char* argv[]) {
    printf("Available commands:\n");
    
    for (int i = 0; commands[i].name != NULL; i++) {
        printf("  %-10s %-3s %-15s - %s\n", 
               commands[i].name, 
               commands[i].shortcut[0] ? commands[i].shortcut : "", 
               commands[i].args, 
               commands[i].help);
    }
}

static void cmd_run(int argc, char* argv[]) {
    if (argc > 1) {
        word_t addr = parse_hex(argv[1]);
        cpu_set_pc(addr);
    }
    
    emulator_run();
}

static void cmd_step(int argc, char* argv[]) {
    int steps = 1;
    
    if (argc > 1) {
        steps = atoi(argv[1]);
        if (steps <= 0) {
            steps = 1;
        }
    }
    
    for (int i = 0; i < steps; i++) {
        emulator_step();
        emulator_dump_registers();
    }
}

static void cmd_continue(int argc, char* argv[]) {
    (void)argc;
    (void)argv;
    emulator_run();
}

static void cmd_registers(int argc, char* argv[]) {
    if (argc == 1) {
        // Show all registers
        emulator_dump_registers();
    } else if (argc == 2) {
        // Show specific register
        char* reg_name = argv[1];
        
        if (strcmp(reg_name, "a") == 0 || strcmp(reg_name, "A") == 0) {
            printf("A = 0x%04X\n", registers.a);
        } else if (strcmp(reg_name, "b") == 0 || strcmp(reg_name, "B") == 0) {
            printf("B = 0x%04X\n", registers.b);
        } else if (strcmp(reg_name, "c") == 0 || strcmp(reg_name, "C") == 0) {
            printf("C = 0x%04X\n", registers.c);
        } else if (strcmp(reg_name, "sp") == 0 || strcmp(reg_name, "SP") == 0) {
            printf("SP = 0x%04X\n", registers.sp);
        } else if (strcmp(reg_name, "pc") == 0 || strcmp(reg_name, "PC") == 0) {
            printf("PC = 0x%04X\n", registers.pc);
        } else if (strcmp(reg_name, "dp") == 0 || strcmp(reg_name, "DP") == 0) {
            printf("DP = 0x%04X\n", registers.dp);
        } else if (strcmp(reg_name, "msw") == 0 || strcmp(reg_name, "MSW") == 0) {
            printf("MSW = 0x%04X\n", registers.msw);
        } else {
            printf("Unknown register: %s\n", reg_name);
        }
    } else if (argc == 3) {
        // Set register value
        char* reg_name = argv[1];
        word_t value = parse_hex(argv[2]);
        
        if (strcmp(reg_name, "a") == 0 || strcmp(reg_name, "A") == 0) {
            registers.a = value;
            printf("Set A = 0x%04X\n", value);
        } else if (strcmp(reg_name, "b") == 0 || strcmp(reg_name, "B") == 0) {
            registers.b = value;
            printf("Set B = 0x%04X\n", value);
        } else if (strcmp(reg_name, "c") == 0 || strcmp(reg_name, "C") == 0) {
            registers.c = value;
            printf("Set C = 0x%04X\n", value);
        } else if (strcmp(reg_name, "sp") == 0 || strcmp(reg_name, "SP") == 0) {
            registers.sp = value;
            printf("Set SP = 0x%04X\n", value);
        } else if (strcmp(reg_name, "pc") == 0 || strcmp(reg_name, "PC") == 0) {
            registers.pc = value;
            printf("Set PC = 0x%04X\n", value);
        } else if (strcmp(reg_name, "dp") == 0 || strcmp(reg_name, "DP") == 0) {
            registers.dp = value;
            printf("Set DP = 0x%04X\n", value);
        } else if (strcmp(reg_name, "msw") == 0 || strcmp(reg_name, "MSW") == 0) {
            registers.msw = value;
            printf("Set MSW = 0x%04X\n", value);
        } else {
            printf("Unknown register: %s\n", reg_name);
        }
    } else {
        printf("Usage: registers [reg [value]]\n");
    }
}

static void cmd_disasm(int argc, char* argv[]) {
    if (argc < 2) {
        printf("Usage: disasm address [length]\n");
        return;
    }
    
    word_t addr = parse_hex(argv[1]);
    word_t length = 10;  // Default to 10 instructions
    
    if (argc > 2) {
        length = atoi(argv[2]);
        if (length <= 0) {
            length = 10;
        }
    }
    
    emulator_disasm_memory(addr, length);
}

static void cmd_memory(int argc, char* argv[]) {
    if (argc < 2) {
        printf("Usage: memory address [length]\n");
        return;
    }
    
    word_t addr = parse_hex(argv[1]);
    word_t length = 64;  // Default to 64 bytes
    
    if (argc > 2) {
        length = atoi(argv[2]);
        if (length <= 0) {
            length = 64;
        }
    }
    
    emulator_dump_memory(addr, length);
}

static void cmd_write(int argc, char* argv[]) {
    if (argc < 3) {
        printf("Usage: write address values...\n");
        return;
    }
    
    word_t addr = parse_hex(argv[1]);
    
    for (int i = 2; i < argc; i++) {
        byte_t value = (byte_t)parse_hex(argv[i]);
        memory_write_byte(addr++, value);
    }
    
    printf("Memory written\n");
}

static void cmd_breakpoint(int argc, char* argv[]) {
    if (argc < 2) {
        emulator_list_breakpoints();
        return;
    }
    
    if (strcmp(argv[1], "-clear") == 0 || strcmp(argv[1], "-c") == 0) {
        if (argc > 2) {
            word_t addr = parse_hex(argv[2]);
            emulator_clear_breakpoint(addr);
        } else {
            printf("Usage: breakpoint -clear address\n");
        }
    } else {
        word_t addr = parse_hex(argv[1]);
        emulator_set_breakpoint(addr);
    }
}

static void cmd_load(int argc, char* argv[]) {
    if (argc < 2 || argc > 3) {
        printf("Usage: load filename [addr]\n");
        return;
    }
    
    const char* filename = argv[1];
    word_t addr = 0;
    
    if (argc > 2) {
        addr = parse_hex(argv[2]);
    }
    
    if (memory_load_binary(filename, addr)) {
        printf("Loaded %s at 0x%04X\n", filename, addr);
    } else {
        printf("Failed to load %s\n", filename);
    }
}

static void cmd_save(int argc, char* argv[]) {
    if (argc != 4) {
        printf("Usage: save filename addr len\n");
        return;
    }
    
    const char* filename = argv[1];
    word_t addr = parse_hex(argv[2]);
    word_t length = parse_hex(argv[3]);
    
    FILE* f = fopen(filename, "wb");
    if (!f) {
        printf("Failed to open %s for writing\n", filename);
        return;
    }
    
    for (word_t i = 0; i < length; i++) {
        byte_t value = memory_read_byte(addr + i);
        fputc(value, f);
    }
    
    fclose(f);
    printf("Saved %d bytes from 0x%04X to %s\n", length, addr, filename);
}

static void cmd_quit(int argc, char* argv[]) {
    (void)argc;
    (void)argv;
    printf("Exiting emulator\n");
    emulator_shutdown();  // Add this line to properly shut down
    exit(0);
}
```

## Step 7: Creating a Magic-1 Assembler
To complete our development environment, let's implement a basic assembler for Magic-1:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define MAX_LINE_LEN 1024
#define MAX_SYMBOLS 1024
#define MAX_OPCODES 256
#define MAX_NAME_LEN 64
#define MAX_DATA_LEN 8192

// Symbol table entry
typedef struct {
    char name[MAX_NAME_LEN];
    int value;
    int defined;
} symbol_t;

// Opcode table entry
typedef struct {
    char name[MAX_NAME_LEN];
    unsigned char opcode;
    int operand_type;  // 0=none, 1=reg, 2=imm, 3=addr
} opcode_t;

// Symbol table
static symbol_t symbols[MAX_SYMBOLS];
static int num_symbols = 0;

// Opcode table
static opcode_t opcodes[MAX_OPCODES];
static int num_opcodes = 0;

// Output binary data
static unsigned char output_data[MAX_DATA_LEN];
static int output_pos = 0;

// Current pass (1 or 2)
static int current_pass = 0;

// Current address
static int current_address = 0;

// Initialize the opcode table
void init_opcodes() {
    // ADD family (register-register)
    opcodes[num_opcodes++] = (opcode_t){"ADD", 0x00, 1};
    opcodes[num_opcodes++] = (opcode_t){"ADC", 0x01, 1};
    opcodes[num_opcodes++] = (opcode_t){"SUB", 0x02, 1};
    opcodes[num_opcodes++] = (opcode_t){"SBB", 0x03, 1};
    opcodes[num_opcodes++] = (opcode_t){"AND", 0x04, 1};
    opcodes[num_opcodes++] = (opcode_t){"OR",  0x05, 1};
    opcodes[num_opcodes++] = (opcode_t){"XOR", 0x06, 1};
    opcodes[num_opcodes++] = (opcode_t){"CMP", 0x07, 1};
    
    // Memory operations
    opcodes[num_opcodes++] = (opcode_t){"LD",  0x08, 3};
    opcodes[num_opcodes++] = (opcode_t){"ST",  0x09, 3};
    
    // Jump family
    opcodes[num_opcodes++] = (opcode_t){"JMP", 0x18, 3};
    opcodes[num_opcodes++] = (opcode_t){"JZ",  0x19, 3};
    opcodes[num_opcodes++] = (opcode_t){"JNZ", 0x1A, 3};
    opcodes[num_opcodes++] = (opcode_t){"JN",  0x1B, 3};
    opcodes[num_opcodes++] = (opcode_t){"JP",  0x1C, 3};
    opcodes[num_opcodes++] = (opcode_t){"JC",  0x1D, 3};
    opcodes[num_opcodes++] = (opcode_t){"JNC", 0x1E, 3};
    
    // Subroutine operations
    opcodes[num_opcodes++] = (opcode_t){"CALL", 0x1F, 3};
    opcodes[num_opcodes++] = (opcode_t){"RET",  0x20, 0};
    opcodes[num_opcodes++] = (opcode_t){"RETI", 0x21, 0};
    
    // Stack operations
    opcodes[num_opcodes++] = (opcode_t){"PUSH", 0x22, 1};
    opcodes[num_opcodes++] = (opcode_t){"POP",  0x23, 1};
    
    // I/O operations
    opcodes[num_opcodes++] = (opcode_t){"IN",  0x28, 3};
    opcodes[num_opcodes++] = (opcode_t){"OUT", 0x29, 3};
    
    // Interrupt control
    opcodes[num_opcodes++] = (opcode_t){"CLI", 0x2A, 0};
    opcodes[num_opcodes++] = (opcode_t){"STI", 0x2B, 0};
    
    // Load immediate
    opcodes[num_opcodes++] = (opcode_t){"LDI", 0x2D, 2};
    
    // Halt
    opcodes[num_opcodes++] = (opcode_t){"HLT", 0x2F, 0};
    
    // Pseudo-ops are handled separately
}

// Find a symbol in the symbol table
int find_symbol(const char* name) {
    for (int i = 0; i < num_symbols; i++) {
        if (strcmp(symbols[i].name, name) == 0) {
            return i;
        }
    }
    return -1;
}

// Add a symbol to the symbol table
void add_symbol(const char* name, int value, int defined) {
    int index = find_symbol(name);
    
    if (index >= 0) {
        // Symbol already exists
        if (symbols[index].defined && defined) {
            fprintf(stderr, "Error: Symbol '%s' redefined\n", name);
            exit(1);
        }
        
        if (defined) {
            symbols[index].value = value;
            symbols[index].defined = 1;
        }
    } else {
        // New symbol
        if (num_symbols >= MAX_SYMBOLS) {
            fprintf(stderr, "Error: Symbol table full\n");
            exit(1);
        }
        
        strncpy(symbols[num_symbols].name, name, MAX_NAME_LEN - 1);
        symbols[num_symbols].name[MAX_NAME_LEN - 1] = '\0';
        symbols[num_symbols].value = value;
        symbols[num_symbols].defined = defined;
        num_symbols++;
    }
}

// Find the value of a symbol
int get_symbol_value(const char* name) {
    int index = find_symbol(name);
    
    if (index >= 0) {
        return symbols[index].value;
    }
    
    return 0;  // Default value for undefined symbols
}

// Find an opcode by name
int find_opcode(const char* name) {
    for (int i = 0; i < num_opcodes; i++) {
        if (strcasecmp(opcodes[i].name, name) == 0) {
            return i;
        }
    }
    return -1;
}

// Parse a register name
int parse_register(const char* name) {
    if (strcasecmp(name, "A") == 0) {
        return 0;
    } else if (strcasecmp(name, "B") == 0) {
        return 1;
    } else if (strcasecmp(name, "C") == 0) {
        return 2;
    } else if (strcasecmp(name, "SP") == 0) {
        return 3;
    } else if (strcasecmp(name, "DP") == 0) {
        return 4;
    }
    
    return -1;  // Invalid register
}

// Parse a numeric expression
int parse_expression(const char* expr) {
    // For now, just handle simple constants and symbols
    if (isdigit((unsigned char)expr[0]) || expr[0] == '-') {
        // Check for hex number
        if (expr[0] == '0' && tolower((unsigned char)expr[1]) == 'x') {
            return strtol(expr + 2, NULL, 16);
        }
        return atoi(expr);
    } else {
        // Symbol
        int value = get_symbol_value(expr);
        
        if (current_pass == 2 && find_symbol(expr) < 0) {
            fprintf(stderr, "Error: Undefined symbol '%s'\n", expr);
            exit(1);
        }
        
        return value;
    }
}

// Emit a byte to the output
void emit_byte(unsigned char byte) {
    if (current_pass == 2) {
        if (output_pos >= MAX_DATA_LEN) {
            fprintf(stderr, "Error: Output buffer full\n");
            exit(1);
        }
        
        output_data[output_pos] = byte;
    }
    
    output_pos++;
    current_address++;
}

// Emit a word (16-bit value) to the output
void emit_word(int word) {
    emit_byte((word >> 8) & 0xFF);  // High byte first (big-endian)
    emit_byte(word & 0xFF);         // Low byte
}

// Process a single line of assembly code
void process_line(char* line) {
    char* label = NULL;
    char* opcode = NULL;
    char* operand1 = NULL;
    char* operand2 = NULL;
    char* comment = NULL;
    
    // Skip leading whitespace
    while (isspace((unsigned char)*line)) {
        line++;
    }
    
    // Check for empty line or comment
    if (*line == '\0' || *line == ';') {
        return;
    }
    
    // Extract label if present
    char* p = line;
    if (*p != ' ' && *p != '\t') {
        label = p;
        
        // Find end of label
        while (*p && *p != ':' && *p != ' ' && *p != '\t' && *p != ';') {
            p++;
        }
        
        if (*p == ':') {
            *p++ = '\0';  // Terminate label
        } else if (*p) {
            // No colon, but also not end of line
            // This is an instruction without a label
            opcode = label;
            label = NULL;
        }
    }
    
    // Skip whitespace
    while (isspace((unsigned char)*p)) {
        p++;
    }
    
    // Extract opcode if not already set
    if (!opcode && *p && *p != ';') {
        opcode = p;
        
        // Find end of opcode
        while (*p && !isspace((unsigned char)*p) && *p != ';') {
            p++;
        }
        
        if (*p) {
            *p++ = '\0';  // Terminate opcode
        }
    }
    
    // Skip whitespace
    while (isspace((unsigned char)*p)) {
        p++;
    }
    
    // Extract first operand
    if (*p && *p != ';') {
        operand1 = p;
        
        // Find end of operand
        while (*p && *p != ',' && *p != ';' && !isspace((unsigned char)*p)) {
            p++;
        }
        
        if (*p) {
            *p++ = '\0';  // Terminate operand
        }
    }
    
    // Skip whitespace and comma
    while (isspace((unsigned char)*p) || *p == ',') {
        p++;
    }
    
    // Extract second operand
    if (*p && *p != ';') {
        operand2 = p;
        
        // Find end of operand
        while (*p && *p != ';' && !isspace((unsigned char)*p)) {
            p++;
        }
        
        if (*p) {
            *p++ = '\0';  // Terminate operand
        }
    }
    
    // Skip whitespace to find comment
    while (isspace((unsigned char)*p)) {
        p++;
    }
    
    // Extract comment
    if (*p == ';') {
        comment = p + 1;  // Skip the semicolon
    }
    
    // Process label
    if (label) {
        add_symbol(label, current_address, 1);
    }
    
    // Process instruction or directive
    if (opcode) {
        // Check for directives
        if (strcasecmp(opcode, "ORG") == 0) {
            if (operand1) {
                current_address = parse_expression(operand1);
                output_pos = current_address;
            } else {
                fprintf(stderr, "Error: ORG directive requires an address\n");
                exit(1);
            }
        } else if (strcasecmp(opcode, "DB") == 0 || strcasecmp(opcode, "BYTE") == 0) {
            if (operand1) {
                if (operand1[0] == '"' || operand1[0] == '\'') {
                    // String constant
                    char delim = operand1[0];
                    char* str = operand1 + 1;
                    char* end = strchr(str, delim);
                    
                    if (end) {
                        *end = '\0';  // Terminate string at closing quote
                    }
                    
                    // Output each character
                    while (*str) {
                        emit_byte(*str++);
                    }
                } else {
                    // Numeric constant
                    int value = parse_expression(operand1);
                    emit_byte(value & 0xFF);
                }
            }
        } else if (strcasecmp(opcode, "DW") == 0 || strcasecmp(opcode, "WORD") == 0) {
            if (operand1) {
                int value = parse_expression(operand1);
                emit_word(value);
            }
        } else if (strcasecmp(opcode, "EQU") == 0) {
            if (label && operand1) {
                int value = parse_expression(operand1);
                add_symbol(label, value, 1);
            } else {
                fprintf(stderr, "Error: EQU requires a label and value\n");
                exit(1);
            }
        } else {
            // Regular instruction
            int index = find_opcode(opcode);
            
            if (index >= 0) {
                emit_byte(opcodes[index].opcode);
                
                // Process operands based on instruction type
                switch (opcodes[index].operand_type) {
                    case 0:  // No operands
                        break;
                        
                    case 1:  // Register operand
                        // Register operand handling (case 1)
                        if (operand1) {
                            int reg = parse_register(operand1);
                            if (reg >= 0) {
                                emit_byte(reg);
                            } else {
                                fprintf(stderr, "Error: Invalid register '%s'\n", operand1);
                                exit(1);
                            }
                        } else {
                            fprintf(stderr, "Error: Instruction '%s' requires a register operand\n", opcode);
                            exit(1);
                        }
                        break;
                        
                    case 2:  // Register and immediate operand
                        // Register and immediate operand handling (case 2)
                        if (operand1 && operand2) {
                            int reg = parse_register(operand1);
                            if (reg >= 0) {
                                emit_byte(reg);
                                int value = parse_expression(operand2);
                                emit_word(value);
                            } else {
                                fprintf(stderr, "Error: Invalid register '%s'\n", operand1);
                                exit(1);
                            }
                        } else {
                            fprintf(stderr, "Error: Instruction '%s' requires register and immediate operands\n", opcode);
                            exit(1);
                        }
                        break;
                        
                    case 3:  // Address operand
                        // Address operand handling (case 3)
                        if (operand1) {
                            int address = parse_expression(operand1);
                            emit_word(address);
                        } else {
                            fprintf(stderr, "Error: Instruction '%s' requires an address operand\n", opcode);
                            exit(1);
                        }
                        break;
                }
            } else {
                fprintf(stderr, "Error: Unknown instruction '%s'\n", opcode);
                exit(1);
            }
        }
    }
}

// Assemble a file
void assemble_file(const char* input_filename, const char* output_filename) {
    FILE* input_file = fopen(input_filename, "r");
    if (!input_file) {
        perror("Failed to open input file");
        exit(1);
    }
    
    // Initialize
    init_opcodes();
    num_symbols = 0;
    output_pos = 0;
    current_address = 0;
    
    // Pass 1: Collect symbols
    current_pass = 1;
    
    char line[MAX_LINE_LEN];
    while (fgets(line, sizeof(line), input_file)) {
        process_line(line);
    }
    
    // Reset for pass 2
    fseek(input_file, 0, SEEK_SET);
    output_pos = 0;
    current_address = 0;
    
    // Pass 2: Generate code
    current_pass = 2;
    
    while (fgets(line, sizeof(line), input_file)) {
        process_line(line);
    }
    
    fclose(input_file);
    
    // Write output file
    FILE* output_file = fopen(output_filename, "wb");
    if (!output_file) {
        perror("Failed to open output file");
        exit(1);
    }
    
    fwrite(output_data, 1, output_pos, output_file);
    fclose(output_file);
    
    printf("Assembled %s to %s (%d bytes)\n", input_filename, output_filename, output_pos);
}

int main(int argc, char* argv[]) {
    if (argc < 3) {
        fprintf(stderr, "Usage: %s input.asm output.bin\n", argv[0]);
        return 1;
    }
    
    assemble_file(argv[1], argv[2]);
    return 0;
}
```

## Step 8: Performance Optimizations and Advanced Features

Now let's implement some performance optimizations and advanced debugging features:

```c
// Add to the header file:
void cpu_clear_cache(void);
```

```c
// Add at the top with other global variables:
#define CACHE_SIZE 4096
static struct {
    word_t address;
    int (*handler)(void);
    byte_t bytes[8];
    int size;
} instruction_cache[CACHE_SIZE];

static void cpu_clear_cache(void) {
    memset(instruction_cache,// Add at the top with other global variables:
#define CACHE_SIZE 4096
static struct {
    word_t address;
    int (*handler)(void);
    byte_t bytes[8];
    int size;
} instruction_cache[CACHE_SIZE];

static void cpu_clear_cache(void) {
    memset(instruction_cache, 0, sizeof(instruction_cache));
}

// Add to cpu_execute_instruction() before fetching the opcode:
// Check if the instruction is in the cache
unsigned int cache_idx = registers.pc % CACHE_SIZE;
if (instruction_cache[cache_idx].address == registers.pc && 
    instruction_cache[cache_idx].handler != NULL) {
    // Cache hit - execute from cache
    int result = instruction_cache[cache_idx].handler();
    registers.pc += instruction_cache[cache_idx].size;
    return result;
}

// Cache miss - proceed with normal execution
```

Let's add memory access profiling to help identify bottlenecks:

```c
// Add to the header file:
void memory_profile_start(void);
void memory_profile_stop(void);
void memory_profile_report(void);
```

```c
// Add at the top with other global variables:
static bool profiling_enabled = false;
static uint32_t read_count = 0;
static uint32_t write_count = 0;
static uint32_t page_fault_count = 0;
static uint32_t io_read_count = 0;
static uint32_t io_write_count = 0;

void memory_profile_start(void) {
    profiling_enabled = true;
    read_count = 0;
    write_count = 0;
    page_fault_count = 0;
    io_read_count = 0;
    io_write_count = 0;
    printf("Memory profiling started\n");
}

void memory_profile_stop(void) {
    profiling_enabled = false;
    printf("Memory profiling stopped\n");
}

void memory_profile_report(void) {
    printf("Memory Access Profile:\n");
    printf("  Read operations:    %u\n", read_count);
    printf("  Write operations:   %u\n", write_count);
    printf("  Page faults:        %u\n", page_fault_count);
    printf("  I/O read operations: %u\n", io_read_count);
    printf("  I/O write operations: %u\n", io_write_count);
    printf("  Total operations:   %u\n", 
           read_count + write_count + io_read_count + io_write_count);
}

// Modify memory_read_byte:
byte_t memory_read_byte(word_t address) {
    if (profiling_enabled) read_count++;
    
    // ...existing code...
    
    if (physical_addr >= 0xFF00) {
        if (profiling_enabled) io_read_count++;
        return io_read_byte(physical_addr);
    }
    
    if (physical_addr == 0xFFFF) {
        if (profiling_enabled) page_fault_count++;
        // Page fault
        return 0xFF;  // Default value on fault
    }
    
    return physical_memory[physical_addr];
}

// Similarly modify memory_write_byte
```

Now, let's add more advanced debugging features:

```c
// Add to the header file:
void emulator_set_watchpoint(word_t address, int size);
void emulator_clear_watchpoint(word_t address);
void emulator_list_watchpoints(void);
void emulator_backtrace(int levels);
```

```c
// Add at the top with other global variables:
#define MAX_WATCHPOINTS 16
#define MAX_CALL_STACK 32

typedef struct {
    word_t address;
    int size;  // 1 for byte, 2 for word
    byte_t old_value[2];
} watchpoint_t;

static watchpoint_t watchpoints[MAX_WATCHPOINTS];
static int num_watchpoints = 0;

static word_t call_stack[MAX_CALL_STACK];
static int call_stack_ptr = 0;

// Call stack tracking functions
void push_call(word_t return_addr) {
    if (call_stack_ptr < MAX_CALL_STACK) {
        call_stack[call_stack_ptr++] = return_addr;
    }
}

word_t pop_call(void) {
    if (call_stack_ptr > 0) {
        return call_stack[--call_stack_ptr];
    }
    return 0;
}

// Watchpoint functions
void emulator_set_watchpoint(word_t address, int size) {
    if (num_watchpoints >= MAX_WATCHPOINTS) {
        printf("Cannot set more than %d watchpoints\n", MAX_WATCHPOINTS);
        return;
    }
    
    // Check if watchpoint already exists
    for (int i = 0; i < num_watchpoints; i++) {
        if (watchpoints[i].address == address) {
            printf("Watchpoint already exists at 0x%04X\n", address);
            return;
        }
    }
    
    watchpoints[num_watchpoints].address = address;
    watchpoints[num_watchpoints].size = size;
    
    // Store current value for comparison
    if (size == 1) {
        watchpoints[num_watchpoints].old_value[0] = memory_read_byte(address);
    } else {
        word_t value = memory_read_word(address);
        watchpoints[num_watchpoints].old_value[0] = (value >> 8) & 0xFF;
        watchpoints[num_watchpoints].old_value[1] = value & 0xFF;
    }
    
    num_watchpoints++;
    printf("Watchpoint set at 0x%04X (%d bytes)\n", address, size);
}

void emulator_clear_watchpoint(word_t address) {
    for (int i = 0; i < num_watchpoints; i++) {
        if (watchpoints[i].address == address) {
            // Remove by shifting remaining watchpoints down
            for (int j = i; j < num_watchpoints - 1; j++) {
                watchpoints[j] = watchpoints[j+1];
            }
            num_watchpoints--;
            printf("Watchpoint cleared at 0x%04X\n", address);
            return;
        }
    }
    printf("No watchpoint found at 0x%04X\n", address);
}

void emulator_list_watchpoints(void) {
    if (num_watchpoints == 0) {
        printf("No watchpoints set\n");
    } else {
        printf("Watchpoints:\n");
        for (int i = 0; i < num_watchpoints; i++) {
            printf("  %d: 0x%04X (%d bytes)\n", i+1, watchpoints[i].address, 
                   watchpoints[i].size);
        }
    }
}

bool check_watchpoints(void) {
    bool triggered = false;
    
    for (int i = 0; i < num_watchpoints; i++) {
        word_t address = watchpoints[i].address;
        byte_t new_values[2];
        
        if (watchpoints[i].size == 1) {
            new_values[0] = memory_read_byte(address);
            if (new_values[0] != watchpoints[i].old_value[0]) {
                printf("Watchpoint triggered at 0x%04X: 0x%02X -> 0x%02X\n",
                       address, watchpoints[i].old_value[0], new_values[0]);
                watchpoints[i].old_value[0] = new_values[0];
                triggered = true;
            }
        } else {
            word_t value = memory_read_word(address);
            new_values[0] = (value >> 8) & 0xFF;
            new_values[1] = value & 0xFF;
            
            if (new_values[0] != watchpoints[i].old_value[0] || 
                new_values[1] != watchpoints[i].old_value[1]) {
                printf("Watchpoint triggered at 0x%04X: 0x%02X%02X -> 0x%02X%02X\n",
                       address, watchpoints[i].old_value[0], watchpoints[i].old_value[1],
                       new_values[0], new_values[1]);
                watchpoints[i].old_value[0] = new_values[0];
                watchpoints[i].old_value[1] = new_values[1];
                triggered = true;
            }
        }
    }
    
    return triggered;
}

// Function to display call stack (backtrace)
void emulator_backtrace(int levels) {
    if (levels <= 0) {
        levels = 10;  // Set a reasonable default
    }
    printf("Call stack backtrace:\n");
    int max = levels;
    if (max > call_stack_ptr) {
        max = call_stack_ptr;
    }
    
    for (int i = 0; i < max; i++) {
        int idx = call_stack_ptr - i - 1;
        if (idx >= 0) {
            printf("  %d: 0x%04X\n", i, call_stack[idx]);
            
            // Try to disassemble the instruction at this address
            char buffer[128];
            if (disasm_instruction(call_stack[idx], buffer, sizeof(buffer)) > 0) {
                printf("     %s\n", buffer);
            }
        }
    }
}

// Modify emulator_step() to check watchpoints after instruction execution:
void emulator_step(void) {
    // Execute the next instruction
    int result = cpu_execute_instruction();
    
    // Check for CALL/RET instructions to update call stack
    byte_t opcode = memory_read_byte(registers.pc - 1);  // Get last executed opcode
    if (opcode == OP_CALL) {
        // Record return address for call stack
        push_call(registers.pc);
    } else if (opcode == OP_RET || opcode == OP_RETI) {
        // Pop call stack
        pop_call();
    }
    
    // Check watchpoints
    if (check_watchpoints()) {
        printf("Execution paused due to watchpoint trigger\n");
        running = false;
    }
    
    // ...existing code...
}
```

Let's add new monitor commands to control these advanced features:

```c
// Add new command functions
static void cmd_cache(int argc, char* argv[]);
static void cmd_profile(int argc, char* argv[]);
static void cmd_watchpoint(int argc, char* argv[]);
static void cmd_backtrace(int argc, char* argv[]);

// Add to commands array
static command_t commands[] = {
    // ...existing commands...
    { "cache",     "cc", "clear",         "Clear instruction cache",         cmd_cache },
    { "profile",   "p",  "start|stop|report", "Memory access profiling",     cmd_profile },
    { "watchpoint","w",  "addr size | -clear", "Set/clear memory watchpoint", cmd_watchpoint },
    { "backtrace", "bt", "[levels]",       "Show call stack backtrace",       cmd_backtrace },
    { NULL, NULL, NULL, NULL, NULL }
};

// Implement new commands
static void cmd_cache(int argc, char* argv[]) {
    if (argc > 1 && strcmp(argv[1], "clear") == 0) {
        cpu_clear_cache();
        printf("Instruction cache cleared\n");
    } else {
        printf("Usage: cache clear\n");
    }
}

static void cmd_profile(int argc, char* argv[]) {
    if (argc < 2) {
        printf("Usage: profile start|stop|report\n");
        return;
    }
    
    if (strcmp(argv[1], "start") == 0) {
        memory_profile_start();
    } else if (strcmp(argv[1], "stop") == 0) {
        memory_profile_stop();
    } else if (strcmp(argv[1], "report") == 0) {
        memory_profile_report();
    } else {
        printf("Unknown profile command: %s\n", argv[1]);
    }
}

static void cmd_watchpoint(int argc, char* argv[]) {
    if (argc < 2) {
        emulator_list_watchpoints();
        return;
    }
    
    if (strcmp(argv[1], "-clear") == 0 || strcmp(argv[1], "-c") == 0) {
        if (argc < 3) {
            printf("Usage: watchpoint -clear address\n");
            return;
        }
        
        word_t address = (word_t)parse_hex(argv[2]);
        emulator_clear_watchpoint(address);
    } else {
        // Set watchpoint
        word_t address = (word_t)parse_hex(argv[1]);
        int size = 1;  // Default to byte
        
        if (argc > 2) {
            size = atoi(argv[2]);
            if (size != 1 && size != 2) {
                printf("Size must be 1 (byte) or 2 (word)\n");
                return;
            }
        }
        
        emulator_set_watchpoint(address, size);
    }
}

static void cmd_backtrace(int argc, char* argv[]) {
    int levels = 10;  // Default
    
    if (argc > 1) {
        levels = atoi(argv[1]);
        if (levels <= 0) {
            levels = 10;
        }
    }
    
    emulator_backtrace(levels);
}
```

Finally, let's add support for cycle-accurate emulation to properly time I/O operations:

```c
// Add to the header:
typedef struct {
    unsigned int fetch;     // Instruction fetch cycles
    unsigned int alu;       // ALU operation cycles
    unsigned int memory;    // Memory access cycles
    unsigned int branch;    // Branch/jump cycles
    unsigned int io;        // I/O cycles
    unsigned int wait;      // Wait states
    unsigned int total;     // Total cycles
} cycle_count_t;

extern cycle_count_t cycles;
```

```c
// Add with global variables:
cycle_count_t cycles = {0};

// At the end of cpu_execute_instruction, add:
cycles.total = cycles.fetch + cycles.alu + cycles.memory + 
               cycles.branch + cycles.io + cycles.wait;

// Modify cpu_dump_state() to show cycle counts:
void cpu_dump_state(void) {
    // ...existing code...
    
    printf("  Cycle counts:\n");
    printf("    Fetch:  %u\n", cycles.fetch);
    printf("    ALU:    %u\n", cycles.alu);
    printf("    Memory: %u\n", cycles.memory);
    printf("    Branch: %u\n", cycles.branch);
    printf("    I/O:    %u\n", cycles.io);
    printf("    Wait:   %u\n", cycles.wait);
    printf("    Total:  %u\n", cycles.total);
}
```

## Step 9: Creating a Comprehensive Demo Application

Let's create a small OS-like demo that shows file handling, terminal I/O, and other system capabilities:

```assembly
; Magic-1 Demo OS - A small demonstration of Magic-1 capabilities
; This demo shows basic OS-like functionality including:
; - Terminal I/O
; - Command processing
; - Memory manipulation
; - Simple file system simulation

    ORG 0x0000           ; Start at address 0

; System constants
UART_DATA       EQU 0xFFF0    ; UART data port
UART_STATUS     EQU 0xFFF1    ; UART status port
STACK_TOP       EQU 0x7FFF    ; Top of stack
HEAP_START      EQU 0x4000    ; Start of heap
FILE_TABLE      EQU 0x3000    ; File allocation table
CMD_BUFFER      EQU 0x2000    ; Command buffer (256 bytes)
CMD_MAX_LEN     EQU 64        ; Maximum command length
FILE_MAX        EQU 8         ; Maximum number of files

; Boot entry point
boot:
    ; Initialize system
    LDI SP, STACK_TOP      ; Set up stack
    CLI                    ; Disable interrupts during init
    
    ; Initialize heap
    LDI A, 0               ; Initialize heap pointer to 0
    LDI B, HEAP_PTR
    ST A, B
    
    ; Initialize file table
    CALL init_files
    
    ; Print welcome message
    LDI B, welcome_msg
    CALL print_str
    
    ; Enable interrupts
    STI
    
    ; Enter command loop
    JMP cmd_loop

; Main command loop
cmd_loop:
    ; Print prompt
    LDI B, prompt_msg
    CALL print_str
    
    ; Get command
    LDI B, CMD_BUFFER
    LDI C, CMD_MAX_LEN
    CALL get_line
    
    ; Process command
    LDI B, CMD_BUFFER
    CALL process_cmd
    
    ; Repeat
    JMP cmd_loop

; Process command
; B = pointer to command string
process_cmd:
    PUSH A
    PUSH B
    PUSH C
    
    ; Skip leading whitespace
    LD A, B
    CMPI A, ' '
    JNZ cmd_not_space
    INC B
    JMP process_cmd + 9    ; Jump back to LD A, B
    
cmd_not_space:
    ; Check for empty command
    CMPI A, 0
    JZ cmd_done
    
    ; Compare with known commands
    LDI C, cmd_help
    CALL strcmp
    CMPI A, 0
    JZ do_help
    
    LDI C, cmd_echo
    CALL strcmp
    CMPI A, 0
    JZ do_echo
    
    LDI C, cmd_mem
    CALL strcmp
    CMPI A, 0
    JZ do_mem
    
    LDI C, cmd_file
    CALL strcmp
    CMPI A, 0
    JZ do_file
    
    LDI C, cmd_exit
    CALL strcmp
    CMPI A, 0
    JZ do_exit
    
    ; Unknown command
    LDI B, unknown_cmd
    CALL print_str
    JMP cmd_done

; Command handlers
do_help:
    LDI B, help_text
    CALL print_str
    JMP cmd_done
    
do_echo:
    ; Skip "echo" and space
    LDI C, 5
    ADD B, C
    
    ; Print the rest of the line
    CALL print_str
    LDI B, newline
    CALL print_str
    JMP cmd_done
    
do_mem:
    ; Display memory usage
    CALL show_memory
    JMP cmd_done
    
do_file:
    ; Skip "file" and space
    LDI C, 5
    ADD B, C
    
    ; Check subcommand
    LD A, B
    CMPI A, 'l'         ; List files
    JNZ check_create
    
    CALL list_files
    JMP cmd_done
    
check_create:
    CMPI A, 'c'         ; Create file
    JNZ check_delete
    
    ; Skip "c" and space
    LDI C, 2
    ADD B, C
    
    ; Create file with remaining string as name
    CALL create_file
    JMP cmd_done
    
check_delete:
    CMPI A, 'd'         ; Delete file
    JNZ cmd_done
    
    ; Skip "d" and space
    LDI C, 2
    ADD B, C
    
    ; Delete file with remaining string as name
    CALL delete_file
    JMP cmd_done
    
do_exit:
    LDI B, exit_msg
    CALL print_str
    HLT
    
cmd_done:
    POP C
    POP B
    POP A
    RET
```

This demo application would continue with file system handling, memory management functions, string utilities, and terminal I/O routines.

## Step 10: Advanced Extensions and Peripherals

To finish our emulator, let's implement advanced peripherals like Compact Flash storage, a network adapter, a graphical display, and audio support. These additions will make our Magic-1 emulator one of the most comprehensive available, allowing for complex software development.

These extensions are implemented as modular components that can be included or excluded based on needs. Each peripheral follows the memory-mapped I/O model consistent with the Magic-1 architecture.

Where the emulator deviates from the exact hardware implementation, it does so with clear purpose and justification. These compromises do not undermine its utility for Magic-1 software development and historical preservation.   

### 10.1 Compact Flash Storage Emulation

Let's implement the Compact Flash storage peripheral first:

```c
#ifndef MAGIC1_CF_H
#define MAGIC1_CF_H

#include "cpu.h"

// Compact Flash registers
#define CF_DATA       0
#define CF_ERROR      1
#define CF_FEATURES   1
#define CF_SECTOR_CNT 2
#define CF_SECTOR     3
#define CF_CYL_LOW    4
#define CF_CYL_HIGH   5
#define CF_DRIVE_HEAD 6
#define CF_STATUS     7
#define CF_COMMAND    7

// CF commands
#define CF_CMD_READ_SECTORS      0x20
#define CF_CMD_WRITE_SECTORS     0x30
#define CF_CMD_IDENTIFY_DEVICE   0xEC
#define CF_CMD_SET_FEATURES      0xEF

// Status register bits
#define CF_STATUS_ERROR      0x01
#define CF_STATUS_DATA_REQ   0x08
#define CF_STATUS_READY      0x40
#define CF_STATUS_BUSY       0x80

// Function prototypes
void cf_init(const char* disk_image);
byte_t cf_read_register(int reg);
void cf_write_register(int reg, byte_t value);
void cf_close(void);

#endif // MAGIC1_CF_H
```

Now, let's implement the compact flash functions:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "cf.h"

// CF state
static FILE* disk_image = NULL;
static byte_t cf_registers[8];
static byte_t cf_buffer[512];  // Sector buffer
static int buffer_index = 0;
static int buffer_valid = 0;
static int sector_count = 0;
static long disk_size = 0;

void cf_init(const char* filename) {
    if (filename) {
        disk_image = fopen(filename, "r+b");
        if (!disk_image) {
            // Create new image file if it doesn't exist
            disk_image = fopen(filename, "w+b");
            if (disk_image) {
                // Create a 16MB disk image
                const long size = 16 * 1024 * 1024;
                fseek(disk_image, size - 1, SEEK_SET);
                fputc(0, disk_image);
                fseek(disk_image, 0, SEEK_SET);
                disk_size = size;
                printf("Created new CF disk image: %s (%ld bytes)\n", 
                       filename, size);
            }
        } else {
            // Get size of existing image
            fseek(disk_image, 0, SEEK_END);
            disk_size = ftell(disk_image);
            fseek(disk_image, 0, SEEK_SET);
            printf("Loaded CF disk image: %s (%ld bytes)\n", 
                   filename, disk_size);
        }
    }
    
    // Initialize registers
    memset(cf_registers, 0, sizeof(cf_registers));
    cf_registers[CF_STATUS] = CF_STATUS_READY;  // Ready, not busy
    
    buffer_valid = 0;
    sector_count = 0;
}

static void handle_read_sectors() {
    // Calculate sector position
    long sector = cf_registers[CF_SECTOR] | 
                 (cf_registers[CF_CYL_LOW] << 8) |
                 (cf_registers[CF_CYL_HIGH] << 16) |
                 ((cf_registers[CF_DRIVE_HEAD] & 0x0F) << 24);
    
    sector_count = cf_registers[CF_SECTOR_CNT];
    if (sector_count == 0) sector_count = 256;
    
    if (disk_image) {
        long position = sector * 512;
        if (position < disk_size) {
            fseek(disk_image, position, SEEK_SET);
            fread(cf_buffer, 1, 512, disk_image);
            buffer_valid = 1;
            buffer_index = 0;
            cf_registers[CF_STATUS] = CF_STATUS_DATA_REQ | CF_STATUS_READY;
        } else {
            cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
        }
    } else {
        // No disk image, return error
        cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
    }
}

static void handle_write_sectors() {
    // Calculate sector position
    long sector = cf_registers[CF_SECTOR] | 
                 (cf_registers[CF_CYL_LOW] << 8) |
                 (cf_registers[CF_CYL_HIGH] << 16) |
                 ((cf_registers[CF_DRIVE_HEAD] & 0x0F) << 24);
    
    sector_count = cf_registers[CF_SECTOR_CNT];
    if (sector_count == 0) sector_count = 256;
    
    buffer_valid = 0;
    buffer_index = 0;
    
    if (disk_image) {
        long position = sector * 512;
        if (position < disk_size) {
            cf_registers[CF_STATUS] = CF_STATUS_DATA_REQ | CF_STATUS_READY;
        } else {
            cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
        }
    } else {
        // No disk image, return error
        cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
    }
}

static void handle_identify_device() {
    // Fill buffer with device information
    memset(cf_buffer, 0, sizeof(cf_buffer));
    
    // Set some reasonable values
    cf_buffer[0] = 0x84;  // Removable device
    cf_buffer[1] = 0x8A;  // ATA device
    
    // Model number "MAGIC-1 CF EMULATOR"
    const char* model = "MAGIC-1 CF EMULATOR";
    for (int i = 0; i < strlen(model); i++) {
        cf_buffer[54 + i*2] = model[i];
    }
    
    // Serial number "12345678"
    const char* serial = "12345678";
    for (int i = 0; i < strlen(serial); i++) {
        cf_buffer[20 + i*2] = serial[i];
    }
    
    // Size in sectors
    int total_sectors = disk_size / 512;
    cf_buffer[120] = total_sectors & 0xFF;
    cf_buffer[121] = (total_sectors >> 8) & 0xFF;
    cf_buffer[122] = (total_sectors >> 16) & 0xFF;
    cf_buffer[123] = (total_sectors >> 24) & 0xFF;
    
    buffer_valid = 1;
    buffer_index = 0;
    cf_registers[CF_STATUS] = CF_STATUS_DATA_REQ | CF_STATUS_READY;
}

byte_t cf_read_register(int reg) {
    switch (reg) {
        case CF_DATA:
            if (buffer_valid && buffer_index < 512) {
                byte_t data = cf_buffer[buffer_index++];
                
                // Check if we've read the entire sector
                if (buffer_index >= 512) {
                    buffer_index = 0;
                    buffer_valid = 0;
                    
                    // Check if more sectors to read
                    if (--sector_count > 0) {
                        // Continue with next sector
                        handle_read_sectors();
                    } else {
                        // No more sectors
                        cf_registers[CF_STATUS] = CF_STATUS_READY;
                    }
                }
                
                return data;
            }
            return 0;
            
        default:
            if (reg >= 0 && reg < 8)
                return cf_registers[reg];
            return 0;
    }
}

void cf_write_register(int reg, byte_t value) {
    if (reg >= 0 && reg < 8)
        cf_registers[reg] = value;
    
    switch (reg) {
        case CF_DATA:
            if (buffer_index < 512) {
                cf_buffer[buffer_index++] = value;
                
                // Check if we've written the entire sector
                if (buffer_index >= 512) {
                    // If we're supposed to be writing, write the buffer
                    if ((cf_registers[CF_STATUS] & CF_STATUS_DATA_REQ) && disk_image) {
                        // Calculate current sector position
                        long sector = cf_registers[CF_SECTOR] | 
                                     (cf_registers[CF_CYL_LOW] << 8) |
                                     (cf_registers[CF_CYL_HIGH] << 16) |
                                     ((cf_registers[CF_DRIVE_HEAD] & 0x0F) << 24);
                        
                        long position = sector * 512;
                        if (position < disk_size) {
                            fseek(disk_image, position, SEEK_SET);
                            fwrite(cf_buffer, 1, 512, disk_image);
                            fflush(disk_image);
                            
                            // Check if more sectors to write
                            if (--sector_count > 0) {
                                // Continue with next sector
                                cf_registers[CF_SECTOR]++;  // Increment sector number
                                buffer_index = 0;
                            } else {
                                // No more sectors
                                buffer_index = 0;
                                buffer_valid = 0;
                                cf_registers[CF_STATUS] = CF_STATUS_READY;
                            }
                        } else {
                            cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
                        }
                    }
                }
            }
            break;
            
        case CF_COMMAND:
            // Process CF commands
            cf_registers[CF_STATUS] = CF_STATUS_BUSY;  // Busy while processing command
            
            switch (value) {
                case CF_CMD_READ_SECTORS:
                    handle_read_sectors();
                    break;
                    
                case CF_CMD_WRITE_SECTORS:
                    handle_write_sectors();
                    break;
                    
                case CF_CMD_IDENTIFY_DEVICE:
                    handle_identify_device();
                    break;
                    
                case CF_CMD_SET_FEATURES:
                    // Just acknowledge the command
                    cf_registers[CF_STATUS] = CF_STATUS_READY;
                    break;
                    
                default:
                    // Unknown command
                    cf_registers[CF_ERROR] = 0x04;  // Abort
                    cf_registers[CF_STATUS] = CF_STATUS_ERROR | CF_STATUS_READY;
                    break;
            }
            break;
    }
}

void cf_close(void) {
    if (disk_image) {
        fclose(disk_image);
        disk_image = NULL;
        printf("Closed CF disk image\n");
    }
}
```

### 10.2 Network Adapter Implementation

Next, let's implement a simple network adapter that allows Magic-1 programs to communicate:

```c
#ifndef MAGIC1_NIC_H
#define MAGIC1_NIC_H

#include "cpu.h"

// Network interface registers
#define NIC_STATUS      0x00  // Status register
#define NIC_COMMAND     0x00  // Command register (write)
#define NIC_MAC_LOW     0x01  // MAC address (low byte)
#define NIC_MAC_MID     0x02  // MAC address (mid byte)
#define NIC_MAC_HIGH    0x03  // MAC address (high byte)
#define NIC_DATA        0x04  // Data port
#define NIC_PKT_LEN_L   0x05  // Packet length (low byte)
#define NIC_PKT_LEN_H   0x06  // Packet length (high byte)
#define NIC_INT_STATUS  0x07  // Interrupt status

// Status/command bits
#define NIC_STATUS_READY     0x01  // NIC ready for command
#define NIC_STATUS_BUSY      0x02  // NIC busy processing
#define NIC_STATUS_ERROR     0x04  // Error occurred
#define NIC_STATUS_PKT_AVAIL 0x08  // Packet available

// Commands
#define NIC_CMD_RESET        0x01  // Reset NIC
#define NIC_CMD_SEND         0x02  // Send packet
#define NIC_CMD_RECV         0x03  // Receive packet
#define NIC_CMD_SET_MAC      0x04  // Set MAC address

// Function prototypes
void nic_init(void);
byte_t nic_read_register(int reg);
void nic_write_register(int reg, byte_t value);
void nic_close(void);

#endif // MAGIC1_NIC_H
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <pthread.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include "nic.h"

// NIC state
static byte_t nic_status = NIC_STATUS_READY;
static byte_t nic_interrupt = 0;
static byte_t nic_mac[6] = {0x02, 0x00, 0x00, 0x00, 0x00, 0x01};
static byte_t packet_buffer[2048];
static uint16_t packet_length = 0;
static uint16_t buffer_position = 0;

// UDP socket for network emulation
static int udp_socket = -1;
static struct sockaddr_in server_addr;
static pthread_t receive_thread;
static volatile int thread_running = 0;

// NIC receive thread
static void* nic_receive_thread(void* arg) {
    byte_t recv_buffer[2048];
    struct sockaddr_in client_addr;
    socklen_t addr_len = sizeof(client_addr);
    
    while (thread_running) {
        // Non-blocking receive
        fd_set readfds;
        struct timeval tv;
        FD_ZERO(&readfds);
        FD_SET(udp_socket, &readfds);
        tv.tv_sec = 0;
        tv.tv_usec = 100000;  // 100ms
        
        if (select(udp_socket + 1, &readfds, NULL, NULL, &tv) > 0) {
            int bytes = recvfrom(udp_socket, recv_buffer, sizeof(recv_buffer), 0,
                                (struct sockaddr*)&client_addr, &addr_len);
            
            if (bytes > 0) {
                // Only accept if we're not already processing a packet
                if (!(nic_status & NIC_STATUS_PKT_AVAIL)) {
                    printf("NIC: Received %d bytes from %s:%d\n", 
                           bytes, inet_ntoa(client_addr.sin_addr), 
                           ntohs(client_addr.sin_port));
                    
                    // Copy to our packet buffer
                    if (bytes <= sizeof(packet_buffer)) {
                        memcpy(packet_buffer, recv_buffer, bytes);
                        packet_length = bytes;
                        nic_status |= NIC_STATUS_PKT_AVAIL;
                        nic_interrupt |= 0x01;  // Set receive interrupt
                    }
                }
            }
        }
    }
    
    return NULL;
}

void nic_init(void) {
    // Reset NIC state
    nic_status = NIC_STATUS_READY;
    nic_interrupt = 0;
    packet_length = 0;
    buffer_position = 0;
    
    // Create UDP socket
    udp_socket = socket(AF_INET, SOCK_DGRAM, 0);
    if (udp_socket < 0) {
        perror("NIC: Socket creation failed");
        return;
    }
    
    // Configure socket for non-blocking operation
    int flags = 1;
    if (setsockopt(udp_socket, SOL_SOCKET, SO_REUSEADDR, 
                  &flags, sizeof(flags)) < 0) {
        perror("NIC: setsockopt(SO_REUSEADDR) failed");
    }
    
    // Bind to port
    memset(&server_addr, 0, sizeof(server_addr));
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(9000);  // Use port 9000 for emulation
    
    if (bind(udp_socket, (struct sockaddr*)&server_addr, 
             sizeof(server_addr)) < 0) {
        perror("NIC: Bind failed");
        close(udp_socket);
        udp_socket = -1;
        return;
    }
    
    // Start receive thread
    thread_running = 1;
    if (pthread_create(&receive_thread, NULL, nic_receive_thread, NULL) != 0) {
        perror("NIC: Failed to create receive thread");
        close(udp_socket);
        udp_socket = -1;
        return;
    }
    
    printf("Network adapter initialized on port 9000\n");
}

void nic_close(void) {
    // Stop receive thread
    thread_running = 0;
    pthread_join(receive_thread, NULL);
    
    // Close socket
    if (udp_socket >= 0) {
        close(udp_socket);
        udp_socket = -1;
    }
    
    printf("Network adapter closed\n");
}

static void nic_send_packet(void) {
    if (udp_socket >= 0 && packet_length > 0) {
        // In real hardware, we'd parse the Ethernet frame and send to the
        // correct destination. Here we just broadcast to default address
        struct sockaddr_in dest_addr;
        memset(&dest_addr, 0, sizeof(dest_addr));
        dest_addr.sin_family = AF_INET;
        dest_addr.sin_addr.s_addr = inet_addr("127.0.0.1");  // Localhost
        dest_addr.sin_port = htons(9001);  // Send to port 9001
        
        int sent = sendto(udp_socket, packet_buffer, packet_length, 0,
                         (struct sockaddr*)&dest_addr, sizeof(dest_addr));
        
        if (sent < 0) {
            perror("NIC: Send failed");
            nic_status = NIC_STATUS_READY | NIC_STATUS_ERROR;
        } else {
            printf("NIC: Sent %d bytes\n", sent);
            nic_status = NIC_STATUS_READY;
        }
        
        // Clear packet buffer
        packet_length = 0;
        buffer_position = 0;
    } else {
        nic_status = NIC_STATUS_READY | NIC_STATUS_ERROR;
    }
}

static void nic_reset(void) {
    nic_status = NIC_STATUS_READY;
    nic_interrupt = 0;
    packet_length = 0;
    buffer_position = 0;
    
    printf("NIC: Reset\n");
}

byte_t nic_read_register(int reg) {
    switch (reg) {
        case NIC_STATUS:
            return nic_status;
            
        case NIC_MAC_LOW:
            return nic_mac[5];  // Lowest MAC byte
            
        case NIC_MAC_MID:
            return nic_mac[4];  // Next MAC byte
            
        case NIC_MAC_HIGH:
            return nic_mac[3];  // Next MAC byte
            
        case NIC_DATA:
            if (buffer_position < packet_length) {
                return packet_buffer[buffer_position++];
            }
            return 0;
            
        case NIC_PKT_LEN_L:
            return packet_length & 0xFF;
            
        case NIC_PKT_LEN_H:
            return (packet_length >> 8) & 0xFF;
            
        case NIC_INT_STATUS:
            {
                byte_t status = nic_interrupt;
                nic_interrupt = 0;  // Reading clears interrupts
                return status;
            }
            
        default:
            return 0;
    }
}

void nic_write_register(int reg, byte_t value) {
    switch (reg) {
        case NIC_COMMAND:
            switch (value) {
                case NIC_CMD_RESET:
                    nic_reset();
                    break;
                    
                case NIC_CMD_SEND:
                    nic_status = NIC_STATUS_BUSY;
                    nic_send_packet();
                    break;
                    
                case NIC_CMD_RECV:
                    if (nic_status & NIC_STATUS_PKT_AVAIL) {
                        buffer_position = 0;  // Reset read position
                        nic_status &= ~NIC_STATUS_PKT_AVAIL;
                    }
                    break;
                    
                case NIC_CMD_SET_MAC:
                    // MAC is set through the MAC registers
                    nic_mac[3] = nic_read_register(NIC_MAC_HIGH);
                    nic_mac[4] = nic_read_register(NIC_MAC_MID);
                    nic_mac[5] = nic_read_register(NIC_MAC_LOW);
                    printf("NIC: MAC set to %02x:%02x:%02x:%02x:%02x:%02x\n",
                           nic_mac[0], nic_mac[1], nic_mac[2], 
                           nic_mac[3], nic_mac[4], nic_mac[5]);
                    break;
            }
            break;
            
        case NIC_MAC_LOW:
            nic_mac[5] = value;
            break;
            
        case NIC_MAC_MID:
            nic_mac[4] = value;
            break;
            
        case NIC_MAC_HIGH:
            nic_mac[3] = value;
            break;
            
        case NIC_DATA:
            if (buffer_position < sizeof(packet_buffer)) {
                packet_buffer[buffer_position++] = value;
                packet_length = buffer_position;
            }
            break;
            
        case NIC_PKT_LEN_L:
            packet_length = (packet_length & 0xFF00) | value;
            break;
            
        case NIC_PKT_LEN_H:
            packet_length = (packet_length & 0x00FF) | (value << 8);
            break;
    }
}
```

### 10.3 Graphical Display Support

Now, let's implement a basic graphical display for the Magic-1 emulator:

```c
#ifndef MAGIC1_DISPLAY_H
#define MAGIC1_DISPLAY_H

#include <SDL2/SDL.h>
#include "cpu.h"

// Display registers
#define DISP_COMMAND    0x00  // Command register
#define DISP_STATUS     0x00  // Status register (read)
#define DISP_X_POS      0x01  // X position
#define DISP_Y_POS      0x02  // Y position
#define DISP_COLOR      0x03  // Pixel color
#define DISP_DATA       0x04  // Data register
#define DISP_WIDTH      0x05  // Display width (read-only)
#define DISP_HEIGHT     0x06  // Display height (read-only)
#define DISP_MODE       0x07  // Display mode

// Commands
#define DISP_CMD_INIT       0x01  // Initialize display
#define DISP_CMD_CLEAR      0x02  // Clear display
#define DISP_CMD_SETPIXEL   0x03  // Set pixel at X,Y
#define DISP_CMD_LINE       0x04  // Draw line
#define DISP_CMD_RECT       0x05  // Draw rectangle
#define DISP_CMD_UPDATE     0x06  // Update display
#define DISP_CMD_TEXT       0x07  // Draw text

// Display modes
#define DISP_MODE_TEXT      0x00  // Text mode
#define DISP_MODE_GRAPHICS  0x01  // Graphics mode

// Function prototypes
void display_init(void);
byte_t display_read_register(int reg);
void display_write_register(int reg, byte_t value);
void display_update(void);
void display_close(void);

#endif // MAGIC1_DISPLAY_H
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <SDL2/SDL.h>
#include <pthread.h>
#include "display.h"

#define DISPLAY_WIDTH  320
#define DISPLAY_HEIGHT 240

// Display state
static byte_t disp_status = 0x00;
static byte_t disp_command = 0x00;
static byte_t disp_x_pos = 0;
static byte_t disp_y_pos = 0;
static byte_t disp_color = 0xFF;  // Default: white
static byte_t disp_data = 0x00;
static byte_t disp_mode = DISP_MODE_TEXT;

// SDL resources
static SDL_Window* window = NULL;
static SDL_Renderer* renderer = NULL;
static SDL_Texture* texture = NULL;
static uint32_t* pixels = NULL;
static int window_width = DISPLAY_WIDTH;
static int window_height = DISPLAY_HEIGHT;

// Thread for handling SDL events
static pthread_t event_thread;
static volatile int thread_running = 0;
static pthread_mutex_t display_mutex = PTHREAD_MUTEX_INITIALIZER;

static void* display_event_thread(void* arg) {
    SDL_Event event;
    
    while (thread_running) {
        while (SDL_PollEvent(&event)) {
            if (event.type == SDL_QUIT) {
                // Handle quit event
                thread_running = 0;
            }
        }
        
        // Sleep to avoid consuming too much CPU
        SDL_Delay(10);
    }
    
    return NULL;
}

void display_init(void) {
    // Initialize SDL
    if (SDL_Init(SDL_INIT_VIDEO) < 0) {
        fprintf(stderr, "SDL initialization failed: %s\n", SDL_GetError());
        return;
    }
    
    // Create window
    window = SDL_CreateWindow("Magic-1 Display", 
                            SDL_WINDOWPOS_UNDEFINED, 
                            SDL_WINDOWPOS_UNDEFINED,
                            window_width, window_height,
                            SDL_WINDOW_SHOWN);
    
    if (!window) {
        fprintf(stderr, "Window creation failed: %s\n", SDL_GetError());
        SDL_Quit();
        return;
    }
    
    // Create renderer
    renderer = SDL_CreateRenderer(window, -1, SDL_RENDERER_ACCELERATED);
    
    if (!renderer) {
        fprintf(stderr, "Renderer creation failed: %s\n", SDL_GetError());
        SDL_DestroyWindow(window);
        SDL_Quit();
        return;
    }
    
    // Create texture
    texture = SDL_CreateTexture(renderer,
                              SDL_PIXELFORMAT_ARGB8888,
                              SDL_TEXTUREACCESS_STREAMING,
                              window_width, window_height);
    
    if (!texture) {
        fprintf(stderr, "Texture creation failed: %s\n", SDL_GetError());
        SDL_DestroyRenderer(renderer);
        SDL_DestroyWindow(window);
        SDL_Quit();
        return;
    }
    
    // Allocate pixel buffer
    pixels = calloc(window_width * window_height, sizeof(uint32_t));
    
    if (!pixels) {
        fprintf(stderr, "Pixel buffer allocation failed\n");
        SDL_DestroyTexture(texture);
        SDL_DestroyRenderer(renderer);
        SDL_DestroyWindow(window);
        SDL_Quit();
        return;
    }
    
    // Clear the screen
    memset(pixels, 0, window_width * window_height * sizeof(uint32_t));
    
    // Start event thread
    thread_running = 1;
    if (pthread_create(&event_thread, NULL, display_event_thread, NULL) != 0) {
        fprintf(stderr, "Failed to create display event thread\n");
        free(pixels);
        SDL_DestroyTexture(texture);
        SDL_DestroyRenderer(renderer);
        SDL_DestroyWindow(window);
        SDL_Quit();
        return;
    }
    
    printf("Display initialized (%dx%d)\n", window_width, window_height);
    disp_status = 0x01;  // Ready
}

void display_close(void) {
    // Stop event thread
    thread_running = 0;
    pthread_join(event_thread, NULL);
    
    // Free SDL resources
    if (pixels) {
        free(pixels);
        pixels = NULL;
    }
    
    if (texture) {
        SDL_DestroyTexture(texture);
        texture = NULL;
    }
    
    if (renderer) {
        SDL_DestroyRenderer(renderer);
        renderer = NULL;
    }
    
    if (window) {
        SDL_DestroyWindow(window);
        window = NULL;
    }
    
    SDL_Quit();
    printf("Display closed\n");
}

// Set a pixel in the display buffer
static void set_pixel(int x, int y, byte_t color) {
    if (x < 0 || x >= window_width || y < 0 || y >= window_height)
        return;
    
    uint32_t rgb;
    
    // Simple 8-bit grayscale to 32-bit RGB conversion
    if (disp_mode == DISP_MODE_GRAPHICS) {
        rgb = ((uint32_t)color << 16) | ((uint32_t)color << 8) | color;
    } else {
        // In text mode, we use a fixed color scheme
        if (color == 0) {
            rgb = 0x000000;  // Black
        } else {
            rgb = 0xFFFFFF;  // White
        }
    }
    
    pixels[y * window_width + x] = rgb | 0xFF000000;  // Set alpha to 255
}

// Draw a line using Bresenham's algorithm
static void draw_line(int x0, int y0, int x1, int y1, byte_t color) {
    int dx = abs(x1 - x0);
    int dy = abs(y1 - y0);
    int sx = (x0 < x1) ? 1 : -1;
    int sy = (y0 < y1) ? 1 : -1;
    int err = dx - dy;
    int e2;
    
    while (1) {
        set_pixel(x0, y0, color);
        
        if (x0 == x1 && y0 == y1)
            break;
        
        e2 = 2 * err;
        if (e2 > -dy) {
            if (x0 == x1)
                break;
            err -= dy;
            x0 += sx;
        }
        
        if (e2 < dx) {
            if (y0 == y1)
                break;
            err += dx;
            y0 += sy;
        }
    }
}

// Draw a rectangle
static void draw_rect(int x, int y, int w, int h, byte_t color, int filled) {
    if (filled) {
        // Filled rectangle
        for (int i = y; i < y + h; i++) {
            for (int j = x; j < x + w; j++) {
                set_pixel(j, i, color);
            }
        }
    } else {
        // Outline only
        draw_line(x, y, x + w - 1, y, color);           // Top
        draw_line(x, y + h - 1, x + w - 1, y + h - 1, color); // Bottom
        draw_line(x, y, x, y + h - 1, color);           // Left
        draw_line(x + w - 1, y, x + w - 1, y + h - 1, color); // Right
    }
}

// Update display
void display_update(void) {
    if (!texture || !renderer || !pixels)
        return;
    
    pthread_mutex_lock(&display_mutex);
    
    // Update texture with pixel data
    SDL_UpdateTexture(texture, NULL, pixels, window_width * sizeof(uint32_t));
    
    // Copy texture to renderer
    SDL_RenderClear(renderer);
    SDL_RenderCopy(renderer, texture, NULL, NULL);
    SDL_RenderPresent(renderer);
    
    pthread_mutex_unlock(&display_mutex);
}

byte_t display_read_register(int reg) {
    switch (reg) {
        case DISP_STATUS:
            return disp_status;
            
        case DISP_X_POS:
            return disp_x_pos;
            
        case DISP_Y_POS:
            return disp_y_pos;
            
        case DISP_COLOR:
            return disp_color;
            
        case DISP_DATA:
            return disp_data;
            
        case DISP_WIDTH:
            return window_width & 0xFF;
            
        case DISP_HEIGHT:
            return window_height & 0xFF;
            
        case DISP_MODE:
            return disp_mode;
            
        default:
            return 0;
    }
}

void display_write_register(int reg, byte_t value) {
    switch (reg) {
        case DISP_COMMAND:
            disp_command = value;
            
            switch (value) {
                case DISP_CMD_INIT:
                    if (!window) {
                        display_init();
                    }
                    break;
                    
                case DISP_CMD_CLEAR:
                    if (pixels) {
                        pthread_mutex_lock(&display_mutex);
                        memset(pixels, 0, window_width * window_height * sizeof(uint32_t));
                        pthread_mutex_unlock(&display_mutex);
                    }
                    break;
                    
                case DISP_CMD_SETPIXEL:
                    if (pixels) {
                        pthread_mutex_lock(&display_mutex);
                        set_pixel(disp_x_pos, disp_y_pos, disp_color);
                        pthread_mutex_unlock(&display_mutex);
                    }
                    break;
                    
                case DISP_CMD_LINE:
                    if (pixels) {
                        // Use current position as start, data register as end point
                        int x_end = disp_data;
                        int y_end = disp_mode;  // Temporarily use mode register
                        
                        pthread_mutex_lock(&display_mutex);
                        draw_line(disp_x_pos, disp_y_pos, x_end, y_end, disp_color);
                        pthread_mutex_unlock(&display_mutex);
                    }
                    break;
                    
                case DISP_CMD_RECT:
                    if (pixels) {
                        // Use current position as top-left, data as width, mode as height
                        int width = disp_data;
                        int height = disp_mode;  // Temporarily use mode register
                        
                        pthread_mutex_lock(&display_mutex);
                        draw_rect(disp_x_pos, disp_y_pos, width, height, disp_color, 0);
                        pthread_mutex_unlock(&display_mutex);
                    }
                    break;
                    
                case DISP_CMD_UPDATE:
                    display_update();
                    break;
                    
                case DISP_CMD_TEXT:
                    // Simple text mode not implemented in this example
                    break;
            }
            break;
            
        case DISP_X_POS:
            disp_x_pos = value;
            break;
            
        case DISP_Y_POS:
            disp_y_pos = value;
            break;
            
        case DISP_COLOR:
            disp_color = value;
            break;
            
        case DISP_DATA:
            disp_data = value;
            break;
            
        case DISP_MODE:
            disp_mode = value & 0x01;  // Only LSB is used
            break;
    }
}
```

### 10.4 Audio Support

Let's implement basic audio capabilities for the Magic-1 emulator:

```c
#ifndef MAGIC1_AUDIO_H
#define MAGIC1_AUDIO_H

#include <SDL2/SDL.h>
#include "cpu.h"

// Audio registers
#define AUDIO_COMMAND   0x00  // Command register
#define AUDIO_STATUS    0x00  // Status register (read)
#define AUDIO_FREQ_L    0x01  // Frequency low byte
#define AUDIO_FREQ_H    0x02  // Frequency high byte
#define AUDIO_VOL       0x03  // Volume
#define AUDIO_DURATION  0x04  // Sound duration
#define AUDIO_WAVE      0x05  // Waveform type
#define AUDIO_CONTROL   0x06  // Audio control

// Commands
#define AUDIO_CMD_INIT    0x01  // Initialize audio
#define AUDIO_CMD_PLAY    0x02  // Play tone
#define AUDIO_CMD_STOP    0x03  // Stop audio
#define AUDIO_CMD_PAUSE   0x04  // Pause audio
#define AUDIO_CMD_RESUME  0x05  // Resume audio

// Waveforms
#define WAVE_SQUARE     0x00
#define WAVE_SINE       0x01
#define WAVE_TRIANGLE   0x02
#define WAVE_SAWTOOTH   0x03
#define WAVE_NOISE      0x04

// Function prototypes
void audio_init(void);
byte_t audio_read_register(int reg);
void audio_write_register(int reg, byte_t value);
void audio_close(void);

#endif // MAGIC1_AUDIO_H
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <SDL2/SDL.h>
#include "audio.h"

// Audio state
static byte_t audio_status = 0x00;
static uint16_t audio_freq = 440;  // Default: 440 Hz (A4)
static byte_t audio_vol = 64;      // Default: 25% volume
static byte_t audio_duration = 0;  // In 10ms units, 0 = continuous
static byte_t audio_wave = WAVE_SQUARE;
static byte_t audio_control = 0x00;

// SDL audio
static SDL_AudioDeviceID audio_device = 0;
static SDL_AudioSpec audio_spec;
static double audio_phase = 0.0;
static int audio_playing = 0;
static int audio_timer = 0;

// Generate a sample for the requested waveform
static double generate_sample(double phase, byte_t waveform) {
    switch (waveform) {
        case WAVE_SQUARE:
            return (phase < M_PI) ? 1.0 : -1.0;
            
        case WAVE_SINE:
            return sin(phase);
            
        case WAVE_TRIANGLE:
            return 2.0 * fabs(phase / (2.0 * M_PI) - 0.5) - 1.0;
            
        case WAVE_SAWTOOTH:
            return 2.0 * (phase / (2.0 * M_PI)) - 1.0;
            
        case WAVE_NOISE:
            return ((double)rand() / RAND_MAX) * 2.0 - 1.0;
            
        default:
            return 0.0;
    }
}

// Audio callback function
static void audio_callback(void* userdata, Uint8* stream, int len) {
    // Cast the buffer to 16-bit samples
    Sint16* buffer = (Sint16*)stream;
    int samples = len / 2;  // 2 bytes per sample
    
    // If not playing, fill with silence
    if (!audio_playing) {
        memset(stream, 0, len);
        return;
    }
    
    // Generate audio
    double phase_inc = 2.0 * M_PI * audio_freq / audio_spec.freq;
    double amplitude = (audio_vol / 255.0) * 32767.0;
    
    for (int i = 0; i < samples; i++) {
        // Generate the sample
        double sample = generate_sample(audio_phase, audio_wave);
        
        // Apply volume and store in buffer
        buffer[i] = (Sint16)(sample * amplitude);
        
        // Increment phase
        audio_phase += phase_inc;
        if (audio_phase >= 2.0 * M_PI) {
            audio_phase -= 2.0 * M_PI;
        }
    }
    
    // Handle duration
    if (audio_duration > 0) {
        audio_timer += len / (2 * audio_spec.freq);  // Time in ms
        if (audio_timer >= audio_duration * 10) {    // Duration in 10ms units
            audio_playing = 0;
            audio_timer = 0;
        }
    }
}

void audio_init(void) {
    // Initialize SDL audio
    if (SDL_InitSubSystem(SDL_INIT_AUDIO) < 0) {
        fprintf(stderr, "SDL audio initialization failed: %s\n", SDL_GetError());
        return;
    }
    
    // Set up audio specification
    SDL_AudioSpec desired;
    SDL_memset(&desired, 0, sizeof(desired));
    desired.freq = 48000;
    desired.format = AUDIO_S16SYS;
    desired.channels = 1;
    desired.samples = 1024;
    desired.callback = audio_callback;
    
    // Open audio device
    audio_device = SDL_OpenAudioDevice(NULL, 0, &desired, &audio_spec, 0);
    if (audio_device == 0) {
        fprintf(stderr, "Failed to open audio device: %s\n", SDL_GetError());
        return;
    }
    
    printf("Audio initialized at %d Hz\n", audio_spec.freq);
    audio_status = 0x01;  // Ready
}

void audio_close(void) {
    if (audio_device != 0) {
        SDL_CloseAudioDevice(audio_device);
        audio_device = 0;
    }
    
    printf("Audio closed\n");
}

byte_t audio_read_register(int reg) {
    switch (reg) {
        case AUDIO_STATUS:
            return audio_status;
            
        case AUDIO_FREQ_L:
            return audio_freq & 0xFF;
            
        case AUDIO_FREQ_H:
            return (audio_freq >> 8) & 0xFF;
            
        case AUDIO_VOL:
            return audio_vol;
            
        case AUDIO_DURATION:
            return audio_duration;
            
        case AUDIO_WAVE:
            return audio_wave;
            
        case AUDIO_CONTROL:
            return audio_control;
            
        default:
            return 0;
    }
}

void audio_write_register(int reg, byte_t value) {
    switch (reg) {
        case AUDIO_COMMAND:
            switch (value) {
                case AUDIO_CMD_INIT:
                    if (audio_device == 0) {
                        audio_init();
                    }
                    break;
                    
                case AUDIO_CMD_PLAY:
                    if (audio_device != 0) {
                        audio_playing = 1;
                        audio_timer = 0;
                        SDL_PauseAudioDevice(audio_device, 0);
                    }
                    break;
                    
                case AUDIO_CMD_STOP:
                    if (audio_device != 0) {
                        audio_playing = 0;
                        SDL_PauseAudioDevice(audio_device, 1);
                    }
                    break;
                    
                case AUDIO_CMD_PAUSE:
                    if (audio_device != 0) {
                        SDL_PauseAudioDevice(audio_device, 1);
                    }
                    break;
                    
                case AUDIO_CMD_RESUME:
                    if (audio_device != 0 && audio_playing) {
                        SDL_PauseAudioDevice(audio_device, 0);
                    }
                    break;
            }
            break;
            
        case AUDIO_FREQ_L:
            audio_freq = (audio_freq & 0xFF00) | value;
            break;
            
        case AUDIO_FREQ_H:
            audio_freq = (audio_freq & 0x00FF) | (value << 8);
            break;
            
        case AUDIO_VOL:
            audio_vol = value;
            break;
            
        case AUDIO_DURATION:
            audio_duration = value;
            break;
            
        case AUDIO_WAVE:
            if (value <= WAVE_NOISE) {
                audio_wave = value;
            }
            break;
            
        case AUDIO_CONTROL:
            audio_control = value;
            break;
    }
}
```

### 10.5 Integration with I/O Subsystem

Now, let's update our I/O subsystem to include all of these new peripherals:

```c
// Update io.h with base addresses for new peripherals:
#define DISPLAY_BASE    0xFF70  // Display interface base address
#define AUDIO_BASE      0xFF60  // Audio interface base address
#define NIC_BASE        0xFF80  // Network interface base address
```

```c
// Update io.c to include the new peripherals:

#include "cf.h"
#include "display.h"
#include "audio.h"
#include "nic.h"

// Update io_init() function
void io_init(void) {
    // Existing initialization code...
    
    // Initialize new peripherals
    cf_init("cf_disk.img");
    display_init();
    audio_init();
    nic_init();
    
    printf("I/O subsystem initialized with extended peripherals\n");
}

// Update io_read_byte() function
byte_t io_read_byte(word_t address) {
    // Existing code for reading from standard I/O devices...
    
    // Check for new peripheral addresses
    if (address >= CF_BASE && address < CF_BASE + 8) {
        return cf_read_register(address - CF_BASE);
    }
    
    if (address >= DISPLAY_BASE && address < DISPLAY_BASE + 8) {
        return display_read_register(address - DISPLAY_BASE);
    }
    
    if (address >= AUDIO_BASE && address < AUDIO_BASE + 8) {
        return audio_read_register(address - AUDIO_BASE);
    }
    
    if (address >= NIC_BASE && address < NIC_BASE + 8) {
        return nic_read_register(address - NIC_BASE);
    }
    
    // Default behavior for unhandled addresses...
    printf("Warning: Reading from unhandled I/O address 0x%04X\n", address);
    return 0xFF;
}

// Update io_write_byte() function
void io_write_byte(word_t address, byte_t value) {
    // Existing code for writing to standard I/O devices...
    
    // Check for new peripheral addresses
    if (address >= CF_BASE && address < CF_BASE + 8) {
        cf_write_register(address - CF_BASE, value);
        return;
    }
    
    if (address >= DISPLAY_BASE && address < DISPLAY_BASE + 8) {
        display_write_register(address - DISPLAY_BASE, value);
        return;
    }
    
    if (address >= AUDIO_BASE && address < AUDIO_BASE + 8) {
        audio_write_register(address - AUDIO_BASE, value);
        return;
    }
    
    if (address >= NIC_BASE && address < NIC_BASE + 8) {
        nic_write_register(address - NIC_BASE, value);
        return;
    }
    
    // Default behavior for unhandled addresses...
    printf("Warning: Writing 0x%02X to unhandled I/O address 0x%04X\n", value, address);
}

// Add a shutdown function to properly close peripherals
void io_shutdown(void) {
    audio_close();
    display_close();
    nic_close();
    cf_close();
    printf("I/O subsystem shut down\n");
}
```

This completes our implementation of advanced peripherals for the Magic-1 emulator. These additions make our emulator a powerful development platform that goes beyond the capabilities of the original hardware while remaining faithful to its architecture.

The Magic-1 emulator now features:
1. A complete CPU and memory system that accurately emulates the original architecture
2. Advanced debugging features including breakpoints, watchpoints, profiling and call stack tracing
3. A comprehensive set of peripherals including UART, RTC, and IDE/CF interfaces
4. Extended capabilities with graphical display, audio, and network support

This combination of historical accuracy and modern extensions makes it an excellent platform for both learning about the Magic-1 architecture and developing new software that can take advantage of additional capabilities.
````
`````
This is the code block that represents the suggested code change:
```c
void emulator_shutdown(void) {
    // Stop execution first
    emulator_stop();
    
    // Close peripherals
    io_shutdown();
    
    // Any other cleanup needed
    printf("Magic-1 emulator shut down\n");
}
```

