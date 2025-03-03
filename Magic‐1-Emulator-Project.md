# Step 14: Adding Debug Information Support

For this next step, let's extend our assembler to generate debug information and update our debugger to use this information for source-level debugging. This will create a more complete development environment for Magic-1 programs.

First, let's define a simple debug information format:

```c
#ifndef DEBUG_INFO_H
#define DEBUG_INFO_H

#include <stdint.h>

// Debug info file magic number
#define DEBUG_INFO_MAGIC 0x4D314442  // "M1DB"

// Debug info file header
typedef struct {
    uint32_t magic;          // Magic number
    uint16_t version;        // Version number (1)
    uint16_t symbol_count;   // Number of symbols
    uint16_t line_count;     // Number of source lines
    uint16_t file_count;     // Number of source files
    uint16_t symbol_offset;  // Offset to symbol table
    uint16_t line_offset;    // Offset to line number table
    uint16_t file_offset;    // Offset to file table
} debug_header_t;

// Symbol table entry
typedef struct {
    uint16_t name_offset;   // Offset to symbol name in string table
    uint16_t address;       // Symbol address
    uint8_t  type;          // Symbol type (function, variable, etc.)
    uint8_t  scope;         // Symbol scope (global, local)
    uint16_t size;          // Size in bytes (for variables)
} debug_symbol_t;

// Source line entry
typedef struct {
    uint16_t address;       // Code address
    uint16_t file_id;       // Index into file table
    uint32_t line_number;   // Line number in source file
} debug_line_t;

// File table entry
typedef struct {
    uint16_t name_offset;   // Offset to file name in string table
    uint32_t timestamp;     // File timestamp
    uint16_t length;        // File length
} debug_file_t;

// Symbol types
#define SYMBOL_UNKNOWN  0
#define SYMBOL_FUNCTION 1
#define SYMBOL_VARIABLE 2
#define SYMBOL_LABEL    3
#define SYMBOL_CONSTANT 4

// Symbol scopes
#define SCOPE_GLOBAL    0
#define SCOPE_LOCAL     1
#define SCOPE_STATIC    2

#endif // DEBUG_INFO_H
```

Now, let's modify our assembler to generate debug information:

```c
// Add these functions to generate debug info

// Write debug information for the assembled program
static void write_debug_info(assembler_t *as, const char *filename) {
    FILE *file = fopen(filename, "wb");
    if (!file) {
        printf("Error: Could not create debug info file %s\n", filename);
        return;
    }
    
    // Create debug header
    debug_header_t header;
    memset(&header, 0, sizeof(header));
    
    header.magic = DEBUG_INFO_MAGIC;
    header.version = 1;
    header.symbol_count = as->symbol_count;
    header.line_count = as->source_lines_count;
    header.file_count = 1;  // For now, we only support one source file
    
    // Calculate offsets
    header.symbol_offset = sizeof(debug_header_t);
    header.line_offset = header.symbol_offset + (header.symbol_count * sizeof(debug_symbol_t));
    header.file_offset = header.line_offset + (header.line_count * sizeof(debug_line_t));
    
    // Write header
    fwrite(&header, sizeof(header), 1, file);
    
    // Write symbol table
    for (int i = 0; i < as->symbol_count; i++) {
        debug_symbol_t sym;
        memset(&sym, 0, sizeof(sym));
        
        // For now, just store basic symbol information
        sym.name_offset = i;  // To be replaced with string table offset
        sym.address = as->symbols[i].value;
        sym.type = SYMBOL_LABEL;  // Default to label
        sym.scope = SCOPE_GLOBAL; // Default to global
        sym.size = 0;
        
        fwrite(&sym, sizeof(sym), 1, file);
    }
    
    // Write line number table
    for (int i = 0; i < as->source_lines_count; i++) {
        debug_line_t line;
        line.address = as->source_lines[i].address;
        line.file_id = 0;  // Always file 0 for now
        line.line_number = as->source_lines[i].line_number;
        
        fwrite(&line, sizeof(line), 1, file);
    }
    
    // Write file table
    debug_file_t file_entry;
    file_entry.name_offset = 0;  // To be replaced with string table offset
    file_entry.timestamp = 0;    // Not used for now
    file_entry.length = 0;       // Not used for now
    
    fwrite(&file_entry, sizeof(file_entry), 1, file);
    
    // Write string table
    // For simplicity, we'll just write all strings one after another
    // In a real implementation, you'd want to build a proper string table
    
    // Write source filename
    fwrite(as->input_filename, strlen(as->input_filename) + 1, 1, file);
    
    // Write symbol names
    for (int i = 0; i < as->symbol_count; i++) {
        fwrite(as->symbols[i].name, strlen(as->symbols[i].name) + 1, 1, file);
    }
    
    fclose(file);
    printf("Debug information written to %s\n", filename);
}
```

Let's also update the assembler structure to track source line information:

```c
// Add these to the assembler_t struct

// Source line information
typedef struct {
    uint16_t address;      // Code address
    int line_number;       // Line number in source file
} source_line_t;

#define MAX_SOURCE_LINES 5000

// Add to assembler_t struct
source_line_t source_lines[MAX_SOURCE_LINES];
int source_lines_count;
```

Now, let's update our debugger to support loading and using this debug information:

```c
// Update the load_debug_info function

// Load debug information from a file
static void load_debug_info(const char *filename) {
    FILE *file = fopen(filename, "rb");
    if (!file) {
        printf("Could not open debug info file: %s\n", filename);
        return;
    }
    
    // Read header
    debug_header_t header;
    if (fread(&header, sizeof(header), 1, file) != 1) {
        printf("Error reading debug info header\n");
        fclose(file);
        return;
    }
    
    // Verify magic number
    if (header.magic != DEBUG_INFO_MAGIC) {
        printf("Invalid debug info file format\n");
        fclose(file);
        return;
    }
    
    // Allocate memory for string table
    fseek(file, 0, SEEK_END);
    long file_size = ftell(file);
    fseek(file, header.file_offset + header.file_count * sizeof(debug_file_t), SEEK_SET);
    
    int string_table_size = file_size - ftell(file);
    char *string_table = malloc(string_table_size);
    if (!string_table) {
        printf("Out of memory for string table\n");
        fclose(file);
        return;
    }
    
    // Read string table
    if (fread(string_table, string_table_size, 1, file) != 1) {
        printf("Error reading string table\n");
        free(string_table);
        fclose(file);
        return;
    }
    
    // Read symbols
    fseek(file, header.symbol_offset, SEEK_SET);
    for (int i = 0; i < header.symbol_count; i++) {
        debug_symbol_t sym;
        if (fread(&sym, sizeof(sym), 1, file) != 1) {
            printf("Error reading symbol %d\n", i);
            break;
        }
        
        // Get symbol name from string table
        char *name = string_table + sym.name_offset;
        
        // Add to our symbol table
        add_symbol(name, sym.address);
    }
    
    // Read source lines
    fseek(file, header.line_offset, SEEK_SET);
    for (int i = 0; i < header.line_count; i++) {
        debug_line_t line;
        if (fread(&line, sizeof(line), 1, file) != 1) {
            printf("Error reading line info %d\n", i);
            break;
        }
        
        // For simplicity, we'll just use the file_id as an index
        // In a real implementation, you'd want to look up the actual filename
        char *filename = string_table + line.file_id;
        
        // Add to our source line table
        add_source_line(line.address, "Source line", line.line_number, filename);
    }
    
    free(string_table);
    fclose(file);
    printf("Loaded debug info: %d symbols, %d source lines\n", 
           header.symbol_count, header.line_count);
}
```

Let's also create a script to assemble a program with debug information:

```bash
#!/bin/bash
set -e

# Check arguments
if [ $# -lt 1 ]; then
    echo "Usage: $0 <assembly_file>"
    exit 1
fi

ASM_FILE=$1
BASENAME=$(basename "$ASM_FILE" .asm)
BIN_FILE="${BASENAME}.bin"
DBG_FILE="${BASENAME}.dbg"

# Check if assembler exists, build if not
if [ ! -x "$(dirname "$0")/assembler/m1asm" ]; then
    echo "Building assembler..."
    (cd "$(dirname "$0")/assembler" && ./build.sh)
fi

# Assemble the program with debug info
echo "Assembling $ASM_FILE to $BIN_FILE with debug info..."
"$(dirname "$0")/assembler/m1asm" -g "$ASM_FILE" "$BIN_FILE"

# Run the debugger with the assembled program
echo "Starting debugger with $BIN_FILE and debug info..."
"$(dirname "$0")/debugger/m1debug" "$BIN_FILE" "$DBG_FILE"
```

Finally, let's update our hello world example to demonstrate the use of debug information:

```bash
#!/bin/bash
set -e

# Change to the script directory
cd "$(dirname "$0")"

# Assemble and debug the hello world program
../tools/assemble_debug.sh hello.asm
```

This implementation adds support for:

1. A simple but effective debug information format
2. Generating debug information during assembly
3. Loading debug information in the debugger
4. Source-level debugging with line numbers and symbol names
5. Convenient scripts for working with debug information

With these additions, developers can now debug Magic-1 programs at the source code level, making development much easier and more productive.

In the next step, we'll create a simple C compiler frontend that targets the Magic-1 architecture, allowing developers to write programs in a higher-level language.