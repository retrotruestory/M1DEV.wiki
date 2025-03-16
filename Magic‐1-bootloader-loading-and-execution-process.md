Based on the provided source files, here's how the Magic-1 bootloader loading and execution process works:

# Magic-1 Bootloader Process

## 1. Initial Boot Sequence

```assembly
_start:
    // Set initial CPU state
    ld.16   a,0x0000
    copy    msw,a          // Interrupts off, system mode

    // Setup kernel stack
    ld.16   a,stack_start  // stack_start = 0x8000  
    copy    sp,a

    // Initialize data pointer
    ld.16   a,dp_start    // dp_start = 0x0000
    copy    dp,a

    // Jump to C code
    call    _main
```

## 2. Memory Layout

```plaintext
0x0000-0x3FFF: Boot ROM (16KB)
0x4000-0x7FFF: Device SRAM (16KB)
0x8000-0xF7FF: Main Memory
0xF800-0xFFFF: Device Page

Stack starts at: 0x8000
```

## 3. Boot Stages

1. **ROM Stage**
```c
// Initialize basic hardware
init_rs232(CONSOLE, UART0_BASE);
init_rs232(AUX, UART1_BASE);
init_uart(CONSOLE, console_baud);
init_uart(AUX, aux_baud);
init_rtc();
```

2. **Drive Detection**
```c
void init_ide_info() {
    // Initialize IDE interfaces
    ide_reset();
    ide_init(IDE_MASTER, IDE_LBA);
    ide_init(IDE_SLAVE, IDE_LBA);
    
    // Initialize CF if present
    cf_init(CF_MASTER, CF_MODE);
}
```

3. **Address Space Setup**
```c
void setup_address_space() {
    // Create boot image address space
    create_boot_image_address_space(0, FALSE);
    
    // Enable paging
    paging_on();
}
```

## 4. Boot Image Loading

```c
void stage_boot_image(int slot) {
    // Copy boot image to physical memory
    pid = image_table[slot].pid;
    
    // Setup transfer pages
    #define PHYS0_XFER   0x8000
    #define IMAGE_XFER   0x9000
    
    // Copy memory pages
    set_pid(0);
    flags = PAGE_WRITEABLE | PAGE_PRESENT | PAGE_SRAM | PAGE_NO_WAIT;
    
    // Copy all pages except device page
    for (i=0; i<last_page; i++) {
        // Copy page by page
    }
}
```

## 5. Execution Transfer

```c
void do_boot0(int split, int pause) {
    // 1. Turn off paging
    msw &= 0xFF7F;
    
    // 2. Setup new page tables
    remap_supervisor_pt(split);
    
    // 3. Create save state
    push msw    // Paging on, ints off
    push sp     // Stack pointer
    push pc     // Start at 0x0000
    
    // 4. Transfer control
    reti        // Return to new image
}
```

The bootloader supports:
- Loading from IDE or CF card
- Intel HEX format loading
- Split code/data spaces
- Multiple boot images
- Default boot selection

# Magic-1 Bootloader Loading and Execution Process

## 1. Initial Hardware State

The Magic-1 bootloader initializes from ROM at power-on. Here's the key initialization sequence:

````assembly
_start:
    // Initialize CPU state
    ld.16   a,0x0000      
    copy    msw,a         // Disable interrupts, system mode
    
    // Setup initial stack
    ld.16   a,0x8000     // Stack starts at 0x8000
    copy    sp,a
    
    // Initialize data pointer
    ld.16   a,0x0000     
    copy    dp,a
````

## 2. Memory Layout

The bootloader operates with this memory map:

```plaintext
0x0000-0x3FFF: Boot ROM (16KB)
0x4000-0x7FFF: Device SRAM (16KB)
0x8000-0xF7FF: Main Memory
0xF800-0xFFFF: Device Page
```

## 3. Boot Process

The bootloader executes these key steps:

1. **Hardware Initialization**
````c
// Initialize core devices
init_uart(CONSOLE, UART0_BASE);    // Console UART
init_uart(AUX, UART1_BASE);        // Auxiliary UART
init_rtc();                        // Real-time clock
````

2. **Storage Detection**
````c
void init_storage() {
    // Check for IDE devices
    ide_reset();
    ide_init(IDE_MASTER, IDE_LBA);
    ide_init(IDE_SLAVE, IDE_LBA);
    
    // Check for CF card
    cf_init(CF_MASTER, CF_MODE);
}
````

3. **Boot Image Loading**
````c
// Boot image structure
typedef struct {
    int pid;              // Process ID
    char name[16];        // Image name
    unsigned int flags;   // Image flags
    unsigned int size;    // Image size in sectors
} boot_image_t;

// Load boot image from sector 2
void load_boot_image() {
    // Read image directory
    read_sector(2, buffer, active_drive);
    
    // Load selected image
    for (i = 0; i < image.size; i++) {
        read_sector(image.start + i, buffer, active_drive);
        copy_to_memory(buffer, target_addr + (i * 512));
    }
}
````

4. **Execution Transfer**
````c
void transfer_control() {
    // Disable paging
    msw &= ~PAGE_ENABLE;
    
    // Setup new page tables
    setup_page_tables();
    
    // Save state and transfer control
    __asm__ {
        push msw        // Save machine state
        push 0x0000     // Entry point
        reti           // Transfer control
    }
}
````

## 4. Boot Image Format

The boot image has this structure:
- Header with magic number and sizes
- Text segment (code)
- Data segment
- BSS segment information

The bootloader supports:
- Multiple boot images
- Split code/data spaces
- Automatic boot selection
- Manual image selection via console

All commands can be executed via VS Code's integrated terminal.