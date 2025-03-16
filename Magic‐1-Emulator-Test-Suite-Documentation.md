# Magic-1 Emulator Test Suite Documentation

Based on the provided test directory structure, here's the technical information about the Magic-1 emulator test suite:

## Test Organization

The tests are organized into logical groups:

```plaintext
/home/buzbee/workspace/workspace OLD/M1Dev/m1/tests/
├── group_a/  - ALU operations
├── group_b/  - Branch instructions
├── group_c/  - Control operations
├── group_d/  - Data movement
├── group_e/  - Exception handling
├── group_f/  - Floating point
├── group_i/  - Interrupt handling
├── group_m/  - Memory operations
├── group_p/  - Privileged instructions
├── group_u/  - User mode operations
```

## Test Infrastructure

### Core Test Macros
````c
#define TEST_BEGIN(name)      \
    .text                     \
    .global _start           \
_start:                      \
    // Test initialization

#define TEST_END             \
    // Test cleanup         \
    halt                    \
    .end
````

### Test Runner Scripts
````perl
#!/usr/bin/perl
# Test execution controller
# Usage: ./run.pl [test_group]
````

## Test Categories

1. **Memory Tests**
   - Memory access patterns
   - Page table operations
   - Cache behavior

2. **Instruction Tests**
   - ALU operations
   - Control flow
   - I/O operations

3. **System Tests**
   - Privilege levels
   - Exception handling
   - Interrupt processing

## Running Tests

Execute tests from VS Code's integrated terminal:

```bash
cd /home/buzbee/workspace/workspace OLD/M1Dev/m1/tests
# Run all tests
./run.pl all

# Run specific group
./run.pl group_a
```

## Test Output Format

Tests generate standardized output:

```plaintext
TEST: [test_name]
STATUS: [PASS|FAIL]
CYCLES: [number]
ERROR: [error_message] (if applicable)
```

## Special Test Groups

1. **bigtest/** - Comprehensive system test
2. **stresstest/** - System stability testing
3. **memtest/** - Memory subsystem verification
4. **usermode/** - User mode operation testing

## Test Development

To add new tests:

1. Create test file in appropriate group directory
2. Use standard test macros from tmacros.h
3. Add test to group manifest
4. Update run.pl if needed

The test infrastructure provides comprehensive validation of the Magic-1 emulator's functionality and accuracy.