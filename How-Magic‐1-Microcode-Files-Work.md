# Magic-1 Microcode System Analysis and Implementation

After analyzing the provided files, I can see how microcode is generated and loaded in the Magic-1 system. This information will help us implement the correct mechanism for loading microcode in our emulator.

## How Magic-1 Microcode Files Work

The Magic-1 microcode system operates through several steps:

1. **Source Microcode**: The authoritative source is microcode.htm (or processed.txt), containing human-readable microcode.

2. **Generation Process**:
   - gen_files.pl (or regen_files.pl) processes this source to generate:
     - `mcode.h`: Contains the microcode structure definition
     - `mcode.c`: Contains the microcode array
     - `mcdefs.h`: Contains constants and macros
     - `prombits.h`: Contains raw microcode bit patterns

3. **Conversion to HEX Files**:
   - intel_hex_promdata.c reads the microcode structure and produces 5 Intel HEX files:
     - `prom0.hex` through `prom4.hex`
   - Each PROM file represents one "slice" of the 40-bit wide microinstruction

4. **Microcode Structure**:
   - Each microinstruction is 40 bits wide, split across 5 PROMs
   - The structure includes fields like `next`, `latch`, `e_l`, `e_r`, etc.
   - These control CPU operations like register transfers, ALU functions, etc.

## Implementation for Our Emulator

To correctly load these microcode files into our emulator:

### 1. Update the Intel HEX Loader

```cpp
bool MicrocodeLoader::loadHexFile(std::ifstream& file) {
    std::cout << "Loading Intel HEX format microcode file..." << std::endl;
    
    // Initialize microcode with zeros
    microcode.clear();
    microcode.resize(MAX_MICROCODE_SIZE, 0);
    
    std::string line;
    Address maxAddr = 0;
    
    while (std::getline(file, line)) {
        // Skip empty lines
        if (line.empty()) continue;
        
        // Check for valid Intel HEX record
        if (line[0] != ':') {
            lastError = "Invalid Intel HEX format - line doesn't start with ':'";
            return false;
        }
        
        // Parse the record
        int byteCount = std::stoi(line.substr(1, 2), nullptr, 16);
        int address = std::stoi(line.substr(3, 4), nullptr, 16);
        int recordType = std::stoi(line.substr(7, 2), nullptr, 16);
        
        // End of file marker
        if (recordType == 1) break;
        
        // Only handle data records (type 0)
        if (recordType == 0 && byteCount > 0) {
            for (int i = 0; i < byteCount; i++) {
                int dataOffset = 9 + i * 2;
                if (dataOffset + 2 > line.length()) {
                    lastError = "Invalid Intel HEX format - data truncated";
                    return false;
                }
                
                Byte value = std::stoi(line.substr(dataOffset, 2), nullptr, 16);
                Address addr = address + i;
                
                // Update max address
                if (addr > maxAddr) maxAddr = addr;
                
                // Store the byte in microcode
                if (addr < MAX_MICROCODE_SIZE) {
                    microcode[addr] = value;
                }
            }
        }
    }
    
    // Resize microcode to actual size
    if (maxAddr + 1 < microcode.size()) {
        microcode.resize(maxAddr + 1);
    }
    
    return true;
}
```

### 2. Update the loadFromFile Method

```cpp
bool MicrocodeLoader::loadFromFile(const std::string& filename, int architecture) {
    std::ifstream file(filename, std::ios::binary);
    if (!file) {
        lastError = "Failed to open file: " + filename;
        return false;
    }
    
    // Determine file type based on extension
    std::string extension = filename.substr(filename.find_last_of('.') + 1);
    std::transform(extension.begin(), extension.end(), extension.begin(), 
                  [](unsigned char c) { return std::tolower(c); });
    
    bool success = false;
    
    if (extension == "hex") {
        // Intel HEX format
        success = loadHexFile(file);
    } else if (extension == "bin") {
        // Binary format
        success = loadBinaryFile(file);
    } else {
        // Try to detect format based on content
        // Check first character for Intel HEX format (':')
        char firstChar;
        file.get(firstChar);
        file.seekg(0);
        
        if (firstChar == ':') {
            success = loadHexFile(file);
        } else {
            success = loadBinaryFile(file);
        }
    }
    
    if (success) {
        // Store the microcode in the appropriate architecture
        if (microcodeData.size() <= static_cast<size_t>(architecture)) {
            microcodeData.resize(architecture + 1);
        }
        microcodeData[architecture] = microcode;
        fileLoaded[architecture % fileLoaded.size()] = true;
        this->architecture = architecture;
        loaded = true;
    }
    
    return success;
}
```

### 3. Update Microcode Merging for Multiple PROM Files

```cpp
bool MicrocodeLoader::loadMicrocodeSet(const std::vector<std::string>& filenames) {
    // First, verify all files exist
    for (const auto& filename : filenames) {
        std::ifstream test(filename);
        if (!test) {
            lastError = "Failed to open PROM file: " + filename;
            return false;
        }
    }
    
    // Create temporary storage for each PROM
    std::vector<std::vector<Byte>> promData(filenames.size());
    
    // Load each PROM file
    for (size_t i = 0; i < filenames.size(); i++) {
        std::ifstream file(filenames[i], std::ios::binary);
        
        // Determine if it's HEX or binary
        char firstChar;
        file.get(firstChar);
        file.seekg(0);
        
        std::vector<Byte> tempData;
        if (firstChar == ':') {
            // Intel HEX format
            // Load into temporary storage
            std::string line;
            while (std::getline(file, line)) {
                if (line[0] != ':') continue;
                
                int byteCount = std::stoi(line.substr(1, 2), nullptr, 16);
                int address = std::stoi(line.substr(3, 4), nullptr, 16);
                int recordType = std::stoi(line.substr(7, 2), nullptr, 16);
                
                if (recordType == 1) break;  // End of file
                
                if (recordType == 0 && byteCount > 0) {
                    // Extend vector if needed
                    if (address + byteCount > tempData.size()) {
                        tempData.resize(address + byteCount, 0);
                    }
                    
                    for (int j = 0; j < byteCount; j++) {
                        int dataOffset = 9 + j * 2;
                        Byte value = std::stoi(line.substr(dataOffset, 2), nullptr, 16);
                        tempData[address + j] = value;
                    }
                }
            }
        } else {
            // Binary format
            file.seekg(0, std::ios::end);
            size_t fileSize = file.tellg();
            file.seekg(0);
            
            tempData.resize(fileSize);
            file.read(reinterpret_cast<char*>(tempData.data()), fileSize);
        }
        
        promData[i] = tempData;
    }
    
    // Find maximum size
    size_t maxSize = 0;
    for (const auto& prom : promData) {
        maxSize = std::max(maxSize, prom.size());
    }
    
    // Merge PROM data into microcode
    microcode.clear();
    microcode.resize(maxSize * sizeof(MicroInstruction));
    
    // For each microcode word address
    for (size_t addr = 0; addr < maxSize; addr++) {
        // Merge bits from each PROM
        for (size_t prom = 0; prom < promData.size(); prom++) {
            if (addr < promData[prom].size()) {
                // Each PROM contributes one byte to the microcode word
                // Store in little-endian format for the struct to interpret correctly
                microcode[addr * sizeof(MicroInstruction) + prom] = promData[prom][addr];
            }
        }
    }
    
    // Store the merged microcode
    if (microcodeData.size() <= static_cast<size_t>(architecture)) {
        microcodeData.resize(architecture + 1);
    }
    microcodeData[architecture] = microcode;
    
    loaded = true;
    return true;
}
```

### 4. Create a MicroInstruction Structure Matching the Magic-1 Definition

```cpp
// Match the original Magic-1 microcode structure
struct MicroInstruction {
    unsigned next:8;        // Next micro-op to exec
    unsigned latch:4;       // Register latch signal
    unsigned lmar:1;        // Latch MAR
    unsigned lmdrlo:1;      // Latch MDR(lo) from dbus
    unsigned lmdrhi:1;      // Latch MDR(hi) from dbus
    unsigned emdrlo:1;      // Drive dbus with MDR(lo)
    unsigned emdrhi:1;      // Drive dbus with MDR(hi)
    unsigned priv:1;        // Priviliged instruction
    unsigned lmode:1;       // Latch (M)ode bit in MSW
    unsigned lpaging:1;     // Latch (P)aging enable bit in MSW
    unsigned misc:4;        // Control signals
    unsigned e_l:4;         // Enable L bus
    unsigned e_r:2;         // Enable R bus
    unsigned immval:2;      // Immediate value
    unsigned aluop_size:1;  // 0x0 -> 16 bits, 0x1 -> 8 bits
    unsigned aluop:2;       // Which ALU operation to perform
    unsigned carry:1;       // Carry input to ALU
    unsigned l_size:1;      // Latch size
    unsigned br_sense:1;    // Branch sense
    unsigned user_ptb:1;    // User page table base override
    unsigned code_ptb:1;    // Code/data region selection
};
```

### 5. Fix the Register/Flag Issues in CPU Test

For the issues in `test_cpu.cpp`, we need to add the missing register and flag enum values:

```cpp
// In cpu_constants.h

// Register indices enum
enum RegisterIndices {
    REG_R0 = 0,  // Register A
    REG_R1 = 1,  // Register B
    REG_R2 = 2,  // Register C
    // ...
    
    // Aliases for easier reference
    A = REG_R0,
    B = REG_R1,
    C = REG_R2,
    PC = REG_PC,
    SP = REG_SP
};

// Flag bits enum
enum FlagBits {
    FLAG_ZERO_BIT = 0x01,      // Zero flag
    FLAG_NEGATIVE_BIT = 0x02,  // Negative flag
    FLAG_CARRY_BIT = 0x04,     // Carry flag
    FLAG_OVERFLOW_BIT = 0x08,  // Overflow flag
    
    // Aliases
    ZERO_BIT = FLAG_ZERO_BIT,
    NEGATIVE_BIT = FLAG_NEGATIVE_BIT,
    CARRY_BIT = FLAG_CARRY_BIT,
    OVERFLOW_BIT = FLAG_OVERFLOW_BIT
};

// InterruptType enum
enum class InterruptType {
    RESET = 0,
    NMI = 1,
    IRQ = 2,
    TRAP = 3,
    TIMER = 4  // Add missing TIMER interrupt
};
```

By implementing these changes, your emulator will be able to correctly load and interpret the Magic-1 microcode HEX files, which are the actual files used by the real Magic-1 computer.
