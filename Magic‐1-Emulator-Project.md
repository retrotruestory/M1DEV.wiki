# Step 12: Creating Assembler Header and Build Scripts

Now that we have the assembler implementation, let's create the corresponding header file and build scripts to make it easy to assemble Magic-1 programs.

First, let's create the assembler header file:

```c
#ifndef M1ASM_H
#define M1ASM_H

#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <ctype.h>

// Maximum number of symbols in the symbol table
#define MAX_SYMBOLS 1024

// Maximum length of a source line
#define MAX_LINE_LENGTH 256

// Symbol table entry
typedef struct {
    char name[64];     // Symbol name
    uint16_t value;    // Symbol value
    bool defined;      // Whether the symbol is defined
} symbol_t;

// Assembler state
typedef struct {
    // Files
    FILE *input;                // Input file
    FILE *output;               // Output file
    const char *input_filename; // Name of input file
    
    // Symbol table
    symbol_t symbols[MAX_SYMBOLS];
    int symbol_count;
    
    // Assembler state
    int pass;           // Current pass (1 or 2)
    int line_number;    // Current line number
    uint16_t location;  // Current location counter
    char line[MAX_LINE_LENGTH];  // Current line
    
    // Error handling
    bool error;         // Whether an error occurred on the current line
    int error_count;    // Total number of errors
} assembler_t;

// Assembler functions
void init_assembler(assembler_t *as);
int add_symbol(assembler_t *as, const char *name, uint16_t value);
int get_symbol(assembler_t *as, const char *name, uint16_t *value);
void report_error(assembler_t *as, const char *message);
void emit_byte(assembler_t *as, uint8_t value);
void emit_word(assembler_t *as, uint16_t value);
int assemble_file(assembler_t *as, const char *input_file, const char *output_file);

#endif // M1ASM_H
```

Next, let's create a build script for compiling the assembler:

```bash
#!/bin/bash
set -e

# Compile the assembler
echo "Building Magic-1 assembler..."
gcc -o m1asm m1asm.c -Wall -Werror -O2

echo "Assembler built successfully: m1asm"
echo "Usage: ./m1asm <input_file> [output_file]"
```

Now, let's create a convenience script to assemble and run a program:

```bash
#!/bin/bash
set -e

# Check arguments
if [ $# -lt 1 ]; then
    echo "Usage: $0 <assembly_file> [run_options]"
    echo "  run_options: Optional arguments to pass to the emulator"
    exit 1
fi

ASM_FILE=$1
shift  # Remove the first argument, leaving run options

BASENAME=$(basename "$ASM_FILE" .asm)
BIN_FILE="${BASENAME}.bin"
EMU_PATH="$(dirname "$(dirname "$0")")/bin/magic1-emu"

# Check if assembler exists, build if not
if [ ! -x "$(dirname "$0")/assembler/m1asm" ]; then
    echo "Building assembler..."
    (cd "$(dirname "$0")/assembler" && ./build.sh)
fi

# Check if emulator exists, build if not
if [ ! -x "$EMU_PATH" ]; then
    echo "Building emulator..."
    (cd "$(dirname "$(dirname "$0")")" && make)
fi

# Assemble the program
echo "Assembling $ASM_FILE to $BIN_FILE..."
"$(dirname "$0")/assembler/m1asm" "$ASM_FILE" "$BIN_FILE"

# Run the assembled program
echo "Running $BIN_FILE in emulator..."
"$EMU_PATH" $@ "$BIN_FILE"
```

Let's also update the `hello.asm` file with proper syntax and instructions for our assembler:

```assembly
; filepath: /home/buzbee/workspace/M1Dev/Magic1-emu/examples/hello.asm
; Hello world program for Magic-1

; Define constants
.EQU UART_DATA,   0x00    ; UART data register
.EQU UART_STATUS, 0x01    ; UART status register
.EQU POST_CODE,   0xC0    ; POST code register

; Define starting point
.ORG 0x0000

; Start of program
start:
    ; Initialize stack pointer
    LDI R7, 0xFFFF     ; R7 = SP = 0xFFFF
    
    ; Send startup code to POST display
    LDI R0, 0x42       ; Arbitrary startup code
    OUT POST_CODE, R0
    
    ; Call hello world subroutine
    CALL print_hello
    
    ; Halt CPU
halt:
    JMP halt           ; Infinite loop

; Subroutine to print "Hello, World!"
print_hello:
    ; Save registers
    PUSH R1
    PUSH R2
    PUSH R3
    
    ; Load string pointer
    LDI R1, hello_str
    
    ; Loop through string
loop:
    ; Load character from string
    LD R0, [R1]
    
    ; Check for null terminator
    LDI R2, 0
    SUB R2, R0         ; R2 = 0 - R0
    JZ done            ; If R0 == 0, we're done
    
    ; Wait for UART ready
wait_uart:
    IN R2, UART_STATUS
    LDI R3, 0x02       ; TX ready bit
    AND R2, R3
    JZ wait_uart       ; Loop until UART ready
    
    ; Send character
    OUT UART_DATA, R0
    
    ; Increment pointer
    LDI R2, 1
    ADD R1, R2         ; R1 = R1 + 1
    
    ; Loop for next character
    JMP loop
    
done:
    ; Restore registers
    POP R3
    POP R2
    POP R1
    
    ; Return from subroutine
    RET

; Data section
hello_str:
    .DB "Hello, World!", 13, 10, 0  ; String with CR, LF, and null terminator

.END  ; End of program
```

Finally, let's create a script specifically for assembling and running our hello world example:

```bash
#!/bin/bash
set -e

# Change to the script directory
cd "$(dirname "$0")"

# Run the hello world program
../tools/assemble_and_run.sh hello.asm -r
```

These scripts create a complete workflow for building and running Magic-1 assembly language programs:

1. The header file defines the structure and interface for the assembler
2. The build script compiles the assembler
3. The assemble_and_run.sh script provides a simple way to assemble and run programs
4. The hello.asm file demonstrates proper syntax for our assembler
5. The run_hello.sh script makes it easy to run the hello world example

In the next step, we'll implement a symbolic debugger to make it easier to debug Magic-1 programs.

The script files I described are:

1. "Build script for compiling the assembler":
   - Filename: `build.sh`
   - Filepath: `/home/buzbee/workspace/M1Dev/Magic1-emu/tools/assembler/build.sh`

2. "Convenience script to assemble and run a program":
   - Filename: `assemble_and_run.sh`
   - Filepath: `/home/buzbee/workspace/M1Dev/Magic1-emu/tools/assemble_and_run.sh`

3. The script for running the hello world example:
   - Filename: `run_hello.sh`
   - Filepath: `/home/buzbee/workspace/M1Dev/Magic1-emu/examples/run_hello.sh`

These scripts work together to provide a complete workflow for assembling and running Magic-1 assembly code on the emulator.