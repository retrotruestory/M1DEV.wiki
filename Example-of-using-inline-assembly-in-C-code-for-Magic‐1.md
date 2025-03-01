Here's a practical example of using inline assembly in C code for Magic-1:

```c
#include <stdio.h>

// Fast memory copy using inline assembly and hardware memcopy instruction
static inline void fast_memcopy(void *dst, const void *src, unsigned int count) {
    __asm__(
        "push c\n\t"         // Save register C
        "copy c,%0\n\t"      // Load count into C
        "copy b,%1\n\t"      // Load source address into B
        "copy a,%2\n\t"      // Load destination address into A
        "memcopy\n\t"        // Execute hardware memcopy
        "pop c"              // Restore register C
        : 
        : "r"(count), "r"(src), "r"(dst)
        : "a", "b"
    );
}

// Fast byte swap using direct register manipulation
static inline unsigned short swap_bytes(unsigned short value) {
    __asm__(
        "ld.16 a,%1\n\t"     // Load value into A
        "shl.16 a\n\t"       // Shift left 8 bits
        "shr.16 b\n\t"       // Shift right 8 bits
        "or.16 a,b"          // Combine bytes
        : "=r"(value)        // Output to value
        : "r"(value)         // Input from value
        : "a", "b"
    );
    return value;
}

// Example usage
int main() {
    char src[16] = "Hello, Magic-1!";
    char dst[16];
    
    // Use optimized memcopy
    fast_memcopy(dst, src, 16);
    
    // Use byte swap
    unsigned short val = 0x1234;
    val = swap_bytes(val);   // Should be 0x3412
    
    return 0;
}
```

And update the Makefile:

```makefile
CC = clcc
CFLAGS = -O2

all: inline_asm

inline_asm: inline_asm.c
    $(CC) $(CFLAGS) -o $@ $<

clean:
    rm -f inline_asm *.o
```

Key features demonstrated:

1. Direct use of Magic-1 hardware instructions (`memcopy`)
2. Register allocation and preservation
3. Efficient bit manipulation operations
4. Integration with C variables and functions

The code can be compiled on Magic-1 and will use hardware-specific optimizations while maintaining C code readability.