# Step 15: Creating a Sample C Program and Build Script

Now that we have a complete development environment with our emulator, assembler, debugger, and C compiler, let's create a sample C program and build scripts to demonstrate the full development workflow.

First, let's create a simple C program to run on our Magic-1 emulator:

```c
/**
 * Hello World in C for Magic-1
 */

// Declare external functions from the standard library
void putchar(int c);

// Print a string to the console
void print(char *str) {
    while (*str) {
        putchar(*str++);
    }
}

// Main entry point
int main() {
    print("Hello, World from C!\n");
    
    // Count from 1 to 10
    print("Counting to 10: ");
    for (int i = 1; i <= 10; i++) {
        // Convert number to ASCII
        int tens = (i / 10) + '0';
        int ones = (i % 10) + '0';
        
        // Print tens digit if non-zero
        if (tens != '0') {
            putchar(tens);
        }
        
        putchar(ones);
        putchar(' ');
    }
    putchar('\n');
    
    return 0;
}

// Implementation of putchar using UART
void putchar(int c) {
    // Wait for UART to be ready
    int status;
    do {
        // Read UART status register (0x01)
        asm("IN R0, 0x01");
        asm("MOV status, R0");
    } while ((status & 0x02) == 0);
    
    // Send character to UART data register (0x00)
    asm("LDI R0, c");
    asm("OUT 0x00, R0");
}
```

Now, let's create a build script to compile and run our C program:

```bash
#!/bin/bash
set -e

if [ $# -lt 1 ]; then
    echo "Usage: $0 <c_file> [run_options]"
    exit 1
fi

C_FILE=$1
shift  # Remove C file from args, leaving run options

BASENAME=$(basename "$C_FILE" .c)
ASM_FILE="${BASENAME}.asm"
BIN_FILE="${BASENAME}.bin"

# Directory paths
TOOLS_DIR="../tools"
C_COMPILER="${TOOLS_DIR}/compiler/c2asm"
ASSEMBLER="${TOOLS_DIR}/assembler/m1asm"
EMULATOR="../bin/magic1-emu"
STDLIB_DIR="../lib"

# Check if C compiler exists, build if not
if [ ! -x "$C_COMPILER" ]; then
    echo "Building C compiler..."
    (cd "$(dirname "$C_COMPILER")" && gcc -o $(basename "$C_COMPILER") c2asm.c)
fi

# Check if assembler exists, build if not
if [ ! -x "$ASSEMBLER" ]; then
    echo "Building assembler..."
    (cd "$(dirname "$ASSEMBLER")" && ./build.sh)
fi

# Check if emulator exists, build if not
if [ ! -x "$EMULATOR" ]; then
    echo "Building emulator..."
    (cd ".." && make)
fi

# Compile C to assembly
echo "Compiling $C_FILE to $ASM_FILE..."
"$C_COMPILER" "$C_FILE" "$ASM_FILE"

# Assemble to binary
echo "Assembling $ASM_FILE to $BIN_FILE..."
"$ASSEMBLER" "$ASM_FILE" "$BIN_FILE"

# Run the compiled program
echo "Running $BIN_FILE in emulator..."
"$EMULATOR" $@ "$BIN_FILE"
```

Let's also create a convenience script to specifically build and run the hello_c example:

```bash
#!/bin/bash
set -e

# Change to the script directory
cd "$(dirname "$0")"

# Run the C Hello World program with debugging enabled
./build_c_example.sh hello_c.c -r -d
```

Finally, let's create a standard library template to use with our C programs:

```c
#ifndef STDLIB_H
#define STDLIB_H

// I/O port definitions
#define UART_DATA   0x00
#define UART_STATUS 0x01
#define POST_CODE   0xC0

// Basic I/O functions
void putchar(int c);
int getchar(void);
void puts(const char *str);
void gets(char *buf, int max);

// Memory functions
void *memcpy(void *dest, const void *src, unsigned int n);
void *memset(void *s, int c, unsigned int n);

// String functions
int strlen(const char *s);
char *strcpy(char *dest, const char *src);
char *strcat(char *dest, const char *src);
int strcmp(const char *s1, const char *s2);

// Conversion functions
int atoi(const char *str);
void itoa(int value, char *str);

// Math functions
int abs(int j);

#endif // STDLIB_H
```

This completes our development environment setup. Now we can write programs in C, compile them to Magic-1 assembly, assemble them to binary, and run them on our emulator.

The workflow is:
1. Write C code in hello_c.c
2. Compile to assembly with c2asm
3. Assemble to binary with m1asm
4. Run on the Magic-1 emulator

This toolchain demonstrates the full development cycle for the Magic-1 architecture.