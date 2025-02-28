Based on the analysis of M1Dev directories, here are the main purposes for each subfolder:

### Development Tools
1. **bin/**
   - Cross-development tools binaries
   ```bash
   m1_as    # Assembler
   m1_ld    # Linker
   m1_ar    # Archiver
   m1_nm    # Symbol table reader
   ```

2. **cross_tools/**
   - Source code for tools running on both Linux and Magic-1
   - Binary format definitions
   - System utilities source code

### System Components
3. **PromData/**
   - Microcode and PROM-related files
   ```perl
   # filepath: /PromData/gen_files.pl
   ./gen_files.pl microcode.htm ./Autogen/
   ```
   - Contains PROM programming files (.hex)
   - Microarchitecture documentation

4. **non_minix/**
   - Standalone programs and system monitor
   - Hardware interface code
   - Basic I/O routines

### Development Support
5. **include/**
   - System header files
   - Data structures definitions
   - Common interfaces

6. **lcc/**
   - Modified C compiler for Magic-1
   - Code generators
   - Optimization routines

### Documentation and Testing
7. **docs/**
   - Technical specifications
   - Implementation details
   - Architecture documentation

8. **test-c-progs/**
   - Compiler test programs
   - System functionality tests
   - Example code

### System Files
9. **root/**
   - Target filesystem structure
   - Boot scripts
   - Configuration files

### Archive
10. **UNUSED/**
    - Legacy components
    - Experimental features
    - Outdated code versions

This structure represents a complete development environment for the Magic-1 platform, including compilation tools, linking utilities, and microcode programming capabilities. Each directory serves a specific purpose in the development workflow.

Doing a top-level "make" should build everything.  However, I probably have a few hard-coded paths in some portions of the makefiles.  
On my machine, the path is: /usr/home/buzbee/workspace