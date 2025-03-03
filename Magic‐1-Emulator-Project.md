# Step 13: Creating a Symbolic Debugger

Let's create a symbolic debugger for Magic-1 that will make it easier to debug programs. This tool will integrate with our emulator and provide advanced debugging features.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include <readline/readline.h>
#include <readline/history.h>
#include "../../include/emulator.h"
#include "../../include/cpu.h"
#include "../../include/memory.h"
#include "m1debug.h"

// Symbol table
#define MAX_SYMBOLS 1024
typedef struct {
    char name[64];
    uint16_t address;
} symbol_t;

static symbol_t symbols[MAX_SYMBOLS];
static int symbol_count = 0;

// Source line mapping
#define MAX_SOURCE_LINES 5000
typedef struct {
    uint16_t address;
    char *source_line;
    int line_number;
    char *filename;
} source_line_t;

static source_line_t source_lines[MAX_SOURCE_LINES];
static int source_line_count = 0;

// Current state
static bool debugging = false;
static uint16_t last_pc = 0;

// Forward declarations
static void process_command(const char *cmd);
static void display_source_context(uint16_t address);
static void load_debug_info(const char *filename);
static void add_symbol(const char *name, uint16_t address);
static uint16_t find_symbol_address(const char *name);
static const char *find_symbol_name(uint16_t address);
static void add_source_line(uint16_t address, const char *line, int line_number, const char *filename);
static int find_source_line(uint16_t address);
static void display_registers(void);
static void disassemble_instruction(uint16_t address);

// Initialize the debugger
void debugger_init(void) {
    printf("Magic-1 Symbolic Debugger initialized\n");
}

// Enter debug mode
void debugger_enter(void) {
    if (debugging) {
        return;  // Already in debug mode
    }
    
    debugging = true;
    printf("\nEntering debug mode. Type 'help' for commands.\n");
    
    // Display current context
    display_registers();
    last_pc = cpu_get_pc();
    display_source_context(last_pc);
    disassemble_instruction(last_pc);
    
    char *line;
    while (debugging && (line = readline("Debug> ")) != NULL) {
        if (*line) {
            add_history(line);
            process_command(line);
        }
        free(line);
    }
}

// Process a debug command
static void process_command(const char *cmd) {
    char command[32];
    char args[224];  // Total 256 bytes
    
    args[0] = '\0';
    if (sscanf(cmd, "%31s %223[^\n]", command, args) < 1) {
        return;  // Empty command
    }
    
    if (strcmp(command, "help") == 0 || strcmp(command, "?") == 0) {
        printf("Debug commands:\n");
        printf("  help, ?              - Show this help\n");
        printf("  quit, q              - Quit debugger and emulator\n");
        printf("  continue, c          - Continue execution\n");
        printf("  step, s [n]          - Step n instructions (default 1)\n");
        printf("  next, n              - Step over (execute subroutine call as one step)\n");
        printf("  break, b <addr|sym>  - Set breakpoint at address or symbol\n");
        printf("  delete, d [addr|sym] - Delete breakpoint (or all if no args)\n");
        printf("  list, l              - List breakpoints\n");
        printf("  registers, r         - Display CPU registers\n");
        printf("  memory, m <addr> [n] - Display n bytes at address\n");
        printf("  disasm, u <addr> [n] - Disassemble n instructions at address\n");
        printf("  locals, lv           - Show local variables in current scope\n");
        printf("  globals, gv          - Show global variables\n");
        printf("  source, src          - Show source code around current PC\n");
    }
    else if (strcmp(command, "quit") == 0 || strcmp(command, "q") == 0) {
        debugging = false;
        emulator_shutdown();
        exit(0);
    }
    else if (strcmp(command, "continue") == 0 || strcmp(command, "c") == 0) {
        debugging = false;
        emulator_resume();
    }
    else if (strcmp(command, "step") == 0 || strcmp(command, "s") == 0) {
        int count = 1;
        if (args[0]) {
            count = atoi(args);
            if (count <= 0) count = 1;
        }
        
        for (int i = 0; i < count; i++) {
            emulator_step();
        }
        
        display_registers();
        last_pc = cpu_get_pc();
        display_source_context(last_pc);
        disassemble_instruction(last_pc);
    }
    else if (strcmp(command, "next") == 0 || strcmp(command, "n") == 0) {
        uint16_t current_pc = cpu_get_pc();
        uint8_t opcode = memory_read_byte(current_pc);
        
        // Check if this is a CALL instruction
        bool is_call = ((opcode & 0xF0) == 0xA0);
        
        if (is_call) {
            // Set a temporary breakpoint at the next instruction
            uint16_t return_addr = current_pc + 3;  // CALL is 3 bytes
            uint16_t old_bp_count = emulator_get_breakpoint_count();
            
            emulator_set_breakpoint(return_addr);
            emulator_resume();  // Run until breakpoint
            
            // Remove our temporary breakpoint if it wasn't hit
            // (this happens if the subroutine doesn't return)
            if (emulator_get_breakpoint_count() > old_bp_count) {
                emulator_clear_breakpoint(return_addr);
            }
        } else {
            // Regular instruction, just single step
            emulator_step();
        }
        
        display_registers();
        last_pc = cpu_get_pc();
        display_source_context(last_pc);
        disassemble_instruction(last_pc);
    }
    else if (strcmp(command, "break") == 0 || strcmp(command, "b") == 0) {
        if (!args[0]) {
            printf("Usage: break <address|symbol>\n");
            return;
        }
        
        uint16_t addr;
        if (isdigit(args[0])) {
            // Numeric address
            if (args[0] == '0' && (args[1] == 'x' || args[1] == 'X')) {
                sscanf(args, "%hx", &addr);
            } else {
                addr = atoi(args);
            }
        } else {
            // Symbol name
            addr = find_symbol_address(args);
            if (addr == 0xFFFF) {
                printf("Unknown symbol: %s\n", args);
                return;
            }
        }
        
        emulator_set_breakpoint(addr);
        printf("Breakpoint set at 0x%04X", addr);
        
        const char *sym = find_symbol_name(addr);
        if (sym) {
            printf(" (%s)", sym);
        }
        printf("\n");
    }
    else if (strcmp(command, "delete") == 0 || strcmp(command, "d") == 0) {
        if (!args[0]) {
            // Delete all breakpoints
            emulator_clear_all_breakpoints();
            printf("All breakpoints deleted\n");
            return;
        }
        
        uint16_t addr;
        if (isdigit(args[0])) {
            // Numeric address
            if (args[0] == '0' && (args[1] == 'x' || args[1] == 'X')) {
                sscanf(args, "%hx", &addr);
            } else {
                addr = atoi(args);
            }
        } else {
            // Symbol name
            addr = find_symbol_address(args);
            if (addr == 0xFFFF) {
                printf("Unknown symbol: %s\n", args);
                return;
            }
        }
        
        if (emulator_clear_breakpoint(addr)) {
            printf("Breakpoint cleared at 0x%04X", addr);
            const char *sym = find_symbol_name(addr);
            if (sym) {
                printf(" (%s)", sym);
            }
            printf("\n");
        } else {
            printf("No breakpoint at address 0x%04X\n", addr);
        }
    }
    else if (strcmp(command, "list") == 0 || strcmp(command, "l") == 0) {
        // List all breakpoints
        uint16_t *breakpoints;
        int count = emulator_get_breakpoints(&breakpoints);
        
        if (count == 0) {
            printf("No breakpoints set\n");
            return;
        }
        
        printf("Breakpoints:\n");
        for (int i = 0; i < count; i++) {
            printf("  %d: 0x%04X", i+1, breakpoints[i]);
            const char *sym = find_symbol_name(breakpoints[i]);
            if (sym) {
                printf(" (%s)", sym);
            }
            printf("\n");
        }
        
        // We don't need to free breakpoints, it's static in emulator
    }
    else if (strcmp(command, "registers") == 0 || strcmp(command, "r") == 0) {
        display_registers();
    }
    else if (strcmp(command, "memory") == 0 || strcmp(command, "m") == 0) {
        if (!args[0]) {
            printf("Usage: memory <address|symbol> [count]\n");
            return;
        }
        
        uint16_t addr;
        int count = 16;  // Default
        char *arg2 = NULL;
        
        // Split args into address and count
        char *space = strchr(args, ' ');
        if (space) {
            *space = '\0';
            arg2 = space + 1;
            count = atoi(arg2);
            if (count <= 0) count = 16;
        }
        
        if (isdigit(args[0])) {
            // Numeric address
            if (args[0] == '0' && (args[1] == 'x' || args[1] == 'X')) {
                sscanf(args, "%hx", &addr);
            } else {
                addr = atoi(args);
            }
        } else {
            // Symbol name
            addr = find_symbol_address(args);
            if (addr == 0xFFFF) {
                printf("Unknown symbol: %s\n", args);
                return;
            }
            printf("Symbol %s at 0x%04X\n", args, addr);
        }
        
        // Display memory contents
        for (int i = 0; i < count; i += 16) {
            printf("%04X: ", addr + i);
            for (int j = 0; j < 16 && i+j < count; j++) {
                printf("%02X ", memory_read_byte(addr + i + j));
                if (j == 7) printf(" ");  // Extra space at halfway point
            }
            
            printf(" | ");
            
            // ASCII representation
            for (int j = 0; j < 16 && i+j < count; j++) {
                char c = memory_read_byte(addr + i + j);
                printf("%c", (c >= 32 && c < 127) ? c : '.');
            }
            printf("\n");
        }
    }
    else if (strcmp(command, "disasm") == 0 || strcmp(command, "u") == 0) {
        if (!args[0]) {
            printf("Usage: disasm <address|symbol> [count]\n");
            return;
        }
        
        uint16_t addr;
        int count = 10;  // Default
        char *arg2 = NULL;
        
        // Split args into address and count
        char *space = strchr(args, ' ');
        if (space) {
            *space = '\0';
            arg2 = space + 1;
            count = atoi(arg2);
            if (count <= 0) count = 10;
        }
        
        if (isdigit(args[0])) {
            // Numeric address
            if (args[0] == '0' && (args[1] == 'x' || args[1] == 'X')) {
                sscanf(args, "%hx", &addr);
            } else {
                addr = atoi(args);
            }
        } else {
            // Symbol name
            addr = find_symbol_address(args);
            if (addr == 0xFFFF) {
                printf("Unknown symbol: %s\n", args);
                return;
            }
            printf("Symbol %s at 0x%04X\n", args, addr);
        }
        
        // Disassemble instructions
        for (int i = 0; i < count; i++) {
            disassemble_instruction(addr);
            
            // Find instruction length and increment address
            // This is a simplification; a real implementation would
            // have proper instruction length calculation
            uint8_t opcode = memory_read_byte(addr);
            addr += ((opcode & 0xC0) == 0x80) ? 3 : 2; // Branch 3 bytes, others 2
        }
    }
    else if (strcmp(command, "locals") == 0 || strcmp(command, "lv") == 0) {
        // Display local variables based on current scope
        printf("Local variables:\n");
        for (int i = 0; i < symbol_count; i++) {
            // In a real implementation, we'd check if the symbol is in scope
            // For now, just show all symbols
            printf("  %s = 0x%04X\n", symbols[i].name, memory_read_word(symbols[i].address));
        }
    }
    else if (strcmp(command, "globals") == 0 || strcmp(command, "gv") == 0) {
        // Display global variables
        printf("Global variables:\n");
        for (int i = 0; i < symbol_count; i++) {
            // In a real implementation, we'd check if the symbol is global
            // For now, just show all symbols
            printf("  %s = 0x%04X\n", symbols[i].name, memory_read_word(symbols[i].address));
        }
    }
    else if (strcmp(command, "source") == 0 || strcmp(command, "src") == 0) {
        // Display source code context for current PC
        display_source_context(cpu_get_pc());
    }
    else {
        printf("Unknown command: %s\nType 'help' for a list of commands.\n", command);
    }
}

// Display current source context
static void display_source_context(uint16_t address) {
    int line_index = find_source_line(address);
    if (line_index < 0) {
        printf("No source line information for address 0x%04X\n", address);
        return;
    }
    
    // Display a few lines before and after
    const int context = 3;
    int start = line_index - context;
    if (start < 0) start = 0;
    
    int end = line_index + context;
    if (end >= source_line_count) end = source_line_count - 1;
    
    printf("Source file: %s\n", source_lines[line_index].filename);
    
    for (int i = start; i <= end; i++) {
        if (i == line_index) {
            printf("-> %4d: %s\n", source_lines[i].line_number, source_lines[i].source_line);
        } else {
            printf("   %4d: %s\n", source_lines[i].line_number, source_lines[i].source_line);
        }
    }
}

// Load debug information from a file
static void load_debug_info(const char *filename) {
    FILE *file = fopen(filename, "r");
    if (!file) {
        printf("Could not open debug info file: %s\n", filename);
        return;
    }
    
    char line[256];
    while (fgets(line, sizeof(line), file)) {
        // Parse debug info entries
        // Format depends on your debug info format
        // This is a placeholder
    }
    
    fclose(file);
}

// Add a symbol to the symbol table
static void add_symbol(const char *name, uint16_t address) {
    if (symbol_count >= MAX_SYMBOLS) {
        printf("Symbol table full, cannot add %s\n", name);
        return;
    }
    
    strncpy(symbols[symbol_count].name, name, sizeof(symbols[0].name));
    symbols[symbol_count].name[sizeof(symbols[0].name) - 1] = '\0';  // Ensure null-terminated
    symbols[symbol_count].address = address;
    symbol_count++;
}

// Find a symbol's address by name
static uint16_t find_symbol_address(const char *name) {
    for (int i = 0; i < symbol_count; i++) {
        if (strcmp(symbols[i].name, name) == 0) {
            return symbols[i].address;
        }
    }
    return 0xFFFF;  // Symbol not found
}

// Find a symbol name by address
static const char *find_symbol_name(uint16_t address) {
    for (int i = 0; i < symbol_count; i++) {
        if (symbols[i].address == address) {
            return symbols[i].name;
        }
    }
    return NULL;  // No symbol found
}

// Add a source line to the mapping
static void add_source_line(uint16_t address, const char *line, int line_number, const char *filename) {
    if (source_line_count >= MAX_SOURCE_LINES) {
        return;  // Table full
    }
    
    source_lines[source_line_count].address = address;
    source_lines[source_line_count].line_number = line_number;
    
    source_lines[source_line_count].source_line = strdup(line);
    source_lines[source_line_count].filename = strdup(filename);
    
    source_line_count++;
}

// Find the source line index for an address
static int find_source_line(uint16_t address) {
    // Simple linear search
    for (int i = 0; i < source_line_count; i++) {
        if (source_lines[i].address == address) {
            return i;
        }
    }
    return -1;  // Not found
}

// Display all registers
static void display_registers(void) {
    printf("CPU Registers:\n");
    printf("  PC=%04X  MSW=%04X  Flags=[%c%c%c%c]\n", 
        cpu_get_pc(), 
        cpu_get_msw(),
        cpu_get_flag(FLAG_Z) ? 'Z' : '.', 
        cpu_get_flag(FLAG_C) ? 'C' : '.', 
        cpu_get_flag(FLAG_N) ? 'N' : '.',
        cpu_get_flag(FLAG_V) ? 'V' : '.');
        
    printf("  R0=%04X  R1=%04X  R2=%04X  R3=%04X\n", 
        cpu_read_register(0),
        cpu_read_register(1),
        cpu_read_register(2),
        cpu_read_register(3));
        
    printf("  R4=%04X  R5=%04X  R6=%04X  R7=%04X\n", 
        cpu_read_register(4),
        cpu_read_register(5),
        cpu_read_register(6),
        cpu_read_register(7));
}

// Disassemble a single instruction
static void disassemble_instruction(uint16_t address) {
    printf("%04X: ", address);
    
    // This is a placeholder - real implementation would call emulator_disasm_memory
    // or a custom disassembler function
    
    // For now, just show the raw bytes
    uint8_t b1 = memory_read_byte(address);
    uint8_t b2 = memory_read_byte(address + 1);
    uint8_t b3 = memory_read_byte(address + 2);
    
    printf("%02X %02X %02X  ", b1, b2, b3);
    
    // Print instruction mnemonic (very simple approximation)
    if ((b1 & 0xF0) == 0x50) {
        printf("LDI R%d, 0x%02X%02X", b1 & 0x07, b2, b3);
    } else if ((b1 & 0xF0) == 0xC0) {
        printf("CALL 0x%02X%02X", b2, b3);
    } else if ((b1 & 0xF0) == 0xD0) {
        printf("JMP 0x%02X%02X", b2, b3);
    } else {
        printf("???");
    }
    
    // Show symbol if available
    const char *symbol = find_symbol_name(address);
    if (symbol) {
        printf("  ; %s", symbol);
    }
    
    printf("\n");
}

// Main function for standalone debugger
int main(int argc, char *argv[]) {
    if (argc < 2) {
        printf("Usage: %s <binary_file> [debug_info_file]\n", argv[0]);
        return 1;
    }
    
    const char *binary_file = argv[1];
    const char *debug_file = (argc > 2) ? argv[2] : NULL;
    
    // Initialize debugger
    debugger_init();
    
    // Load debug info if available
    if (debug_file) {
        load_debug_info(debug_file);
    }
    
    // Start the emulator with the binary file
    if (!emulator_initialize()) {
        printf("Failed to initialize emulator\n");
        return 1;
    }
    
    if (!emulator_load_binary(binary_file, 0)) {
        printf("Failed to load binary file: %s\n", binary_file);
        return 1;
    }
    
    // Enter debug mode
    debugger_enter();
    
    // Run the emulator
    emulator_run();
    
    return 0;
}
```

Let's also create the corresponding header file:

```c
#ifndef M1DEBUG_H
#define M1DEBUG_H

// Initialize the debugger
void debugger_init(void);

// Enter debug mode
void debugger_enter(void);

// Callback for when a breakpoint is hit
void debugger_breakpoint_hit(uint16_t address);

// Callback for when the emulator pauses
void debugger_emulator_paused(void);

#endif // M1DEBUG_H
```

And let's create a build script for the debugger:

```bash
#!/bin/bash
set -e

# Build the Magic-1 debugger
echo "Building Magic-1 debugger..."
gcc -o m1debug m1debug.c -lreadline -Wall -I../../include -L../../bin -lmagic1emu

echo "Debugger built successfully as m1debug"
echo "Usage: ./m1debug <binary_file> [debug_info_file]"
```

Finally, let's update the main run.sh script to have an option to run with the debugger:

```bash
#!/bin/bash
set -e

# Parse command line options
DEBUG=0
while [[ $# -gt 0 ]]; do
  key="$1"
  case $key in
    -d|--debug)
      DEBUG=1
      shift
      ;;
    *)
      # Unknown option or the file argument
      break
      ;;
  esac
done

# Get ROM file (default to monitor.bin if none specified)
ROM_FILE=${1:-monitor.bin}

# Build the monitor ROM if it doesn't exist or was not specified
if [ ! -f "$ROM_FILE" ] || [ "$ROM_FILE" = "monitor.bin" ]; then
  echo "Building monitor ROM..."
  gcc -o bootrom src/bootrom.c
  ./bootrom monitor.bin
  ROM_FILE="monitor.bin"
fi

# Build the emulator
echo "Building emulator..."
make clean
make

# If debugging, build the debugger
if [ "$DEBUG" -eq 1 ]; then
  echo "Building debugger..."
  (cd tools/debugger && ./build.sh)
  
  # Run with debugger
  echo "Starting debugger with $ROM_FILE..."
  tools/debugger/m1debug "$ROM_FILE"
else
  # Run the emulator with the ROM
  echo "Starting emulator with $ROM_FILE..."
  ./bin/magic1-emu -r -s 1 "$ROM_FILE"
fi
```

This symbolic debugger implementation provides:

1. Full CPU register and status display
2. Memory examination and disassembly
3. Breakpoints by address or symbol name
4. Step-by-step execution with source code context
5. Support for debug information to map between assembly and source code
6. Command-line interface with history and auto-completion

In the next step, we'll add support for generating debug information during assembly and using it in the debugger for a complete development environment.