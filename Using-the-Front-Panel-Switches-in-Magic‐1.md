# Using the Front Panel Switches in Magic-1

Based on the Magic-1 documentation, here's how to interact with the front panel switches:

## Hardware Interface

The front panel switches are memory-mapped at address `0xFFA0` and can be read directly from software:

```c
// Define the switches address
#define SWITCHES_BASE 0xFFA0

// Read the current switch positions
uint8_t read_front_panel() {
    return *(volatile uint8_t*)SWITCHES_BASE;
}
```

## Software Interface

The bootloader includes a built-in function to read the switches:

```c
// Read the front panel switches
uint8_t switch_value = read_switches();
```

## Common Usage Patterns

1. **Boot Control**: The bootloader checks switch positions to determine boot options:

```c
// Wait for switch input before continuing boot
if (pause_before_boot) {
    uart_puts("Set switches and press any key to continue...\r\n");
    while (read_switches() == 0); // Wait until any switch is set
}
```

2. **Debugging**: Use switches to control program execution:

```c
// Check switch configuration for debug options
if (read_switches() & 0x01) {
    // Switch 0 enables verbose output
    debug_level = DEBUG_VERBOSE;
} 

if (read_switches() & 0x02) {
    // Switch 1 enables memory diagnostics
    run_memory_test();
}
```

3. **Runtime Configuration**: Change program behavior based on switch settings:

```c
// Select operating mode based on switches
uint8_t mode = read_switches() & 0x0F; // Lower 4 bits for mode selection
switch (mode) {
    case 1: start_terminal_mode(); break;
    case 2: start_monitor_mode(); break;
    case 4: start_diagnostic_mode(); break;
    default: start_normal_mode(); break;
}
```

The front panel switches provide a convenient way to interact with the Magic-1 system without requiring keyboard input, especially useful during early boot phases or hardware debugging.