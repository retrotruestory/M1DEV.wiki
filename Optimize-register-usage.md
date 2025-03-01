Here's how to optimize register usage in Magic-1 assembly:

```nasm
        .cseg
        .global _fast_string_process
        .global _block_checksum
        .global _register_swap

// Optimized string processing using minimal register saves
// int fast_string_process(char* str, int len)
_fast_string_process:
        enter   4               ; Small stack frame - we'll keep values in regs
        // No register saves - we'll use all regs efficiently
        
        ld.16   b,6(sp)        ; Load string ptr to B (kept throughout)
        ld.16   c,8(sp)        ; Load length to C (counter)
        
        // Initialize accumulator
        ld.16   a,#0           ; Clear A for accumulation
        
.loop:
        cmp.16  c,#0           ; Check if done
        br.eq   .done          ; Exit if counter = 0
        
        ld.8    a,(b)          ; Load char - reuse A as temp
        add.16  b,#1           ; Increment ptr (keep in B)
        sub.16  c,#1           ; Decrement counter (keep in C)
        br      .loop          ; Continue loop

.done:
        leave                  ; Restore frame
        ret                    ; Return value already in A

// Optimized block checksum using register scheduling
// uint16_t block_checksum(void* data, int words)
_block_checksum:
        enter   4
        // Only save B as we need it for addressing
        push    b
        
        ld.16   b,6(sp)        ; Load data ptr
        ld.16   c,8(sp)        ; Load word count
        ld.16   a,#0           ; Initialize checksum in A

.sum_loop:
        cmp.16  c,#0
        br.eq   .sum_done
        
        // Use A as both accumulator and temp
        ld.16   a,(b)          ; Load word
        add.16  b,#2           ; Increment ptr while processing
        xor.16  a,c            ; XOR with counter
        sub.16  c,#1           ; Update counter
        br      .sum_loop      ; Continue

.sum_done:
        pop     b
        leave
        ret

// Fast register swap without temporary storage
// void register_swap(uint16_t* x, uint16_t* y)
_register_swap:
        enter   4
        // No register saves needed - using registers directly
        
        ld.16   b,6(sp)        ; Load x ptr to B
        ld.16   c,8(sp)        ; Load y ptr to C
        
        ld.16   a,(b)          ; Load *x to A
        ld.16   b,(c)          ; Load *y to B (reuse B)
        st.16   (c),a          ; Store A to *y
        st.16   6(sp),b        ; Store B to *x
        
        leave
        ret
```

Create a C interface:

```c
#ifndef OPT_REGISTERS_H
#define OPT_REGISTERS_H

#include <stdint.h>

extern int fast_string_process(char* str, int len);
extern uint16_t block_checksum(void* data, int words);
extern void register_swap(uint16_t* x, uint16_t* y);

#endif
```

Example usage:

```c
#include <stdio.h>
#include "opt_registers.h"

int main() {
    char test_str[] = "Test string";
    uint16_t data[] = {0x1234, 0x5678, 0x9ABC};
    uint16_t x = 100, y = 200;
    
    // Test optimized string processing
    int result = fast_string_process(test_str, sizeof(test_str));
    
    // Test block checksum
    uint16_t checksum = block_checksum(data, 3);
    
    // Test register swap
    register_swap(&x, &y);
    
    return 0;
}
```

Key optimization techniques demonstrated:

1. **Minimal Register Saves:**
   - Only save registers that must be preserved
   - Keep frequently used values in registers
   - Avoid unnecessary stack operations

2. **Register Reuse:**
   - Use registers for multiple purposes when possible
   - Schedule operations to minimize register pressure
   - Take advantage of Magic-1's register file structure

3. **Efficient Register Allocation:**
   - Use B for addressing (pointer operations)
   - Use C for counters
   - Use A for accumulation and temporary storage

4. **Loop Optimizations:**
   - Keep loop variables in registers
   - Combine operations to reduce register pressure
   - Use condition codes efficiently

The benefits include:
- Reduced memory access
- Fewer stack operations
- Better instruction scheduling
- Improved cache utilization
- Lower execution time