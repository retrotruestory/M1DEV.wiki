Welcome to the M1DEV wiki!

This is an unofficial source of knowledge about the Magic-1 computer and its architecture and software. 
The purpose of this project is to collect all the information and interesting facts about this computer.
I do my best to make sure that the information presented here is reliable and verified. 
If somewhere there is a mistake, please let me know about it. 
The creator of Magic-1 is Bill Buzbee, and this is his official website: [www.magic-1.org](http://www.magic-1.org) & [www.homebrewcpu.com](http://www.homebrewcpu.com)

The information here will be divided into the following topics:
* [Glossary of terms](https://github.com/retrotruestory/M1DEV/wiki/glossary-of-terms)
* History of the birth of Magic-1
  - Development Diaries
  - [About Bill Buzbee](https://github.com/retrotruestory/M1DEV/wiki/About-Bill-Buzbee)
* Magic-1 architecture: 
  - [In-Depth Magic-1 Technical Analysis](https://github.com/retrotruestory/M1DEV/wiki/In%E2%80%90Depth-Magic%E2%80%901-Technical-Analysis)
  - [Magic-1 Signal Control and Interconnection Analysis](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Signal-Control-and-Interconnection-Analysis)
  - [Magic-1 Technical Architecture Specifications](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Technical-Architecture-Specifications)
  - [Magic-1 Complete Technical Specification](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Complete-Technical-Specification)
  - [Magic-1 architecture overview](https://github.com/retrotruestory/M1DEV/wiki/Magic-Architecture-Overview)
  - [mcode_rec_t structure as defined in mcode.h](https://github.com/retrotruestory/M1DEV/wiki/mcode_rec_t-structure-as-defined-in-mcode.h)
  - [Clocks](https://github.com/retrotruestory/M1DEV/wiki/Clocks)
  - [Internal Busses](https://github.com/retrotruestory/M1DEV/wiki/Internal-Busses)
  - [Registers &-ALUs](https://github.com/retrotruestory/M1DEV/wiki/Registers-&-ALUs)
  - [Architectural Verification Test Suite](https://github.com/retrotruestory/M1DEV/wiki/Architectural-Verification-Test-Suite)
  - [24‐point summary of the Magic 1 computer architecture](https://github.com/retrotruestory/M1DEV/wiki/24%E2%80%90point-summary-of-the-Magic-1-computer-architecture)
  - [Unassigned resources](https://github.com/retrotruestory/M1DEV/wiki/Unassigned-resources)
  - [Critical Technical Details for Magic‐1 Programmers](https://github.com/retrotruestory/M1DEV/wiki/Critical-Technical-Details-for-Magic%E2%80%901-Programmers)
[Magic‐1 Instruction Set Reference](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Instruction-Set-Reference)
* Magic-1 Construction
  - [Schematics](https://github.com/retrotruestory/M1DEV/tree/main/Documentation/Schematics)
  - [List of IC's / parts list - BOM](https://github.com/retrotruestory/M1DEV/wiki/List-of-ICs----parts-list-(BOM))
  - Front Panel Logic card
  - Memory card
  - Device card
  - Control Card
  - Register/ALU card
  - IDE interface: [CF](https://github.com/retrotruestory/M1DEV/wiki/CF-&-IDE)
  - [How to prepare a CF card with the system](https://github.com/retrotruestory/M1DEV/wiki/How-to-prepare-a-CF-card-with-the-system)
  - [POST CODE displays](https://github.com/retrotruestory/M1DEV/wiki/POST-CODE)
  - [EPROM daughter card](https://github.com/retrotruestory/M1DEV/wiki/EPROM-daughter-card) (soon)
  - [Debugging Magic‐1](https://github.com/retrotruestory/M1DEV/wiki/Debugging-Magic%E2%80%901) (soon)
  - [eprom programmer](https://github.com/retrotruestory/M1DEV/wiki/eprom-programmer)
  - [Null modem cable](https://github.com/retrotruestory/M1DEV/wiki/Null-modem-cable)
  - [Ideas for the future](https://github.com/retrotruestory/M1DEV/wiki/Ideas-for-the-future)
* [Magic-1 instruction set](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-instruction-set)
* Magic-1 system software
  - [Cross Development Environment Overview](https://github.com/retrotruestory/M1DEV/wiki/Cross-Development-Environment-Overview)
  - [Minix FTP client](https://github.com/retrotruestory/M1DEV/wiki/Minix-FTP-client)
  - assembler (m1_as), command: [as](https://github.com/retrotruestory/M1DEV/wiki/assembler-(m1_as))
  - linker (m1_ld), command: ld
  - clcc is the Magic-1's C compiler, command: cc
  - small C (compiler for a subset of C), command: scc
  - NMH's Simple C Compiler, command: subc
  - Generate ANSI C prototypes, command: proto
  - Pascal, command: pascomp
  - Debugger, command: [adb](https://github.com/retrotruestory/M1DEV/wiki/command:-adb)
  - dis.c - works as a disassembler for object files
  - disassembler program (m1_dis)
  - Tiny Basic, command: tbasic
* [Magic-1 Boot Process](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Boot-Process)
  - Loading program ([bootloader](https://github.com/retrotruestory/M1DEV/tree/main/Documentation/Bootloader))
  - [Load map for bloader](https://github.com/retrotruestory/M1DEV/wiki/Load-map-for-bloader)
* [Magic-1 microcode](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-microcode)
  - [Microcode Sequencer](https://github.com/retrotruestory/M1DEV/wiki/Microcode-Sequencer)
  - [Fetch Execute Sequence](https://github.com/retrotruestory/M1DEV/wiki/Fetch-Execute-Sequence)
  - [Magic-1 Microcode example](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Microcode-Example)
  - [Source code for M1 microcode](https://github.com/retrotruestory/M1DEV/wiki/Source-code-for-the-M%E2%80%901-microcode)
* Creating new software for Magic-1
  - Examples: [Processor Commands](https://github.com/retrotruestory/M1DEV/wiki/Processor-Commands)
  - Examples: [segfault (in C) on Magic‐1](https://github.com/retrotruestory/M1DEV/wiki/example:-segfault-(in-C)-on-Magic%E2%80%901)
  - ANSI C Compiler (lcc)
  - [The assembler, "qas"](https://github.com/retrotruestory/M1DEV/wiki/The-assembler,-%22qas%22)
  - [fibonacci program](https://github.com/retrotruestory/M1DEV/wiki/fibonacci-program)
  - Creating a new program under Magic-1
  - [Creating a new program for Magic-1 in the linux environment](https://github.com/retrotruestory/M1DEV/wiki/Creating-a-new-program-for-Magic%E2%80%901-in-the-linux-environment)
  - [Modifying bootrom and adding new features](https://github.com/retrotruestory/M1DEV/wiki/Modifying-the-bootrom-and-adding-new-features-(soon)) (soon)
* LCC for Magic-1 [retargeting lcc](https://github.com/retrotruestory/M1DEV/wiki/retargeting-lcc)
  - [file: M1.md](https://github.com/retrotruestory/M1DEV/wiki/file:-M1.md)
* M1DEV
  - [List of files (map)](https://github.com/retrotruestory/M1DEV/wiki/List-of-files-(map))
* Programming on Magic-1:
  - [Visible Registers](https://github.com/retrotruestory/M1DEV/wiki/Visible-Registers)
  - [addressing modes](https://github.com/retrotruestory/M1DEV/wiki/Addressing-Modes)
  - [Memory Map](https://github.com/retrotruestory/M1DEV/wiki/Memory-Map)
  - [Paging](https://github.com/retrotruestory/M1DEV/wiki/Paging)
  - [Interrupt Vector](https://github.com/retrotruestory/M1DEV/wiki/Interrupt-Vector)
  - [Control Line](https://github.com/retrotruestory/M1DEV/wiki/Control-Lines)
  - [Demo of writing to post code display ](https://github.com/retrotruestory/M1DEV/wiki/example:-postcode.c) (non-verified) 
* Operating System
  - Porting of Minix 2.0.4 system to Magic-1 architecture
  - Programs available in the system 
* Basic commands for Milo:
  - r
  - p
  - b 0
  - device c0d0p2
  - [set](https://github.com/retrotruestory/M1DEV/wiki/Set)
  - [save](https://github.com/retrotruestory/M1DEV/wiki/Save)
  - unset bootopts 
* Basic commands for Minix:
  - [fsck](https://github.com/retrotruestory/M1DEV/wiki/fsck) (disk tool)
  - su
  - [adduser](https://github.com/retrotruestory/M1DEV/wiki/adduser)
  - halt
  - [shutdown -h](https://github.com/retrotruestory/M1DEV/wiki/shutdown-%E2%80%90h)
  - [readclock](https://github.com/retrotruestory/M1DEV/wiki/readclock)
  - date -s MMDDYYHHMM
  - stat
  - tstacks
  - [part](https://github.com/retrotruestory/M1DEV/wiki/Part) (partition table editor)
  - [screendump](https://github.com/retrotruestory/M1DEV/wiki/screendump)
  - [update](https://github.com/retrotruestory/M1DEV/wiki/update) (periodically write the buffer cache to disk)
  - [intr](https://github.com/retrotruestory/M1DEV/wiki/intr) (run a command with interrupts enabled)
  - [mknod](https://github.com/retrotruestory/M1DEV/wiki/mknod) (create a special file)
* Performance measurement 
  - [Dhrystone](https://github.com/retrotruestory/M1DEV/wiki/Dhrystone)
  - [Sieve of Eratosthenes - a prime number generator](https://github.com/retrotruestory/M1DEV/wiki/Sieve-of-Eratosthenes-%E2%80%90-a-prime-number-generator), command: sieve
* Configuration/Setup of Magic-1
  - [How to change the host name of your machine](https://github.com/retrotruestory/M1DEV/wiki/How-to-change-the-host-name-of-your-machine)
  - [Serial Line Internet Protocol (SLIP)](https://github.com/retrotruestory/M1DEV/wiki/Serial-Line-Internet-Protocol-(SLIP))
  - [Create port forwarding rule on your Ubee EVW32C router](https://github.com/retrotruestory/M1DEV/wiki/Create-port-forwarding-rule-on-your-Ubee-EVW32C-router)
  - [Date and Time](https://github.com/retrotruestory/M1DEV/wiki/Date-and-Time)
  - [How to change port numbers for ftp and telnet](https://github.com/retrotruestory/M1DEV/wiki/How-to-change-port-numbers-for-ftp-and-telnet)
  - [Configure linux environment to create new programs for Magic-1](https://github.com/retrotruestory/M1DEV/wiki/Configure-linux-environment-to-create-new-programs-for-Magic%E2%80%901)
  - [How to change the setting so that Magic‐1 automatically boots with the network and RAM disk enabled](https://github.com/retrotruestory/M1DEV/wiki/How-to-change-the-setting-so-that-Magic%E2%80%901-automatically-boots-with-the-network-and-RAM-disk-enabled%3F)
* Using Magic-1
  - Front Panel of Magic-1
  - Entering a program from using the front panel 
  - Telnet [Telnet (windows) , linux (soon)](https://github.com/retrotruestory/M1DEV/wiki/Telnet)
  - [Proper way to exit command line program](https://github.com/retrotruestory/M1DEV/wiki/Proper-way-to-exit-command-line-program)
* Game's
  - Eliza, (chatbot) command: eliza 
* Photo gallery of Magic-1 computer
* [Additional information requiring reorganization](https://github.com/retrotruestory/M1DEV/wiki/Additional-information-requiring-reorganization)
* [List of questions](https://github.com/retrotruestory/M1DEV/wiki/List-of-questions:)
* Source code analysis (software layer):
  - [Memory ranges used in Bootloader code](https://github.com/retrotruestory/M1DEV/wiki/Memory-ranges-used-in-this-Bootloader-code)
* Ideas and changes extending functionality, not a part of the original Magic-1:
  - [Analysis and Implementation of Magic-1 Bootloader Size Limitations](https://github.com/retrotruestory/M1DEV/wiki/Analysis-and-Implementation-of-Magic%E2%80%901-Bootloader-Size-Limitations)
  - [Implementation of Test Bank and Diagnostic Microinstructions](https://github.com/retrotruestory/M1DEV/wiki/Implementation-of-Test-Bank-and-Diagnostic-Microinstructions)
  - [Double the microcode store from 512 to 1024 entries](https://github.com/retrotruestory/M1DEV/wiki/it-would-be-possible-to-double-the-microcode-store-from-512-to-1024-entries)
  - [expanding the Magic‑1 microcode: proof‐of‑concept](https://github.com/retrotruestory/M1DEV/wiki/expanding-the-Magic%E2%80%911-microcode)
  - [Practical implementation plan for the ideas for Magic‐1](https://github.com/retrotruestory/M1DEV/wiki/Practical-implementation-plan-for-the-ideas-for-Magic%E2%80%901)
  - [Magic-1 Bootloader Optimization Analysis (Tested and works)](Magic%E2%80%901-Bootloader-Optimization-Analysis-(Tested-and-works))
  - [We can optimize `bloader.c` by utilizing Magic‐1's assembly instructions](https://github.com/retrotruestory/M1DEV/wiki/We-can-optimize-%60bloader.c%60-by-utilizing-Magic%E2%80%901's-assembly-instructions)
  - [Create a virtual machine with a C interpreter](https://github.com/retrotruestory/M1DEV/wiki/Create-a-virtual-machine-with-a-C-interpreter)
* NEW
  - [Create assembly routines for performance-critical sections](https://github.com/retrotruestory/M1DEV/wiki/Create-assembly-routines-for-performance%E2%80%90critical-sections)
  - [Use inline assembly in C code](https://github.com/retrotruestory/M1DEV/wiki/Example-of-using-inline-assembly-in-C-code-for-Magic%E2%80%901)
  - [Use specialized Magic-1 instructions](https://github.com/retrotruestory/M1DEV/wiki/Using-specialized-Magic%E2%80%901-instructions)
  - [Using `memcopy` instruction for block data transfers](https://github.com/retrotruestory/M1DEV/wiki/Using-memcopy-instruction-for-block-data-transfers)
  - [Direct use of `ldcode`/`stcode` for memory access](https://github.com/retrotruestory/M1DEV/wiki/Direct-use-of-ldcode-stcode-for-memory-access)
  - [Page table management](https://github.com/retrotruestory/M1DEV/wiki/Page-table-management)
  - [Optimize register usage](https://github.com/retrotruestory/M1DEV/wiki/Optimize-register-usage)
  - [Loading sequence](https://github.com/retrotruestory/M1DEV/wiki/Loading-sequence)
  - [Implementing an Instruction Cache for Magic‐1](https://github.com/retrotruestory/M1DEV/wiki/Implementing-an-Instruction-Cache-for-Magic%E2%80%901)
  - [Novel Magic-1 Optimization Techniques Based on Documented Architecture](https://github.com/retrotruestory/M1DEV/wiki/Novel-Magic%E2%80%901-Optimization-Techniques-Based-on-Documented-Architecture)
  - [Additional Undocumented Magic-1 Features](https://github.com/retrotruestory/M1DEV/wiki/Additional-Undocumented-Magic%E2%80%901-Features)
  - [Comprehensive Analysis of Magic-1 Architecture and Bootloader](https://github.com/retrotruestory/M1DEV/wiki/Comprehensive-Analysis-of-Magic%E2%80%901-Architecture-and-Bootloader)
  - [Magic‐1 Page Table Flags](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Page-Table-Flags)
  - [Details for Magic‐1 Bootloader](https://github.com/retrotruestory/M1DEV/wiki/Details-for-Magic%E2%80%901-Bootloader)
  - [Using the Front Panel Switches in Magic‐1](https://github.com/retrotruestory/M1DEV/wiki/Using-the-Front-Panel-Switches-in-Magic%E2%80%901)
* M1Emu
  - [Magic-1 Computer Architecture Layers](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Computer-Architecture-Layers)
  - [Processor architecture (instructions, registers, operating modes)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Processor-Architecture)
  - [Memory mapping (how RAM, ROM, peripherals are addressed)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Memory-Map)
  - [How the bootloader is loaded and executed](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-bootloader-loading-and-execution-process)
  - [Microcode file format](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Microcode-File-Format)
  - [How microcode is loaded and interpreted by the processor](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Microcode-Architecture:-Loading-Process)
  - [Microcode specification (what instructions are supported, how they are decoded)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Microcode-Architecture)
  - [Bootloader binary file format](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Bootloader-Format)
  - [Hardware initialization procedure](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Hardware-Initialization-Procedure)
  - [How to load the system from a CF card](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-CF-Card-Boot-Process)
  - [Runtime requirements (e.g. register settings, memory initialization)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Runtime-Initialization)
  - [CF card interface specification (what commands are sent, how data is received)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-CF-Card-Communication-Protocol)
  - [Communication protocol between the processor and the CF card](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-CF-Card-Interface-Protocol)
  - Tools for debugging the code of the emulated processor.
  - [A set of tests to verify the correctness of the emulation](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Emulator-Test-Suite-Documentation)
  - [Magic‐1 Computer Bootloader Analysis](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Computer-Bootloader-Analysis)
  - [Magic‐1 Verilog Implementation](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Verilog-Implementation)
  - [Magic‐1 Emulator Technical Information (no GUI version)](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-Emulator-Technical-Information-(no-GUI-version))
  - [Magic‐1 CPU Instruction Set Overview](https://github.com/retrotruestory/M1DEV/wiki/Magic%E2%80%901-CPU-Instruction-Set-Overview)