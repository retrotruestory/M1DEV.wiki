# Magic-1 Computer Bootloader Analysis

## Core Components

### Hardware Interfaces
- **UART Communication (Dual Ports)**
  - Primary UART (UART0) at 0xFFF0 for console
  - Secondary UART (UART1) at 0xFFE0 for auxiliary
  - Configurable baud rates (1200-38400)
  - Hardware flow control (RTS/CTS)
  - Software flow control (XON/XOFF)

- **IDE/CF Storage Interface**
  - Support for Master/Slave IDE devices
  - Compact Flash in True IDE mode
  - 8-bit data transfer mode for CF
  - CHS and LBA addressing modes
  - 512-byte sector operations

- **Real-Time Clock**
  - Base address 0xFFD0
  - Time/date registers
  - Interrupt control
  - Hold/busy status monitoring

### Memory Management
- **Paging System**
  - 22-bit physical address space
  - 2KB page size
  - Page attributes (Present, Writeable, SRAM/Device, Wait states)
  - Split code/data pages (32 each)
  - Device memory mapping in last page

### Boot Process

1. **Initial Setup**
```c
void setup_address_space() {
    // 1. Set up initial page table mapping
    // 2. Enable paging
    // 3. Copy ROM to SRAM (0x20000-0x27FFF)
    // 4. Remap supervisor space
}
```

2. **Hardware Initialization**
- UART configuration
- RTC setup
- IDE/CF detection and initialization
- Page table setup
- Post codes for debug (0x01-0x0A)

3. **Boot Image Management**
```c
typedef struct {
    int pid;
    char name[16];
    char free;
    char loaded;
    char default_image;
    char split;
} t_process;
```

### Key Features

1. **Image Management**
- Support for 8 boot images
- Intel HEX file loading
- Split/unified code/data spaces
- PID-based image isolation
- Default image selection

2. **Storage Operations**
- Sector read/write abstraction
- Drive identification
- Error handling and recovery
- CHS/LBA translation

3. **Security**
- Password protection for critical operations
- Command access control
- System state validation

## Command Interface

### Available Commands
```plaintext
S - Set active drive
P - Show image table
3 - Display drive info
L - Load boot image (Intel hex)
Z - Set default boot image
D - Delete boot image
B - Boot an image
R - Read image table from disk
W - Write boot images to disk
Q - Toggle pre-boot pause
```

### Implementation Details

1. **Boot Image Loading**
```c
void read_intel_hex(unsigned int slot) {
    // 1. Parse Intel HEX records
    // 2. Validate checksums
    // 3. Write to appropriate memory space
    // 4. Handle split/unified spaces
}
```

2. **Image Staging**
```c
void stage_boot_image(int slot) {
    // 1. Map transfer pages
    // 2. Copy image to physical memory
    // 3. Set up page tables
    // 4. Handle device page mapping
}
```

3. **Drive Operations**
```c
void read_sector(int sector, char *buf, int drive) {
    // 1. Check drive presence
    // 2. Handle CF vs IDE
    // 3. Calculate CHS if needed
    // 4. Perform transfer
}
```

## Error Handling

1. **Hardware Errors**
- IDE status checking
- Timeout monitoring
- Error recovery procedures
- Diagnostic reporting

2. **Data Validation**
- Checksum verification
- Address range checking
- Device presence validation
- Command parameter validation

## System Requirements

1. **Hardware**
- Magic-1 CPU
- Dual UART ports
- IDE/CF interface
- Real-time clock
- Front panel switches

2. **Memory**
- ROM for initial boot
- SRAM for execution
- Device memory space

3. **Storage**
- IDE drive or CF card
- Formatted with boot sectors
- Image table structure

This analysis provides the core information needed to implement a compatible bootloader. The code is well-structured with clear separation of hardware abstraction, boot management, and user interface components.

# Magic-1 Bootloader Technical Analysis - Part 1: Core Architecture

## 1. System Architecture Overview

### 1.1 Memory Layout
- **Physical Address Space**: 22-bit (4MB)
- **Page Size**: 2KB fixed
- **Memory Map**:
```
0x00000-0x1FFFF: SRAM (128KB)
0x20000-0x2FFFF: ROM Copy Area
0xFFA00-0xFFFF0: Device Space
```

### 1.2 Hardware Interface Specifications

#### UART Controllers
```c
#define UART0_BASE 0xFFF0  // Console
#define UART1_BASE 0xFFE0  // Auxiliary
```

**Register Map**:
```c
typedef struct {
    uint8_t DATA;      // 0x0: Data I/O
    uint8_t IER;       // 0x1: Interrupt Enable
    union {
        uint8_t IIR;   // 0x2: Interrupt ID (Read)
        uint8_t FCR;   // 0x2: FIFO Control (Write)
    };
    uint8_t LCR;       // 0x3: Line Control
    uint8_t MCR;       // 0x4: Modem Control
    uint8_t LSR;       // 0x5: Line Status
    uint8_t MSR;       // 0x6: Modem Status
    uint8_t SCRATCH;   // 0x7: Scratch Register
} UART_Registers;
```

### 1.3 Boot Process State Machine

```mermaid
stateDiagram-v2
    [*] --> PowerOn
    PowerOn --> InitHardware
    InitHardware --> LoadPageTable
    LoadPageTable --> CopyROM
    CopyROM --> CommandLoop
    CommandLoop --> BootImage
    BootImage --> [*]
```

### 1.4 Core Data Structures

#### Page Table Entry Format
```c
typedef struct {
    unsigned int present    : 1;    // 0x8000
    unsigned int writeable  : 1;    // 0x4000
    unsigned int sram      : 1;    // 0x2000
    unsigned int wait      : 1;    // 0x1000
    unsigned int address   : 12;   // Physical page number
} PageTableEntry;
```

#### Boot Image Table
```c
typedef struct {
    char name[PNAME_SIZE];
    uint8_t split;         // Code/Data split flag
    uint16_t entry_point;
    uint32_t load_addr;
    uint32_t size;
    uint8_t loaded;
    uint8_t default_boot;
} BootImage;

#define NUM_IMAGES 8
typedef BootImage ImageTable[NUM_IMAGES];
```

### 1.5 Key Implementation Features

1. **Paging System**:
```c
void paging_control(void) {
    /* Page Table Structure:
     * - 64 entries per process
     * - 32 code pages (0x0000-0xFFFF)
     * - 32 data pages (0x0000-0xFFFF)
     * - Last page reserved for devices
     */
    
    // Sample page table initialization
    for(int i = 0; i < 64; i++) {
        if(i < 32) {
            // Code pages
            write_code_pte(i, PAGE_PRESENT | PAGE_SRAM | 
                          (physical_page << 12));
        } else {
            // Data pages
            write_data_pte(i - 32, PAGE_PRESENT | PAGE_WRITEABLE | 
                          PAGE_SRAM | (physical_page << 12));
        }
    }
}
```

2. **Hardware Initialization Sequence**:
```c
void init_hardware(void) {
    // Post code for tracking boot progress
    to_post(0x01);
    
    // Configure UARTs
    init_uart(UART0_BASE, B38400);
    init_uart(UART1_BASE, B9600);
    
    // Reset and detect IDE/CF
    ide_reset();
    
    // Initialize RTC
    rtc_init();
    
    to_post(0x0A);  // Hardware init complete
}
```

This concludes Part 1 of the analysis, focusing on core architecture. 

# Magic-1 Bootloader Technical Analysis - Part 2: Boot Process and Image Management

## 1. Boot Process Implementation

### 1.1 Initial Boot Sequence

The bootloader initializes in stages defined in `bcrt0.s`:

````assembly
_start:
_interrupt_vector:
    sbr     over_ivec
    defw    unhandled_exception   ; IRQ5 (RTC) 
    defw    unhandled_exception   ; IRQ4 (unassigned)
    defw    unhandled_exception   ; IRQ3 (UART0)
    defw    unhandled_exception   ; IRQ2 (UART1)
    defw    unhandled_exception   ; IRQ1 (IDE)
    defw    unhandled_exception   ; IRQ0 (unassigned)
````

### 1.2 Memory Management System

The page table management is implemented through these key functions:

````c
typedef struct page_table_entry {
    uint16_t flags;
    uint32_t physical_addr;
} pte_t;

void write_page_table_entry(uint8_t pid, uint8_t page_num, pte_t *entry) {
    uint32_t pte_addr = (pid << 7) | (page_num & 0x3F);
    uint16_t *pt_base = (uint16_t *)0x10000;  // Page table base
    
    pt_base[pte_addr] = entry->flags | 
                        ((entry->physical_addr >> 11) & 0x0FFF);
}

void map_device_page(uint8_t pid) {
    pte_t device_pte = {
        .flags = PAGE_PRESENT | PAGE_DEVICE | PAGE_WAIT,
        .physical_addr = 0xFF000
    };
    write_page_table_entry(pid, 63, &device_pte);
}
````

### 1.3 Boot Image Structure

Boot images are managed using a standardized format:

````c
#define IMAGE_HEADER_MAGIC 0x4D31  // "M1"

typedef struct {
    uint16_t magic;          // Magic number for validation
    uint16_t entry_point;    // Code entry point
    uint32_t code_size;      // Size of code segment
    uint32_t data_size;      // Size of data segment
    uint8_t  split;          // Split code/data flag
    uint8_t  reserved[7];    // Padding for alignment
    char     name[16];       // Image name
    uint16_t checksum;       // Header checksum
} boot_image_header_t;
````

### 1.4 Storage Interface

The IDE/CF interface implementation:

````c
#define IDE_BASE        0xFFB0
#define IDE_DATA        (IDE_BASE + 0)
#define IDE_ERROR      (IDE_BASE + 1)
#define IDE_SECCOUNT   (IDE_BASE + 2)
#define IDE_SECNUM     (IDE_BASE + 3)
#define IDE_CYLLOW     (IDE_BASE + 4)
#define IDE_CYLHIGH    (IDE_BASE + 5)
#define IDE_DRVHEAD    (IDE_BASE + 6)
#define IDE_STATUS     (IDE_BASE + 7)

int read_sector(uint32_t lba, uint8_t *buffer) {
    // Select drive and wait for ready
    outb(IDE_DRVHEAD, 0xE0 | ((lba >> 24) & 0x0F));
    while(!(inb(IDE_STATUS) & 0x40));  // Wait for DRDY
    
    // Set up LBA registers
    outb(IDE_SECCOUNT, 1);
    outb(IDE_SECNUM, lba & 0xFF);
    outb(IDE_CYLLOW, (lba >> 8) & 0xFF);
    outb(IDE_CYLHIGH, (lba >> 16) & 0xFF);
    
    // Issue READ command
    outb(IDE_STATUS, 0x20);
    
    // Wait for DRQ and transfer data
    while(!(inb(IDE_STATUS) & 0x08));
    for(int i = 0; i < 512; i++) {
        buffer[i] = inb(IDE_DATA);
    }
    
    return (inb(IDE_STATUS) & 0x01) ? -1 : 0;  // Check for error
}
````

# Magic-1 Bootloader Technical Analysis - Part 3: Command Interface

## Command Processor Implementation

### Main Command Loop Structure

The bootloader implements a command processor that handles user input and executes corresponding functions:

````c
typedef struct command {
    char key;                      // Single character command
    void (*handler)(void);         // Command handler function
    const char *description;       // Help text
    uint8_t requires_password;     // Security flag
} command_t;

static const command_t commands[] = {
    {'S', handle_set_drive,      "Set active drive", 0},
    {'P', handle_show_images,    "Show image table", 0},
    {'L', handle_load_image,     "Load boot image", 1},
    {'B', handle_boot_image,     "Boot an image", 0},
    {'D', handle_delete_image,   "Delete image", 1},
    {0, NULL, NULL, 0}  // Terminator
};

void command_loop(void) {
    char cmd;
    while(1) {
        print_prompt();
        cmd = get_char(CONSOLE);
        
        for(const command_t *cp = commands; cp->key; cp++) {
            if(toupper(cmd) == cp->key) {
                if(cp->requires_password && !verify_password()) {
                    printf("Access denied\n");
                    break;
                }
                cp->handler();
                break;
            }
        }
    }
}
````

### UART Communication Layer

The bootloader uses a robust UART communication layer for user interaction:

````c
typedef struct uart_interface {
    volatile uint8_t *base;
    uint16_t tx_head;
    uint16_t tx_tail;
    uint16_t rx_head;
    uint16_t rx_tail;
    uint8_t tx_buffer[256];
    uint8_t rx_buffer[256];
} uart_t;

static uart_t r_uart0 = { .base = (uint8_t*)UART0_BASE };
static uart_t r_uart1 = { .base = (uint8_t*)UART1_BASE };

int uart_putchar(uart_t *uart, char c) {
    while(!(uart->base[UART_LSR] & UART_XMIT_READY)) {
        // Wait for transmitter
    }
    uart->base[UART_DATA] = c;
    return 0;
}

int uart_getchar(uart_t *uart) {
    while(!(uart->base[UART_LSR] & UART_DATA_READY)) {
        // Wait for receiver
    }
    return uart->base[UART_DATA];
}
````

### Image Loading Implementation

The Intel HEX file parser for loading boot images:

````c
#define MAX_RECORD_SIZE 32

typedef struct {
    uint8_t  length;
    uint16_t address;
    uint8_t  type;
    uint8_t  data[MAX_RECORD_SIZE];
    uint8_t  checksum;
} hex_record_t;

int parse_hex_record(char *line, hex_record_t *record) {
    uint8_t computed_checksum = 0;
    
    if(line[0] != ':') return -1;
    
    // Parse record length
    record->length = hex_to_byte(line + 1);
    computed_checksum += record->length;
    
    // Parse address
    record->address = hex_to_word(line + 3);
    computed_checksum += (record->address >> 8) & 0xFF;
    computed_checksum += record->address & 0xFF;
    
    // Parse record type
    record->type = hex_to_byte(line + 7);
    computed_checksum += record->type;
    
    // Parse data bytes
    for(int i = 0; i < record->length; i++) {
        record->data[i] = hex_to_byte(line + 9 + (i * 2));
        computed_checksum += record->data[i];
    }
    
    // Verify checksum
    record->checksum = hex_to_byte(line + 9 + (record->length * 2));
    computed_checksum = (uint8_t)(-(int8_t)computed_checksum);
    
    return (computed_checksum == record->checksum) ? 0 : -1;
}
````
# Magic-1 Bootloader Technical Analysis - Part 4: Security & Error Handling

## Security Implementation

### Password Protection System

The bootloader implements a secure password verification system for protected commands:

````c
#define PASSWORD_HASH_SIZE 32
#define SALT_SIZE 16

typedef struct {
    uint8_t hash[PASSWORD_HASH_SIZE];
    uint8_t salt[SALT_SIZE];
} password_store_t;

static password_store_t stored_password;

bool verify_password(void) {
    char password[64];
    uint8_t computed_hash[PASSWORD_HASH_SIZE];
    
    printf("Enter password: ");
    get_string(password, sizeof(password), ECHO_PASSWORD);
    
    compute_hash(password, stored_password.salt, computed_hash);
    return (memcmp(computed_hash, stored_password.hash, 
            PASSWORD_HASH_SIZE) == 0);
}
````

## Error Handling Framework

### Error Codes and Management

````c
typedef enum {
    ERR_NONE = 0,
    ERR_HARDWARE = -1,
    ERR_TIMEOUT = -2,
    ERR_CHECKSUM = -3,
    ERR_INVALID_IMAGE = -4,
    ERR_WRITE_PROTECTED = -5
} error_code_t;

typedef struct {
    error_code_t code;
    const char *message;
    uint8_t fatal;
} error_info_t;

static const error_info_t error_table[] = {
    {ERR_NONE, "Success", 0},
    {ERR_HARDWARE, "Hardware failure", 1},
    {ERR_TIMEOUT, "Operation timeout", 0},
    {ERR_CHECKSUM, "Checksum error", 0},
    {ERR_INVALID_IMAGE, "Invalid boot image", 0},
    {ERR_WRITE_PROTECTED, "Write protected", 0}
};
````

### Error Handler Implementation

````c
void handle_error(error_code_t code) {
    for(const error_info_t *ep = error_table; ep->message; ep++) {
        if(ep->code == code) {
            printf("Error: %s\n", ep->message);
            
            // Log error to diagnostic port
            diagnostic_log(ep->message, ep->code);
            
            if(ep->fatal) {
                printf("Fatal error - system halted\n");
                while(1) {
                    // System halt
                    asm volatile("halt");
                }
            }
            return;
        }
    }
}
````

### Hardware Watchdog

````c
#define WATCHDOG_BASE 0xFFC0
#define WATCHDOG_TIMEOUT 1000  // milliseconds

typedef struct {
    volatile uint16_t counter;
    volatile uint16_t control;
} watchdog_t;

static watchdog_t *const watchdog = (watchdog_t*)WATCHDOG_BASE;

void init_watchdog(void) {
    watchdog->control = 0x0001;  // Enable watchdog
    watchdog->counter = WATCHDOG_TIMEOUT;
}

void pet_watchdog(void) {
    watchdog->counter = WATCHDOG_TIMEOUT;
}

void watchdog_isr(void) {
    // Handle watchdog timeout
    handle_error(ERR_TIMEOUT);
}
````

### Diagnostic Output System

````c
#define MAX_LOG_ENTRIES 32

typedef struct {
    uint32_t timestamp;
    error_code_t code;
    char message[64];
} log_entry_t;

static struct {
    log_entry_t entries[MAX_LOG_ENTRIES];
    uint8_t head;
    uint8_t count;
} error_log;

void diagnostic_log(const char *message, error_code_t code) {
    log_entry_t *entry = &error_log.entries[error_log.head];
    
    entry->timestamp = get_rtc_time();
    entry->code = code;
    strncpy(entry->message, message, sizeof(entry->message) - 1);
    
    error_log.head = (error_log.head + 1) % MAX_LOG_ENTRIES;
    if(error_log.count < MAX_LOG_ENTRIES) {
        error_log.count++;
    }
}
````
# Magic-1 Bootloader Technical Analysis - Part 5: Boot Image Loading and Execution

## Boot Image Loading System

### Boot Image Header Structure
````c
#pragma pack(1)
typedef struct {
    uint16_t magic;           // Magic number 0x4D31 ("M1")
    uint16_t version;         // Format version
    uint32_t load_address;    // Load address for image
    uint32_t entry_point;     // Execution start address
    uint32_t code_size;       // Size of code segment
    uint32_t data_size;       // Size of data segment
    uint8_t  flags;          // Image flags
    char     name[16];       // Image name (null-terminated)
    uint32_t checksum;       // CRC32 of image
} BootImageHeader;
#pragma pack()
````

### Image Loading Process

#### 1. Image Validation
````c
static bool validate_boot_image(const BootImageHeader* header) {
    if (header->magic != MAGIC_SIGNATURE) {
        log_error("Invalid magic number in boot image");
        return false;
    }

    uint32_t computed_crc = crc32(0, (uint8_t*)header + sizeof(header->checksum), 
                                 sizeof(BootImageHeader) - sizeof(header->checksum));
    
    if (computed_crc != header->checksum) {
        log_error("Boot image checksum mismatch");
        return false;
    }

    // Validate memory boundaries
    if (header->load_address + header->code_size + header->data_size > MAX_MEMORY) {
        log_error("Image exceeds memory boundaries");
        return false;
    }

    return true;
}
````

#### 2. Memory Management for Image Loading
````c
typedef struct {
    uint32_t start_addr;
    uint32_t size;
    bool is_code;
} MemoryRegion;

static bool allocate_image_memory(const BootImageHeader* header, 
                                MemoryRegion* code_region,
                                MemoryRegion* data_region) {
    // Allocate code segment
    code_region->start_addr = header->load_address;
    code_region->size = header->code_size;
    code_region->is_code = true;

    // Set up page tables for code region
    for (uint32_t addr = code_region->start_addr; 
         addr < code_region->start_addr + code_region->size;
         addr += PAGE_SIZE) {
        
        if (!map_page(addr, PAGE_PRESENT | PAGE_EXECUTE)) {
            return false;
        }
    }

    // Similar setup for data region
    data_region->start_addr = code_region->start_addr + code_region->size;
    data_region->size = header->data_size;
    data_region->is_code = false;

    return true;
}
````

#### 3. Image Transfer and Relocation
````c
typedef struct {
    uint32_t offset;
    uint32_t type;
    uint32_t addend;
} RelocationEntry;

static bool relocate_image(uint8_t* image_base, 
                         const RelocationEntry* relocations,
                         size_t reloc_count) {
    for (size_t i = 0; i < reloc_count; i++) {
        uint32_t* target = (uint32_t*)(image_base + relocations[i].offset);
        
        switch (relocations[i].type) {
            case RELOC_ABSOLUTE:
                *target = relocations[i].addend + (uint32_t)image_base;
                break;
            case RELOC_RELATIVE:
                *target = relocations[i].addend + 
                         (*target - (uint32_t)image_base);
                break;
            default:
                log_error("Unknown relocation type");
                return false;
        }
    }
    return true;
}
````

#### 4. Boot Image Execution
````c
void execute_boot_image(const BootImageHeader* header) {
    typedef void (*entry_point_t)(void);
    entry_point_t entry = (entry_point_t)header->entry_point;

    // Disable interrupts
    asm volatile("cli");

    // Switch to image's page table
    switch_page_table(header->page_table);

    // Jump to entry point
    entry();

    // Should never return
    log_error("Boot image returned to loader");
    while(1) { }
}
````

# Magic-1 Bootloader Technical Analysis - Part 6: System Initialization and Hardware Setup

## Initial System Setup Process

### 1. Hardware Initialization Sequence

The system initialization is handled by a modular set of functions starting with the primary boot sequence:

````assembly
    .section .text
    .global _start
    
_start:
    # Initialize stack pointer
    li      sp, 0x8000
    
    # Clear BSS section
    la      a0, __bss_start
    la      a1, __bss_end
    call    clear_bss
    
    # Jump to C initialization
    j       main_init
````

### 2. Core Hardware Setup

#### Memory Controller Configuration
````c
struct MemoryTiming {
    uint8_t refresh_rate;
    uint8_t cas_latency;
    uint8_t ras_timing;
    uint8_t wait_states;
};

static void init_memory_controller(void) {
    volatile uint16_t* const MEM_CTRL = (uint16_t*)0xFF00;
    
    const struct MemoryTiming timing = {
        .refresh_rate = 15,  // 15ms refresh
        .cas_latency = 2,    // CAS Latency 2
        .ras_timing = 3,     // RAS timing
        .wait_states = 1     // 1 wait state
    };
    
    *MEM_CTRL = (timing.refresh_rate << 12) |
                (timing.cas_latency << 8) |
                (timing.ras_timing << 4) |
                timing.wait_states;
}
````

### 3. Device Initialization

#### UART Configuration
````c
typedef struct {
    uint16_t base_addr;
    uint16_t baud_rate;
    uint8_t data_bits;
    uint8_t stop_bits;
    uint8_t parity;
} UartConfig;

static void configure_uart(const UartConfig* config) {
    // Set divisor latch
    uint16_t divisor = UART_CLOCK / (16 * config->baud_rate);
    outb(config->base_addr + LCR, 0x80);  // Enable DLAB
    outb(config->base_addr + DLL, divisor & 0xFF);
    outb(config->base_addr + DLH, (divisor >> 8) & 0xFF);
    
    // Configure line settings
    uint8_t lcr = ((config->data_bits - 5) & 0x3) |
                  ((config->stop_bits - 1) << 2) |
                  (config->parity << 3);
    outb(config->base_addr + LCR, lcr);
    
    // Enable FIFOs
    outb(config->base_addr + FCR, 0x07);
}
````

### 4. Interrupt Vector Setup

````c
#define NUM_VECTORS 16

typedef struct {
    uint32_t vector_addr;
    void (*handler)(void);
    uint8_t priority;
} InterruptVector;

static void setup_interrupt_vectors(void) {
    static const InterruptVector vectors[] = {
        { 0x00, nmi_handler,      0 },
        { 0x04, uart0_handler,    2 },
        { 0x08, uart1_handler,    2 },
        { 0x0C, timer_handler,    1 },
        { 0x10, ide_handler,      3 },
        { 0x14, rtc_handler,      4 }
    };
    
    for (int i = 0; i < sizeof(vectors)/sizeof(vectors[0]); i++) {
        // Write vector address and handler
        *(uint32_t*)vectors[i].vector_addr = (uint32_t)vectors[i].handler;
        
        // Set interrupt priority
        set_interrupt_priority(i, vectors[i].priority);
    }
}
````

### 5. System Clock Configuration

````c
#define CLOCK_BASE 0xFF20
#define PLL_CTRL  (CLOCK_BASE + 0)
#define CLK_DIV   (CLOCK_BASE + 2)

struct ClockConfig {
    uint8_t pll_mult;     // PLL multiplier (2-16)
    uint8_t pll_div;      // PLL divider (1-8)
    uint8_t sys_div;      // System clock divider
    uint8_t periph_div;   // Peripheral clock divider
};

static void configure_system_clocks(const struct ClockConfig* config) {
    // Configure PLL
    uint16_t pll_ctrl = (config->pll_mult << 8) | config->pll_div;
    outw(PLL_CTRL, pll_ctrl);
    
    // Wait for PLL lock
    while (!(inw(PLL_CTRL) & 0x8000)) {
        continue;
    }
    
    // Set clock dividers
    uint16_t div_ctrl = (config->sys_div << 8) | config->periph_div;
    outw(CLK_DIV, div_ctrl);
}
````

# Magic-1 Bootloader Technical Analysis - Part 7: IDE/CF Storage Management

## IDE/CF Controller Implementation

### Base Configuration Structure
```c
#define IDE_BASE       0xFFB0
#define IDE_DATA       (IDE_BASE + 0)
#define IDE_ERROR      (IDE_BASE + 1)
#define IDE_FEATURES   (IDE_BASE + 1)
#define IDE_SECCOUNT   (IDE_BASE + 2)
#define IDE_SECTOR     (IDE_BASE + 3)
#define IDE_CYLLOW     (IDE_BASE + 4)
#define IDE_CYLHIGH    (IDE_BASE + 5)
#define IDE_DRVHEAD    (IDE_BASE + 6)
#define IDE_STATUS     (IDE_BASE + 7)
#define IDE_COMMAND    (IDE_BASE + 7)

typedef struct {
    uint8_t  present;       // Device presence flag
    uint8_t  is_cf;        // CompactFlash flag
    uint16_t cylinders;    // Number of cylinders
    uint8_t  heads;        // Number of heads
    uint8_t  sectors;      // Sectors per track
    uint32_t capacity;     // Total capacity in sectors
} ide_device_t;
```

### Device Detection and Initialization
```c
static ide_device_t devices[2] = {0}; // Master and Slave

static int identify_device(uint8_t device) {
    uint16_t buffer[256];
    uint8_t status, cl, ch;
    
    // Select device
    outb(IDE_DRVHEAD, device ? 0xB0 : 0xA0);
    delay_ms(1);
    
    // Check for CompactFlash signature
    cl = inb(IDE_CYLLOW);
    ch = inb(IDE_CYLHIGH);
    
    if (cl == 0x14 && ch == 0xEB) {
        devices[device].is_cf = 1;
    }
    
    // Issue IDENTIFY command
    outb(IDE_COMMAND, 0xEC);
    status = inb(IDE_STATUS);
    
    if (status == 0) {
        return -1; // Device not present
    }
    
    // Wait for data ready
    while (((status = inb(IDE_STATUS)) & 0x80) != 0);
    
    // Read identification space
    for (int i = 0; i < 256; i++) {
        buffer[i] = inw(IDE_DATA);
    }
    
    // Parse identification data
    devices[device].present = 1;
    devices[device].cylinders = buffer[1];
    devices[device].heads = buffer[3];
    devices[device].sectors = buffer[6];
    devices[device].capacity = buffer[60] | (buffer[61] << 16);
    
    return 0;
}
```

### Sector Read/Write Implementation
```c
#define SECTOR_SIZE 512

typedef enum {
    TRANSFER_READ,
    TRANSFER_WRITE
} transfer_mode_t;

static int transfer_sectors(uint8_t device, uint32_t lba, 
                          uint8_t count, void* buffer,
                          transfer_mode_t mode) {
    uint8_t cmd = (mode == TRANSFER_READ) ? 0x20 : 0x30;
    
    // Select device and write parameters
    outb(IDE_DRVHEAD, (device ? 0xF0 : 0xE0) | ((lba >> 24) & 0x0F));
    outb(IDE_SECCOUNT, count);
    outb(IDE_SECTOR, lba & 0xFF);
    outb(IDE_CYLLOW, (lba >> 8) & 0xFF);
    outb(IDE_CYLHIGH, (lba >> 16) & 0xFF);
    
    // Issue command
    outb(IDE_COMMAND, cmd);
    
    for (int i = 0; i < count; i++) {
        // Wait for DRQ
        while ((inb(IDE_STATUS) & 0x08) == 0) {
            if (inb(IDE_STATUS) & 0x01) {
                return -1; // Error
            }
        }
        
        // Transfer data
        if (mode == TRANSFER_READ) {
            for (int j = 0; j < SECTOR_SIZE/2; j++) {
                ((uint16_t*)buffer)[j] = inw(IDE_DATA);
            }
        } else {
            for (int j = 0; j < SECTOR_SIZE/2; j++) {
                outw(IDE_DATA, ((uint16_t*)buffer)[j]);
            }
        }
        
        buffer = (uint8_t*)buffer + SECTOR_SIZE;
    }
    
    return 0;
}
```
# Magic-1 Bootloader Technical Analysis - Part 8: Memory Management System

## Memory Management Unit Implementation

### Page Table Structure
The Magic-1 uses a two-level page table system with separate code and data spaces.

````c
#define PAGE_SIZE           2048    // 2KB pages
#define PAGE_TABLE_ENTRIES  64      // 32 code + 32 data pages
#define PAGE_PRESENT       0x8000
#define PAGE_WRITEABLE    0x4000
#define PAGE_SRAM         0x2000
#define PAGE_WAIT         0x1000

typedef struct {
    uint16_t entries[PAGE_TABLE_ENTRIES];
} PageTable;

typedef struct {
    uint16_t ptb;          // Page Table Base
    PageTable *table;      // Pointer to page table
    uint8_t pid;          // Process ID (0-7)
} MMUContext;
````

### MMU Core Functions
Here's the core MMU implementation:

````c
static MMUContext current_context;

static uint32_t translate_address(uint16_t virtual_addr, bool is_code) {
    uint8_t page_index = (virtual_addr >> 11) & 0x1F;
    uint16_t offset = virtual_addr & 0x7FF;
    
    // Add 32 to page_index for data pages
    if (!is_code) {
        page_index += 32;
    }
    
    uint16_t pte = current_context.table->entries[page_index];
    
    if (!(pte & PAGE_PRESENT)) {
        handle_page_fault(virtual_addr);
        return 0xFFFFFFFF;
    }
    
    uint32_t physical_page = pte & 0x0FFF;
    return (physical_page << 11) | offset;
}

void mmu_switch_context(uint8_t pid) {
    current_context.pid = pid;
    current_context.ptb = pid << 7;  // PTB = PID * 128
    current_context.table = (PageTable*)(0x10000 + current_context.ptb);
    
    // Update hardware PTB register
    outw(MMU_PTB_REG, current_context.ptb);
}

int mmu_map_page(uint8_t page_num, uint32_t physical_addr, uint16_t flags) {
    if (page_num >= PAGE_TABLE_ENTRIES) {
        return -1;
    }
    
    uint16_t pte = (physical_addr >> 11) & 0x0FFF;
    pte |= flags & 0xF000;
    
    current_context.table->entries[page_num] = pte;
    return 0;
}
````

### Page Fault Handler

````c
void handle_page_fault(uint16_t fault_addr) {
    uint8_t fault_page = (fault_addr >> 11) & 0x3F;
    bool is_code = fault_page < 32;
    
    // Log the fault
    printf("Page fault: addr=0x%04X page=%d %s\n",
           fault_addr, fault_page, is_code ? "code" : "data");
           
    if (is_code) {
        // Handle code page fault
        load_code_page(fault_page);
    } else {
        // Handle data page fault
        allocate_data_page(fault_page - 32);
    }
}

static void load_code_page(uint8_t page_num) {
    // Allocate physical page
    uint32_t phys_addr = allocate_physical_page();
    
    // Load page contents from boot image
    load_page_from_image(page_num, (void*)phys_addr);
    
    // Map the page
    mmu_map_page(page_num, phys_addr, 
                 PAGE_PRESENT | PAGE_SRAM);
}
````
# Magic-1 Bootloader Technical Analysis - Part 9: Boot Image Format and Loading

## Boot Image Format Specification

### Header Structure
The boot image begins with a header that defines the image characteristics and loading requirements:

````c
#pragma pack(push, 1)
typedef struct {
    uint16_t magic;           /* 'M1' (0x4D31) */
    uint8_t  version;        /* Format version (current: 1) */
    uint8_t  flags;          /* Image flags */
    uint32_t load_address;   /* Base load address */
    uint32_t entry_point;    /* Execution entry point */
    uint32_t code_size;      /* Size of code segment */
    uint32_t data_size;      /* Size of data segment */
    uint32_t bss_size;       /* Size of BSS segment */
    char     name[16];       /* Image name (null-terminated) */
    uint32_t checksum;       /* CRC-32 of image content */
} BootImageHeader;
#pragma pack(pop)
````

### Image Loader Implementation

Here's the core image loading functionality:

````c
#include "boot_image.h"
#include "mmu.h"
#include "crc32.h"

#define MAX_IMAGE_SIZE (512 * 1024)  /* 512KB maximum image size */

static uint8_t image_buffer[MAX_IMAGE_SIZE];

int load_boot_image(const char* image_name) {
    BootImageHeader* header = (BootImageHeader*)image_buffer;
    int status;
    
    /* Read image from storage */
    status = read_image_from_storage(image_name, image_buffer, MAX_IMAGE_SIZE);
    if (status < 0) {
        return status;
    }
    
    /* Validate header */
    if (header->magic != 0x4D31) {
        return -1;  /* Invalid magic number */
    }
    
    /* Verify checksum */
    uint32_t computed_crc = crc32(0, 
        image_buffer + sizeof(BootImageHeader), 
        header->code_size + header->data_size);
        
    if (computed_crc != header->checksum) {
        return -2;  /* Checksum mismatch */
    }
    
    /* Map memory regions */
    status = map_image_memory(header);
    if (status < 0) {
        return status;
    }
    
    /* Copy segments to memory */
    copy_segments(header);
    
    return 0;
}
````

### Memory Mapping Handler

````c
static int map_image_memory(const BootImageHeader* header) {
    uint32_t code_pages = (header->code_size + PAGE_SIZE - 1) / PAGE_SIZE;
    uint32_t data_pages = (header->data_size + PAGE_SIZE - 1) / PAGE_SIZE;
    uint32_t bss_pages = (header->bss_size + PAGE_SIZE - 1) / PAGE_SIZE;
    
    /* Map code pages */
    for (uint32_t i = 0; i < code_pages; i++) {
        uint32_t phys_addr = allocate_physical_page();
        if (phys_addr == 0xFFFFFFFF) {
            return -1;  /* Out of memory */
        }
        
        mmu_map_page(i, phys_addr, 
            PAGE_PRESENT | PAGE_SRAM | PAGE_WAIT);
    }
    
    /* Map data and BSS pages */
    for (uint32_t i = 0; i < data_pages + bss_pages; i++) {
        uint32_t phys_addr = allocate_physical_page();
        if (phys_addr == 0xFFFFFFFF) {
            return -1;
        }
        
        mmu_map_page(32 + i, phys_addr, 
            PAGE_PRESENT | PAGE_SRAM | PAGE_WRITEABLE | PAGE_WAIT);
    }
    
    return 0;
}
````

# Magic-1 Bootloader Technical Analysis - Part 10: Debugging and System Monitoring

## Debug Support Framework

### Debug Console Implementation

````c
#define DEBUG_UART_BASE 0xFFE0
#define DEBUG_BUFFER_SIZE 256

typedef struct {
    char buffer[DEBUG_BUFFER_SIZE];
    uint16_t head;
    uint16_t tail;
    uint8_t echo_enabled;
} DebugConsole;
````

### System Monitor Core

````c
#include "debug_console.h"

static const struct {
    const char* cmd;
    void (*handler)(int argc, char* argv[]);
    const char* help;
} debug_commands[] = {
    {"dump",    cmd_memory_dump,    "Display memory contents"},
    {"regs",    cmd_show_regs,     "Show CPU registers"},
    {"mmu",     cmd_show_mmu,      "Display MMU status"},
    {"trace",   cmd_set_trace,     "Set instruction trace"},
    {"break",   cmd_breakpoint,    "Set/clear breakpoint"},
    {"step",    cmd_single_step,   "Single step execution"},
    {NULL, NULL, NULL}
};

struct DebugState {
    uint32_t breakpoints[4];
    uint8_t bp_count;
    uint8_t trace_enabled;
    uint8_t single_step;
    uint16_t last_pc;
} debug_state;
````

### Memory and Register Display

````c
void cmd_memory_dump(int argc, char* argv[]) {
    uint32_t addr = parse_hex_arg(argv[1]);
    uint16_t count = (argc > 2) ? parse_hex_arg(argv[2]) : 16;
    
    for (uint16_t i = 0; i < count; i += 16) {
        printf("%04X: ", addr + i);
        
        // Display hex values
        for (int j = 0; j < 16; j++) {
            printf("%02X ", read_memory_byte(addr + i + j));
            if (j == 7) printf("- ");
        }
        
        // Display ASCII representation
        printf("  |");
        for (int j = 0; j < 16; j++) {
            uint8_t byte = read_memory_byte(addr + i + j);
            printf("%c", (byte >= 32 && byte <= 126) ? byte : '.');
        }
        printf("|\n");
    }
}
````

### Instruction Trace Implementation

````c
void trace_instruction(uint16_t pc, uint16_t opcode) {
    static char disasm_buffer[64];
    
    if (!debug_state.trace_enabled) {
        return;
    }
    
    // Disassemble instruction
    disassemble_instruction(pc, opcode, disasm_buffer);
    
    // Display registers alongside instruction
    printf("%04X: %-32s  A=%04X B=%04X C=%04X SP=%04X\n",
           pc, disasm_buffer,
           get_register(REG_A),
           get_register(REG_B),
           get_register(REG_C),
           get_register(REG_SP));
}
````

### Breakpoint Management

````c
int set_breakpoint(uint16_t addr) {
    if (debug_state.bp_count >= 4) {
        printf("Error: Maximum breakpoints reached\n");
        return -1;
    }
    
    // Save original instruction
    uint16_t original = read_memory_word(addr);
    
    // Insert breakpoint instruction (TRAP)
    write_memory_word(addr, 0xFFFF);
    
    // Store breakpoint info
    debug_state.breakpoints[debug_state.bp_count++] = 
        (addr << 16) | original;
        
    printf("Breakpoint set at %04X\n", addr);
    return 0;
}
````

The debug framework provides essential tools for development and troubleshooting of the Magic-1 bootloader. 

# Magic-1 Bootloader Technical Analysis - Part 11: Error Handling and Recovery

## Error Management System

### Error Code Definitions

````c
#define ERR_SUCCESS          0x00
#define ERR_HARDWARE        0x01
#define ERR_MEMORY          0x02
#define ERR_TIMEOUT         0x03
#define ERR_CHECKSUM        0x04
#define ERR_INVALID_IMAGE   0x05
#define ERR_IO              0x06
#define ERR_MMU             0x07
#define ERR_PROTECTION      0x08

typedef struct error_info {
    uint8_t code;
    const char* message;
    uint8_t severity;
    uint8_t recoverable;
} error_info_t;

static const error_info_t error_table[] = {
    {ERR_SUCCESS,      "Operation successful",        0, 1},
    {ERR_HARDWARE,     "Hardware failure",           3, 0},
    {ERR_MEMORY,       "Memory allocation failed",   2, 1},
    {ERR_TIMEOUT,      "Operation timeout",          1, 1},
    {ERR_CHECKSUM,     "Checksum verification failed", 2, 1},
    {ERR_INVALID_IMAGE,"Invalid boot image format",  2, 1},
    {ERR_IO,          "I/O error",                  2, 1},
    {ERR_MMU,         "MMU configuration error",    3, 0},
    {ERR_PROTECTION,  "Protection violation",       3, 0},
    {0, NULL, 0, 0}
};
````

### Error Handler Implementation

````c
#include "errors.h"

#define MAX_ERROR_STACK 16
#define ERROR_LOG_SIZE  32

typedef struct {
    uint32_t timestamp;
    uint8_t error_code;
    uint16_t pc;
    uint8_t context;
} error_record_t;

static struct {
    error_record_t log[ERROR_LOG_SIZE];
    uint8_t log_head;
    uint8_t log_count;
    uint8_t error_stack[MAX_ERROR_STACK];
    uint8_t stack_ptr;
} error_context;

void handle_error(uint8_t error_code) {
    const error_info_t *info = NULL;
    
    // Find error info
    for(const error_info_t *ep = error_table; ep->message; ep++) {
        if(ep->code == error_code) {
            info = ep;
            break;
        }
    }
    
    if(!info) {
        printf("Unknown error code: 0x%02X\n", error_code);
        return;
    }
    
    // Log the error
    error_record_t *record = &error_context.log[error_context.log_head];
    record->timestamp = get_system_time();
    record->error_code = error_code;
    record->pc = get_current_pc();
    record->context = get_current_context();
    
    error_context.log_head = (error_context.log_head + 1) % ERROR_LOG_SIZE;
    if(error_context.log_count < ERROR_LOG_SIZE)
        error_context.log_count++;
    
    // Push to error stack
    if(error_context.stack_ptr < MAX_ERROR_STACK)
        error_context.error_stack[error_context.stack_ptr++] = error_code;
    
    // Handle based on severity
    switch(info->severity) {
        case 3: // Fatal
            printf("FATAL ERROR: %s\n", info->message);
            system_halt();
            break;
        case 2: // Severe
            printf("ERROR: %s\n", info->message);
            if(!info->recoverable)
                system_restart();
            break;
        case 1: // Warning
            printf("Warning: %s\n", info->message);
            break;
        default:
            break;
    }
}
````

# Magic-1 Bootloader Technical Analysis - Part 12: System Configuration and Hardware Detection

## System Configuration Manager

### Configuration Structure
Creates a centralized system for managing hardware settings and boot parameters.

````c
#pragma once

#include <stdint.h>

typedef struct {
    struct {
        uint16_t base_memory;      // Base memory size in KB
        uint16_t extended_memory;   // Extended memory size in KB
        uint8_t  num_ide_drives;   // Number of IDE drives detected
        uint8_t  cf_card_present;  // CompactFlash card status
        uint8_t  uart_ports;       // Bitmap of available UART ports
    } hardware;
    
    struct {
        uint32_t load_address;     // Boot image load address
        uint8_t  auto_boot;        // Auto-boot flag
        uint8_t  boot_delay;       // Boot delay in seconds
        char     default_image[16];// Default boot image name
    } boot;
    
    struct {
        uint8_t  debug_level;      // Debug output level
        uint16_t console_baud;     // Console UART baud rate
        uint8_t  memory_wait;      // Memory wait states
        uint8_t  ide_mode;         // IDE interface mode
    } settings;
} SystemConfig;

extern SystemConfig system_config;
````

### Hardware Detection Implementation

````c
#include "system_config.h"

#define MEMORY_TEST_PATTERN 0x55AA
#define MAX_MEMORY_SIZE    0x20000  // 128KB

static int detect_memory_size(void) {
    uint16_t *mem_ptr = (uint16_t *)0;
    uint16_t size = 0;
    
    for(; size < MAX_MEMORY_SIZE; size += 1024) {
        mem_ptr[size/2] = MEMORY_TEST_PATTERN;
        if(mem_ptr[size/2] != MEMORY_TEST_PATTERN) {
            break;
        }
    }
    
    return size;
}

static void detect_uart_ports(void) {
    static const uint16_t uart_bases[] = {0xFFF0, 0xFFE0};
    uint8_t ports = 0;
    
    for(int i = 0; i < 2; i++) {
        // Write to scratch register
        outb(uart_bases[i] + 7, 0x55);
        if(inb(uart_bases[i] + 7) == 0x55) {
            ports |= (1 << i);
        }
    }
    
    system_config.hardware.uart_ports = ports;
}

int initialize_system_config(void) {
    // Clear configuration structure
    memset(&system_config, 0, sizeof(SystemConfig));
    
    // Detect memory size
    system_config.hardware.base_memory = detect_memory_size();
    
    // Detect UART ports
    detect_uart_ports();
    
    // Detect IDE/CF devices
    system_config.hardware.num_ide_drives = detect_ide_devices();
    system_config.hardware.cf_card_present = detect_cf_card();
    
    // Set default settings
    system_config.settings.console_baud = 9600;
    system_config.settings.debug_level = 1;
    system_config.settings.memory_wait = 1;
    
    return 0;
}
````

### Configuration Storage

````c
#define CONFIG_SECTOR_ADDR 0x1F000
#define CONFIG_MAGIC      0x4D31  // "M1"

typedef struct {
    uint16_t magic;
    uint16_t version;
    uint16_t checksum;
    SystemConfig config;
} ConfigBlock;

int save_system_config(void) {
    ConfigBlock block;
    
    block.magic = CONFIG_MAGIC;
    block.version = 1;
    memcpy(&block.config, &system_config, sizeof(SystemConfig));
    
    // Calculate checksum
    block.checksum = calculate_checksum(&block.config, sizeof(SystemConfig));
    
    // Write to storage
    return write_sector(CONFIG_SECTOR_ADDR, &block, sizeof(ConfigBlock));
}

int load_system_config(void) {
    ConfigBlock block;
    
    if(read_sector(CONFIG_SECTOR_ADDR, &block, sizeof(ConfigBlock)) != 0) {
        return -1;
    }
    
    if(block.magic != CONFIG_MAGIC || 
       block.checksum != calculate_checksum(&block.config, sizeof(SystemConfig))) {
        return -1;
    }
    
    memcpy(&system_config, &block.config, sizeof(SystemConfig));
    return 0;
}
````

# Magic-1 Bootloader Technical Analysis - Part 13: Device Driver Framework

## Core Driver Architecture

### Driver Registration System
Implements a modular driver system for hardware devices.

````c
#pragma once

typedef enum {
    DEVICE_UART,
    DEVICE_IDE,
    DEVICE_RTC,
    DEVICE_CF,
    DEVICE_MAX
} device_type_t;

typedef struct device_ops {
    int  (*init)(void *config);
    int  (*read)(void *buf, size_t count);
    int  (*write)(const void *buf, size_t count);
    int  (*ioctl)(int cmd, void *arg);
    void (*shutdown)(void);
} device_ops_t;

typedef struct device_driver {
    const char *name;
    device_type_t type;
    device_ops_t ops;
    void *private_data;
    uint8_t initialized;
} device_driver_t;
````

### Driver Manager Implementation

````c
#include "driver_core.h"

#define MAX_DRIVERS 8

static struct {
    device_driver_t *drivers[MAX_DRIVERS];
    uint8_t driver_count;
} driver_manager;

int register_driver(device_driver_t *driver) {
    if (driver_manager.driver_count >= MAX_DRIVERS) {
        return -1;
    }
    
    driver_manager.drivers[driver_manager.driver_count++] = driver;
    return 0;
}

device_driver_t *get_driver(device_type_t type) {
    for (int i = 0; i < driver_manager.driver_count; i++) {
        if (driver_manager.drivers[i]->type == type) {
            return driver_manager.drivers[i];
        }
    }
    return NULL;
}
````

### UART Driver Example

````c
#include "driver_core.h"

#define UART_RX_BUFFER_SIZE 256
#define UART_TX_BUFFER_SIZE 256

typedef struct {
    uint16_t base_addr;
    uint8_t rx_buffer[UART_RX_BUFFER_SIZE];
    uint8_t tx_buffer[UART_TX_BUFFER_SIZE];
    uint16_t rx_head, rx_tail;
    uint16_t tx_head, tx_tail;
} uart_private_t;

static int uart_init(void *config) {
    uart_private_t *priv = (uart_private_t *)config;
    
    // Initialize UART hardware
    outb(priv->base_addr + 3, 0x80);    // Enable DLAB
    outb(priv->base_addr + 0, 0x0C);    // Set baud rate divisor
    outb(priv->base_addr + 1, 0x00);
    outb(priv->base_addr + 3, 0x03);    // 8N1
    outb(priv->base_addr + 2, 0x07);    // Enable FIFOs
    
    return 0;
}

static device_driver_t uart_driver = {
    .name = "UART",
    .type = DEVICE_UART,
    .ops = {
        .init = uart_init,
        .read = uart_read,
        .write = uart_write,
        .ioctl = uart_ioctl,
        .shutdown = uart_shutdown
    }
};
````

This implements the core device driver framework for the Magic-1 bootloader. 

# Magic-1 Bootloader Technical Analysis - Part 14: Timer and Interrupt Management

## Timer and Interrupt System

### Interrupt Vector Table
The Magic-1 system uses a table-driven interrupt management system.

````c
#define NUM_INTERRUPTS    8
#define VECTOR_TABLE_BASE 0x0000

typedef struct {
    void (*handler)(void);
    uint8_t priority;
    uint8_t enabled;
    uint32_t count;
    const char* name;
} interrupt_vector_t;

static interrupt_vector_t interrupt_vectors[NUM_INTERRUPTS] = {
    { nmi_handler,     0, 1, 0, "NMI"     },
    { timer_handler,   1, 1, 0, "Timer"   },
    { uart0_handler,   2, 1, 0, "UART0"   },
    { uart1_handler,   2, 1, 0, "UART1"   },
    { ide_handler,     3, 1, 0, "IDE"     },
    { rtc_handler,     4, 1, 0, "RTC"     },
    { fault_handler,   0, 1, 0, "Fault"   },
    { trap_handler,    0, 1, 0, "Trap"    }
};
````

### Timer Implementation

````c
#define TIMER_BASE      0xFFD0
#define TIMER_COUNT     (TIMER_BASE + 0)
#define TIMER_CONTROL   (TIMER_BASE + 2)
#define TIMER_STATUS    (TIMER_BASE + 4)

#define TIMER_ENABLE    0x01
#define TIMER_INTERRUPT 0x02
#define TIMER_RELOAD    0x04

typedef struct {
    uint16_t reload_value;
    uint32_t tick_count;
    void (*callback)(void);
} timer_context_t;

static timer_context_t timer_ctx;

void init_timer(uint16_t reload_value, void (*callback)(void)) {
    timer_ctx.reload_value = reload_value;
    timer_ctx.callback = callback;
    timer_ctx.tick_count = 0;
    
    // Configure timer hardware
    outw(TIMER_COUNT, reload_value);
    outw(TIMER_CONTROL, TIMER_ENABLE | TIMER_INTERRUPT | TIMER_RELOAD);
}

void timer_handler(void) {
    timer_ctx.tick_count++;
    
    // Clear interrupt
    outb(TIMER_STATUS, 0);
    
    if (timer_ctx.callback) {
        timer_ctx.callback();
    }
}
````

### Interrupt Controller

````c
#define INT_CTRL_BASE   0xFFC0
#define INT_MASK        (INT_CTRL_BASE + 0)
#define INT_STATUS      (INT_CTRL_BASE + 2)
#define INT_ACK         (INT_CTRL_BASE + 4)

void enable_interrupt(uint8_t irq) {
    uint16_t mask = inw(INT_MASK);
    mask |= (1 << irq);
    outw(INT_MASK, mask);
}

void disable_interrupt(uint8_t irq) {
    uint16_t mask = inw(INT_MASK);
    mask &= ~(1 << irq);
    outw(INT_MASK, mask);
}

void acknowledge_interrupt(uint8_t irq) {
    outw(INT_ACK, 1 << irq);
}

// Main interrupt dispatcher
void interrupt_dispatch(void) {
    uint16_t status = inw(INT_STATUS);
    
    for (int i = 0; i < NUM_INTERRUPTS; i++) {
        if (status & (1 << i)) {
            if (interrupt_vectors[i].enabled && interrupt_vectors[i].handler) {
                interrupt_vectors[i].count++;
                interrupt_vectors[i].handler();
            }
            acknowledge_interrupt(i);
        }
    }
}
````

# Magic-1 Bootloader Technical Analysis - Part 15: Boot Process and Image Loading

## Primary Boot Sequence

### Boot State Machine
Implements the main boot sequence controller:

````c
typedef enum {
    BOOT_STATE_INIT,
    BOOT_STATE_HARDWARE_DETECT,
    BOOT_STATE_MEMORY_TEST,
    BOOT_STATE_LOAD_CONFIG,
    BOOT_STATE_MOUNT_STORAGE,
    BOOT_STATE_LOAD_IMAGE,
    BOOT_STATE_EXECUTE
} boot_state_t;

typedef struct {
    boot_state_t current_state;
    uint8_t retry_count;
    uint32_t start_time;
    char error_message[64];
} boot_context_t;
````

### Boot Sequence Implementation

````c
#include "boot_manager.h"
#include "hardware_detect.h"
#include "memory_test.h"
#include "storage.h"

static boot_context_t boot_ctx;

int execute_boot_sequence(void) {
    int status = 0;
    
    // Initialize boot context
    boot_ctx.current_state = BOOT_STATE_INIT;
    boot_ctx.retry_count = 0;
    boot_ctx.start_time = get_rtc_time();
    
    while (boot_ctx.current_state != BOOT_STATE_EXECUTE) {
        switch (boot_ctx.current_state) {
            case BOOT_STATE_INIT:
                status = initialize_core_hardware();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_HARDWARE_DETECT;
                }
                break;
                
            case BOOT_STATE_HARDWARE_DETECT:
                status = detect_hardware_configuration();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_MEMORY_TEST;
                }
                break;
                
            case BOOT_STATE_MEMORY_TEST:
                status = perform_memory_test();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_LOAD_CONFIG;
                }
                break;
                
            case BOOT_STATE_LOAD_CONFIG:
                status = load_system_configuration();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_MOUNT_STORAGE;
                }
                break;
                
            case BOOT_STATE_MOUNT_STORAGE:
                status = mount_boot_storage();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_LOAD_IMAGE;
                }
                break;
                
            case BOOT_STATE_LOAD_IMAGE:
                status = load_boot_image();
                if (status == 0) {
                    boot_ctx.current_state = BOOT_STATE_EXECUTE;
                }
                break;
                
            default:
                sprintf(boot_ctx.error_message, "Invalid boot state: %d", 
                        boot_ctx.current_state);
                return -1;
        }
        
        if (status != 0) {
            handle_boot_error(status);
            if (++boot_ctx.retry_count >= MAX_BOOT_RETRIES) {
                return -1;
            }
        }
    }
    
    return 0;
}
````

# Magic-1 Bootloader Technical Analysis - Part 16: Storage System Implementation

## Storage Subsystem Architecture

### Core Storage Interface

The storage system provides a unified interface for different storage devices:

````c
#define SECTOR_SIZE     512
#define MAX_DEVICES     4
#define MAX_PARTITIONS  16

typedef enum {
    STORAGE_IDE,
    STORAGE_CF,
    STORAGE_ROM
} storage_type_t;

typedef struct {
    uint32_t start_sector;
    uint32_t num_sectors;
    uint8_t  type;
    uint8_t  bootable;
} partition_entry_t;

typedef struct storage_device {
    storage_type_t type;
    uint8_t  id;
    uint32_t sector_count;
    uint16_t sector_size;
    
    // Device operations
    int (*read_sector)(struct storage_device *dev, uint32_t sector, void *buffer);
    int (*write_sector)(struct storage_device *dev, uint32_t sector, const void *buffer);
    int (*ioctl)(struct storage_device *dev, int cmd, void *arg);
    
    // Partition table
    partition_entry_t partitions[MAX_PARTITIONS];
    uint8_t partition_count;
    
    // Device-specific data
    void *private_data;
} storage_device_t;
````

### Storage Manager Implementation

````c
#include "storage.h"

static struct {
    storage_device_t *devices[MAX_DEVICES];
    uint8_t device_count;
    storage_device_t *boot_device;
} storage_manager;

int register_storage_device(storage_device_t *device) {
    if (storage_manager.device_count >= MAX_DEVICES) {
        return -1;
    }
    
    // Initialize device
    if (scan_partitions(device) != 0) {
        return -2;
    }
    
    storage_manager.devices[storage_manager.device_count++] = device;
    
    // Set as boot device if bootable partition found
    for (int i = 0; i < device->partition_count; i++) {
        if (device->partitions[i].bootable) {
            storage_manager.boot_device = device;
            break;
        }
    }
    
    return 0;
}

int read_storage_sectors(storage_device_t *dev, 
                        uint32_t start_sector,
                        uint32_t count,
                        void *buffer) {
    if (!dev || !dev->read_sector) {
        return -1;
    }
    
    uint8_t *buf = (uint8_t *)buffer;
    for (uint32_t i = 0; i < count; i++) {
        int status = dev->read_sector(dev, start_sector + i, 
                                    buf + (i * dev->sector_size));
        if (status != 0) {
            return status;
        }
    }
    
    return 0;
}
````

### Partition Table Scanner

````c
#define MBR_SIGNATURE   0xAA55
#define PARTITION_ENTRY_OFFSET 0x1BE

typedef struct {
    uint8_t  boot_flag;
    uint8_t  start_head;
    uint16_t start_sector_cyl;
    uint8_t  type;
    uint8_t  end_head;
    uint16_t end_sector_cyl;
    uint32_t start_sector;
    uint32_t num_sectors;
} __attribute__((packed)) mbr_partition_t;

int scan_partitions(storage_device_t *dev) {
    uint8_t mbr[SECTOR_SIZE];
    mbr_partition_t *part;
    
    // Read MBR
    if (dev->read_sector(dev, 0, mbr) != 0) {
        return -1;
    }
    
    // Verify MBR signature
    if (*(uint16_t *)&mbr[510] != MBR_SIGNATURE) {
        return -2;
    }
    
    // Parse partition entries
    dev->partition_count = 0;
    part = (mbr_partition_t *)&mbr[PARTITION_ENTRY_OFFSET];
    
    for (int i = 0; i < 4; i++, part++) {
        if (part->type == 0) {
            continue;
        }
        
        dev->partitions[dev->partition_count].start_sector = part->start_sector;
        dev->partitions[dev->partition_count].num_sectors = part->num_sectors;
        dev->partitions[dev->partition_count].type = part->type;
        dev->partitions[dev->partition_count].bootable = 
            (part->boot_flag == 0x80);
            
        dev->partition_count++;
    }
    
    return 0;
}
````

# Magic-1 Bootloader Technical Analysis - Part 17: Console Interface and Command Processing

## Console Command System
The console interface provides interactive control over the bootloader operations.

### Command Handler Structure

````c
typedef struct command_handler {
    const char* command;        // Command string
    const char* description;    // Help text
    uint8_t min_args;          // Minimum arguments required
    uint8_t max_args;          // Maximum arguments allowed
    int (*handler)(int argc, char* argv[]);  // Command function
    uint8_t requires_auth;     // Whether authentication is required
} command_handler_t;

#define MAX_COMMAND_LENGTH 32
#define MAX_ARGS 8
#define COMMAND_BUFFER_SIZE 256
````

### Command Processor Implementation

````c
static const command_handler_t command_table[] = {
    {
        .command = "boot",
        .description = "Boot specified image",
        .min_args = 1,
        .max_args = 2,
        .handler = cmd_boot_image,
        .requires_auth = 1
    },
    {
        .command = "list",
        .description = "List available boot images",
        .min_args = 0,
        .max_args = 0,
        .handler = cmd_list_images,
        .requires_auth = 0
    },
    {
        .command = "set",
        .description = "Set configuration parameter",
        .min_args = 2,
        .max_args = 2,
        .handler = cmd_set_config,
        .requires_auth = 1
    },
    {
        .command = "help",
        .description = "Show available commands",
        .min_args = 0,
        .max_args = 1,
        .handler = cmd_show_help,
        .requires_auth = 0
    },
    { NULL, NULL, 0, 0, NULL, 0 }  // Terminator
};

int process_command(const char* input) {
    char buffer[COMMAND_BUFFER_SIZE];
    char* argv[MAX_ARGS];
    int argc = 0;
    
    // Copy input to avoid modifying original
    strncpy(buffer, input, COMMAND_BUFFER_SIZE);
    buffer[COMMAND_BUFFER_SIZE - 1] = '\0';
    
    // Parse command line
    char* token = strtok(buffer, " \t");
    while (token && argc < MAX_ARGS) {
        argv[argc++] = token;
        token = strtok(NULL, " \t");
    }
    
    if (argc == 0) {
        return 0;  // Empty command
    }
    
    // Find command handler
    for (const command_handler_t* cmd = command_table; cmd->command; cmd++) {
        if (strcmp(argv[0], cmd->command) == 0) {
            // Check argument count
            if (argc - 1 < cmd->min_args || argc - 1 > cmd->max_args) {
                printf("Error: Invalid number of arguments\n");
                printf("Usage: %s %s\n", cmd->command, cmd->description);
                return -1;
            }
            
            // Check authentication if required
            if (cmd->requires_auth && !is_authenticated()) {
                printf("Error: Authentication required\n");
                return -1;
            }
            
            // Execute command
            return cmd->handler(argc, argv);
        }
    }
    
    printf("Error: Unknown command '%s'\n", argv[0]);
    return -1;
}
````

# Magic-1 Bootloader Technical Analysis - Part 18: Authentication and Security

## Authentication System

The security system implements basic password protection and access control for sensitive bootloader operations.

### Core Authentication Structures

````c
#define AUTH_TOKEN_LENGTH 32
#define MAX_PASSWORD_LENGTH 64
#define SALT_LENGTH 16

typedef struct {
    uint8_t token[AUTH_TOKEN_LENGTH];
    uint32_t creation_time;
    uint32_t expiry_time;
} auth_token_t;

typedef struct {
    uint8_t hash[AUTH_TOKEN_LENGTH];
    uint8_t salt[SALT_LENGTH];
    uint8_t attempts;
    uint32_t lockout_until;
} auth_config_t;
````

### Authentication Manager Implementation

````c
#include "auth.h"
#include "crypto/sha256.h"

#define MAX_LOGIN_ATTEMPTS 3
#define LOCKOUT_DURATION 300  // 5 minutes in seconds

static auth_config_t auth_config;
static auth_token_t current_token;
static uint8_t is_authenticated_flag = 0;

int authenticate(const char* password) {
    uint8_t hash[AUTH_TOKEN_LENGTH];
    uint32_t current_time = get_rtc_time();
    
    // Check lockout
    if (auth_config.lockout_until > current_time) {
        printf("Account is locked. Try again in %d seconds\n", 
               auth_config.lockout_until - current_time);
        return -1;
    }
    
    // Calculate password hash with salt
    sha256_context ctx;
    sha256_init(&ctx);
    sha256_update(&ctx, (uint8_t*)password, strlen(password));
    sha256_update(&ctx, auth_config.salt, SALT_LENGTH);
    sha256_final(&ctx, hash);
    
    // Verify hash
    if (memcmp(hash, auth_config.hash, AUTH_TOKEN_LENGTH) == 0) {
        // Success - generate new auth token
        generate_random_bytes(current_token.token, AUTH_TOKEN_LENGTH);
        current_token.creation_time = current_time;
        current_token.expiry_time = current_time + 3600;  // 1 hour validity
        
        auth_config.attempts = 0;
        is_authenticated_flag = 1;
        return 0;
    }
    
    // Failed attempt
    auth_config.attempts++;
    if (auth_config.attempts >= MAX_LOGIN_ATTEMPTS) {
        auth_config.lockout_until = current_time + LOCKOUT_DURATION;
        auth_config.attempts = 0;
    }
    
    return -1;
}
````

### Security Utilities

````c
#include "auth.h"

void generate_random_bytes(uint8_t* buffer, size_t length) {
    // Use hardware RTC as entropy source
    uint32_t rtc_value;
    uint8_t entropy[4];
    
    for (size_t i = 0; i < length; i++) {
        if (i % 4 == 0) {
            rtc_value = get_rtc_time();
            memcpy(entropy, &rtc_value, 4);
        }
        buffer[i] = entropy[i % 4] ^ (i * 0x5A);  // Simple mixing function
    }
}

int change_password(const char* old_password, const char* new_password) {
    if (!is_authenticated() || strlen(new_password) > MAX_PASSWORD_LENGTH) {
        return -1;
    }
    
    // Verify old password first
    if (authenticate(old_password) != 0) {
        return -1;
    }
    
    // Generate new salt
    generate_random_bytes(auth_config.salt, SALT_LENGTH);
    
    // Hash new password
    sha256_context ctx;
    sha256_init(&ctx);
    sha256_update(&ctx, (uint8_t*)new_password, strlen(new_password));
    sha256_update(&ctx, auth_config.salt, SALT_LENGTH);
    sha256_final(&ctx, auth_config.hash);
    
    // Save configuration
    save_auth_config();
    
    return 0;
}
````
