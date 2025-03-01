Here's how to implement debug capabilities for the Magic-1 VM system:

```nasm
        .cseg
        .global _init_debugger
        .global _set_breakpoint
        .global _debug_trap_handler

// Initialize debugger
_init_debugger:
        enter   8
        push    a
        push    b
        
        // Setup debug trap vector
        ld.16   b,#DEBUG_VECTOR
        st.16   (b),#_debug_trap_handler
        
        // Clear breakpoints
        ld.16   b,#MAX_BREAKPOINTS
        ld.16   a,#breakpoint_table
.clear_loop:
        st.16   (a),#0     ; Clear breakpoint
        add.16  a,#4       ; Next entry
        sub.16  b,#1
        br.ne   .clear_loop
        
        pop     b
        pop     a
        leave
        ret

// Set breakpoint at address
// int set_breakpoint(uint16_t addr, uint8_t original_opcode)
_set_breakpoint:
        enter   4
        push    b
        
        ld.16   a,6(sp)    ; Load address
        ld.8    b,8(sp)    ; Load original opcode
        
        // Find free breakpoint slot
        call    _find_free_bp
        
        // Store breakpoint info
        st.16   (a),b      ; Store address
        add.16  a,#2
        st.8    (a),b      ; Store original opcode
        
        // Replace instruction with break
        ld.8    b,#BREAK_OPCODE
        st.8    6(sp),b    ; Write break instruction
        
        pop     b
        leave
        ret
```

Create debug interface:

```c
#ifndef DEBUG_H
#define DEBUG_H

#include <stdint.h>

#define MAX_BREAKPOINTS 16
#define BREAK_OPCODE   0xFA    // Magic-1 break instruction

// Breakpoint structure
typedef struct {
    uint16_t addr;         // Breakpoint address
    uint8_t  original;     // Original instruction
    uint8_t  enabled;      // Breakpoint enabled flag
} breakpoint_t;

// Debug context
typedef struct {
    uint16_t pc;          // Program counter
    uint16_t sp;          // Stack pointer
    uint16_t regs[8];     // General registers
    uint16_t flags;       // CPU flags
} debug_context_t;

// Function declarations
extern void init_debugger(void);
extern int set_breakpoint(uint16_t addr);
extern int clear_breakpoint(uint16_t addr);
extern void show_registers(debug_context_t *ctx);
extern void single_step(debug_context_t *ctx);

#endif
```

Implement debugger core:

```c
#include "debug.h"
#include "vm_memory.h"

static breakpoint_t breakpoints[MAX_BREAKPOINTS];
static debug_context_t current_context;

// Debug trap handler
void debug_trap_handler(void) {
    // Save current context
    save_debug_context(&current_context);
    
    // Check if breakpoint hit
    breakpoint_t *bp = find_breakpoint(current_context.pc - 1);
    if (bp) {
        // Restore original instruction
        write_vm_byte(bp->addr, bp->original);
        
        // Adjust PC to rerun instruction
        current_context.pc--;
    }
    
    // Enter debug shell
    debug_shell();
}

// Debug command handler
void debug_shell(void) {
    char cmd[80];
    
    while (1) {
        printf("debug> ");
        if (fgets(cmd, sizeof(cmd), stdin)) {
            switch (cmd[0]) {
                case 'c':   // Continue
                    return;
                    
                case 's':   // Single step
                    single_step(&current_context);
                    show_registers(&current_context);
                    break;
                    
                case 'r':   // Show registers
                    show_registers(&current_context);
                    break;
                    
                case 'b':   // Set breakpoint
                    uint16_t addr;
                    if (sscanf(cmd+1, "%x", &addr) == 1) {
                        set_breakpoint(addr);
                    }
                    break;
                    
                case 'm':   // Memory dump
                    uint16_t addr, count;
                    if (sscanf(cmd+1, "%x %x", &addr, &count) == 2) {
                        memory_dump(addr, count);
                    }
                    break;
                    
                case 'h':   // Help
                    show_debug_help();
                    break;
            }
        }
    }
}

// Show registers
void show_registers(debug_context_t *ctx) {
    printf("PC: %04X  SP: %04X  FLAGS: %04X\n",
           ctx->pc, ctx->sp, ctx->flags);
    printf("A:  %04X  B:  %04X  C: %04X\n",
           ctx->regs[0], ctx->regs[1], ctx->regs[2]);
}
```

Create debug command interface:

```c
#include "debug.h"

// Memory dump utility
void memory_dump(uint16_t addr, uint16_t count) {
    for (int i = 0; i < count; i += 16) {
        printf("%04X: ", addr + i);
        for (int j = 0; j < 16 && (i+j) < count; j++) {
            printf("%02X ", read_vm_byte(addr + i + j));
        }
        printf("  ");
        for (int j = 0; j < 16 && (i+j) < count; j++) {
            uint8_t c = read_vm_byte(addr + i + j);
            printf("%c", (c >= 32 && c < 127) ? c : '.');
        }
        printf("\n");
    }
}

// Single step execution
void single_step(debug_context_t *ctx) {
    // Enable trace mode
    ctx->flags |= FLAG_TRACE;
    
    // Execute one instruction
    restore_debug_context(ctx);
    execute_instruction();
    save_debug_context(ctx);
    
    // Disable trace mode
    ctx->flags &= ~FLAG_TRACE;
}
```

Example usage:

```c
#include <stdio.h>
#include "debug.h"

int main() {
    // Initialize debugger
    init_debugger();
    
    // Set initial breakpoint
    set_breakpoint(0x1000);
    
    // Start program execution
    printf("Starting program with debugger...\n");
    start_execution();
    
    return 0;
}
```

Update Makefile:

```makefile
CC = clcc
AS = m1_as
CFLAGS = -O2
OBJECTS = debug.o debugger.o debug_cmd.o test_debug.o

test_debug: $(OBJECTS)
    $(CC) $(CFLAGS) -o $@ $(OBJECTS)

%.o: %.s
    $(AS) -o $@ $<

%.o: %.c
    $(CC) $(CFLAGS) -c $<

clean:
    rm -f test_debug *.o
```

Key debug features:
- Breakpoint management
- Single-step execution
- Register display
- Memory inspection
- Debug command shell

The debugger provides:
1. Interactive debugging
2. Hardware breakpoint support
3. Memory examination
4. Register inspection
5. Step-by-step execution

This can be extended with:
- Conditional breakpoints
- Watch points
- Stack tracing
- Symbol table support
- Source-level debugging