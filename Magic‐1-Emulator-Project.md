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