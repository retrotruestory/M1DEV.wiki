Based on the provided source code (particularly bloader.c), here's a detailed breakdown of the Magic-1 CF Card communication protocol:

# Magic-1 CF Card Interface Protocol

## 1. Hardware Interface
```c
// Base I/O Address and Registers
#define CF_BASE       0xFF98    // CF card base address
#define DATA_PORT     0         // Data register
#define ERROR_REG     1         // Error register
#define FEATURE_REG   1         // Feature register
#define NUM_SECTORS   2         // Number of sectors
#define LBA_0         3         // LBA bits 0-7
#define LBA_1         4         // LBA bits 8-15 
#define LBA_2         5         // LBA bits 16-23
#define LBA_3         6         // LBA bits 24-27 and mode
#define COMMAND_REG   7         // Command register
#define STATUS_REG    7         // Status register
```

## 2. Command Set
```c
// CF Card Commands
#define CMD_SET_FEATURE  0xEF   // Set feature command
#define CMD_RESET        0x04   // Reset device
#define CMD_DRIVE_ID     0xEC   // Identify device
#define CMD_READ         0x20   // Read sectors
#define CMD_WRITE        0x30   // Write sectors
```

## 3. Status Flags
```c
// Status Register Bits
#define BUSY_FLAG     0x80    // Card is busy
#define DRQ3_FLAG     0x08    // Data request
#define DRVRDY6_FLAG  0x40    // Drive ready
```

## 4. Initialization Sequence
```c
void cf_init(int drive, int mode) {
    // 1. Reset CF card
    cf_base[FEATURE_REG] = CMD_RESET;
    cf_wait();
    
    // 2. Set 8-bit mode
    cf_base[LBA_3] = mode;
    cf_base[FEATURE_REG] = FEATURE_8_BIT;
    cf_base[COMMAND_REG] = CMD_SET_FEATURE;
    cf_wait();
}
```

## 5. Data Transfer Operations

### Read Operation:
```c
void cf_read_sector(int sector, char* buf, int drive) {
    // 1. Setup LBA addressing
    cf_sector_setup(sector);
    
    // 2. Issue read command
    cf_cmd_ready();
    cf_base[COMMAND_REG] = CMD_READ;
    
    // 3. Read 512 bytes with byte swapping
    for (i = 0; i < 512; i += 2) {
        buf[i+1] = cf_base[DATA_PORT];
        buf[i] = cf_base[DATA_PORT];
    }
}
```

### Write Operation:
```c
void cf_write_sector(int sector, char* buf, int drive) {
    // 1. Setup LBA addressing
    cf_sector_setup(sector);
    
    // 2. Issue write command
    cf_cmd_ready();
    cf_base[COMMAND_REG] = CMD_WRITE;
    
    // 3. Write 512 bytes with byte swapping
    for (i = 0; i < 512; i += 2) {
        cf_base[DATA_PORT] = buf[i+1];
        cf_base[DATA_PORT] = buf[i];
    }
}
```

## 6. Status Checking
```c
// Wait for card ready
int cf_wait() {
    for (i = 0; i < 30000; i++) {
        if ((cf_base[STATUS_REG] & BUSY_FLAG) == 0) {
            return 0;
        }
    }
    return -1;  // Timeout
}

// Wait for data ready
int cf_data_ready() {
    for (i = 0; i < 30000; i++) {
        if (!(cf_base[STATUS_REG] & BUSY_FLAG) && 
            (cf_base[STATUS_REG] & DRQ3_FLAG)) {
            return 0;
        }
    }
    return -1;
}
```

## 7. Error Handling
```c
#define ERROR_FLAG 0x01

// Check for errors after operations
if (cf_base[ERROR_REG] & ERROR_FLAG) {
    // Handle error condition
    return -1;
}
```

This protocol implements:
- 8-bit data transfers
- LBA addressing mode
- Hardware handshaking
- Timeout detection
- Error checking
- Byte-swapping for endianness