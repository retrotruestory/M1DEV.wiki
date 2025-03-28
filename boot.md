
## Magic-1 Architecture Key Insights

From the documentation, I now understand that:

1. **Boot Process**:
   - Starts at 0x0000 in supervisor mode with paging disabled
   - Memory map with paging disabled: 64K device space with overlapping ROM/RAM
   - First 32K (0x0000-0x3FFF): Overlapping EPROM and SRAM (selectable via switch)
   - 0x4000-0x7FFF: Always SRAM
   - 0xFF80-0xFFFF: Memory-mapped I/O devices

2. **Memory-Mapped I/O**:
   - 0xFFF0-0xFFFF: UART #0
   - 0xFFE0-0xFFEF: UART #1
   - 0xFFD0-0xFFDF: Real-time clock
   - 0xFFC0-0xFFCF: 2-digit hex display
   - 0xFFB0-0xFFBF: IDE interface
   - 0xFFA0-0xFFAF: Front panel switch block

3. **Booting Sequence**:
   - Bootloader loads and initializes paging
   - Then loads "Milo" (Minix Loader) or monitor
   - Milo loads Minix from disk

## IDE Controller - CF Card Boot Support

Let's complete the IDE controller to support booting from CF card images (focused on Sector 2 where the image table is stored):

```cpp
bool IDEController::initialize() {
    // Reset all registers
    reset();
    
    // Initialize status
    statusRegister = IDE_STATUS_RDY;
    
    return true;
}

void IDEController::reset() {
    // Reset all registers
    dataRegister = 0;
    errorRegister = 0;
    sectorCountRegister = 1;  // Default to 1 sector for read/write
    sectorNumberRegister = 1;
    cylinderLowRegister = 0;
    cylinderHighRegister = 0;
    driveHeadRegister = 0;
    statusRegister = IDE_STATUS_RDY;
    commandRegister = 0;
    controlRegister = 0;
    
    // Reset internal state
    interruptsEnabled = true;
    selectedDrive = 0;  // Default to master
    currentCommand = 0;
    commandInProgress = false;
    dataIndex = 0;
    sectorBuffer.clear();
    
    // Reset both drives if present
    if (masterDrive) {
        // Generate reset signal to drive
        statusRegister |= IDE_STATUS_BSY;
        QThread::msleep(1);  // Brief delay for reset
        statusRegister &= ~IDE_STATUS_BSY;
    }
    
    if (slaveDrive) {
        // Similar reset for slave drive
        statusRegister |= IDE_STATUS_BSY;
        QThread::msleep(1);
        statusRegister &= ~IDE_STATUS_BSY;
    }
}

uint8_t IDEController::read(uint16_t address) {
    uint16_t regOffset = address - baseAddress;
    
    // Get the current drive
    IDEDrive* drive = getCurrentDrive();
    
    // Process register read based on offset
    switch (regOffset) {
        case IDE_DATA:
            // If command is in progress and there's data to read
            if (commandInProgress && !sectorBuffer.empty() && dataIndex < sectorBuffer.size()) {
                uint16_t value = (sectorBuffer[dataIndex] | (sectorBuffer[dataIndex + 1] << 8));
                dataIndex += 2;
                
                // Check if we've read all the data
                if (dataIndex >= sectorBuffer.size()) {
                    commandInProgress = false;
                    statusRegister &= ~IDE_STATUS_DRQ;  // Clear data request
                    statusRegister |= IDE_STATUS_RDY;   // Set ready
                }
                
                return value & 0xFF; // Return low byte of data register
            }
            return dataRegister & 0xFF;
            
        case IDE_DATA + 1:
            return (dataRegister >> 8) & 0xFF; // Return high byte of data register
            
        case IDE_ERR:
            return errorRegister;
            
        case IDE_SEC_CNT:
            return sectorCountRegister;
            
        case IDE_SECTOR:
            return sectorNumberRegister;
            
        case IDE_CYL_LSB:
            return cylinderLowRegister;
            
        case IDE_CYL_MSB:
            return cylinderHighRegister;
            
        case IDE_HEAD:
            return driveHeadRegister;
            
        case IDE_STATUS:
            // Reading status clears any pending interrupt
            if (interruptsEnabled) {
                emit interruptRequest(0xFF); // Clear interrupt (value doesn't matter)
            }
            return statusRegister;
            
        case IDE_ASTATUS:
            // Alternate status doesn't clear interrupts
            return statusRegister;
            
        default:
            qDebug() << "IDE: Reading from unknown register offset" << regOffset;
            return 0xFF;
    }
}

void IDEController::write(uint16_t address, uint8_t value) {
    uint16_t regOffset = address - baseAddress;
    
    // Get the current drive
    IDEDrive* drive = getCurrentDrive();
    
    // Check if a command is in progress - only certain registers can be written
    if (commandInProgress && 
        regOffset != IDE_DATA && 
        regOffset != IDE_DATA + 1 && 
        regOffset != IDE_CONTROL) {
        qDebug() << "IDE: Cannot write to register" << regOffset << "while command is in progress";
        return;
    }
    
    // Process register write based on offset
    switch (regOffset) {
        case IDE_DATA:
            dataRegister = (dataRegister & 0xFF00) | value;
            
            // If write command is in progress
            if (commandInProgress && currentCommand == IDE_CMD_WRITE && 
                statusRegister & IDE_STATUS_DRQ) {
                // Add byte to sector buffer
                if (dataIndex < sectorBuffer.size()) {
                    sectorBuffer[dataIndex++] = value;
                }
                
                // Check if we have all the data for the sector
                if (dataIndex >= sectorBuffer.size()) {
                    // Write the sector to disk
                    uint32_t lba = getCurrentLBA();
                    if (drive && drive->writeSector(lba, sectorBuffer.data())) {
                        // Success
                        sectorCountRegister--;
                        if (sectorCountRegister == 0) {
                            // All sectors written
                            commandInProgress = false;
                            statusRegister &= ~IDE_STATUS_DRQ;
                            statusRegister |= IDE_STATUS_RDY;
                            
                            // Signal interrupt if enabled
                            if (interruptsEnabled) {
                                emit interruptRequest(getIRQLine());
                            }
                        } else {
                            // More sectors to write
                            // Increment LBA or CHS
                            incrementSector();
                            
                            // Reset buffer for next sector
                            dataIndex = 0;
                            
                            // Signal interrupt if enabled
                            if (interruptsEnabled) {
                                emit interruptRequest(getIRQLine());
                            }
                        }
                    } else {
                        // Write failed
                        errorRegister |= IDE_ERR_ABRT;
                        statusRegister |= IDE_STATUS_ERR;
                        statusRegister &= ~IDE_STATUS_DRQ;
                        statusRegister |= IDE_STATUS_RDY;
                        commandInProgress = false;
                        
                        // Signal interrupt if enabled
                        if (interruptsEnabled) {
                            emit interruptRequest(getIRQLine());
                        }
                    }
                }
            }
            break;
            
        case IDE_DATA + 1:
            dataRegister = (dataRegister & 0x00FF) | (value << 8);
            break;
            
        case IDE_FEATURE:
            // Feature register - not used for basic operations
            break;
            
        case IDE_SEC_CNT:
            sectorCountRegister = value;
            break;
            
        case IDE_SECTOR:
            sectorNumberRegister = value;
            break;
            
        case IDE_CYL_LSB:
            cylinderLowRegister = value;
            break;
            
        case IDE_CYL_MSB:
            cylinderHighRegister = value;
            break;
            
        case IDE_HEAD:
            driveHeadRegister = value;
            // Update selected drive
            selectedDrive = (value & IDE_SLAVE_DEV) ? 1 : 0;
            break;
            
        case IDE_COMMAND:
            // Execute new command
            commandRegister = value;
            executeCommand(value);
            break;
            
        case IDE_CONTROL:
            controlRegister = value;
            // Update interrupt enable status
            interruptsEnabled = !(value & IDE_DISABLE_INTERRUPTS);
            
            // If reset bit set, reset controller
            if (value & 0x04) {
                reset();
            }
            break;
            
        default:
            qDebug() << "IDE: Writing to unknown register offset" << regOffset;
            break;
    }
}

void IDEController::executeCommand(uint8_t command) {
    IDEDrive* drive = getCurrentDrive();
    
    if (!drive) {
        // No drive selected
        errorRegister = IDE_ERR_ABRT;
        statusRegister |= IDE_STATUS_ERR;
        statusRegister &= ~IDE_STATUS_BSY;
        statusRegister |= IDE_STATUS_RDY;
        
        // Signal interrupt if enabled
        if (interruptsEnabled) {
            emit interruptRequest(getIRQLine());
        }
        return;
    }
    
    // Set busy flag
    statusRegister |= IDE_STATUS_BSY;
    statusRegister &= ~IDE_STATUS_RDY;
    
    // Some commands need to process drive state before setting registers
    switch (command) {
        case IDE_CMD_ID:
            // Identify Drive command
            qDebug() << "IDE: Executing IDENTIFY DRIVE command";
            
            // Set command in progress
            currentCommand = command;
            commandInProgress = true;
            
            // Prepare sector buffer for identify data
            sectorBuffer.resize(512);
            if (drive->identify(sectorBuffer.data())) {
                // Success - drive identified
                dataIndex = 0;
                
                // Clear error, set data request
                errorRegister = 0;
                statusRegister &= ~IDE_STATUS_ERR;
                statusRegister &= ~IDE_STATUS_BSY;
                statusRegister |= IDE_STATUS_DRQ;
                statusRegister |= IDE_STATUS_RDY;
            } else {
                // Failed to identify drive
                errorRegister = IDE_ERR_ABRT;
                statusRegister |= IDE_STATUS_ERR;
                statusRegister &= ~IDE_STATUS_BSY;
                statusRegister |= IDE_STATUS_RDY;
                commandInProgress = false;
            }
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
            
        case IDE_CMD_READ:
            // Read Sectors command
            qDebug() << "IDE: Executing READ SECTORS command";
            
            // Set command in progress
            currentCommand = command;
            commandInProgress = true;
            
            // Get LBA or CHS
            uint32_t lba = getCurrentLBA();
            
            // Prepare sector buffer for read
            sectorBuffer.resize(512);
            if (drive->readSector(lba, sectorBuffer.data())) {
                // Success - sector read
                dataIndex = 0;
                
                // Clear error, set data request
                errorRegister = 0;
                statusRegister &= ~IDE_STATUS_ERR;
                statusRegister &= ~IDE_STATUS_BSY;
                statusRegister |= IDE_STATUS_DRQ;
                statusRegister |= IDE_STATUS_RDY;
                
                // Visual indication
                emit diskActivity(selectedDrive, false);
            } else {
                // Failed to read sector
                errorRegister = IDE_ERR_UNC;
                statusRegister |= IDE_STATUS_ERR;
                statusRegister &= ~IDE_STATUS_BSY;
                statusRegister |= IDE_STATUS_RDY;
                commandInProgress = false;
            }
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
            
        case IDE_CMD_WRITE:
            // Write Sectors command
            qDebug() << "IDE: Executing WRITE SECTORS command";
            
            // Set command in progress
            currentCommand = command;
            commandInProgress = true;
            
            // Prepare sector buffer for write
            sectorBuffer.resize(512);
            dataIndex = 0;
            
            // Set data request flag to indicate we're ready for data
            errorRegister = 0;
            statusRegister &= ~IDE_STATUS_ERR;
            statusRegister &= ~IDE_STATUS_BSY;
            statusRegister |= IDE_STATUS_DRQ;
            statusRegister |= IDE_STATUS_RDY;
            
            // Visual indication
            emit diskActivity(selectedDrive, true);
            
            // No interrupt here - we'll generate one after data is received
            break;
            
        case IDE_CMD_RECAL:
            // Recalibrate Drive command - just reset error and return ready
            qDebug() << "IDE: Executing RECALIBRATE command";
            errorRegister = 0;
            statusRegister &= ~IDE_STATUS_ERR;
            statusRegister &= ~IDE_STATUS_BSY;
            statusRegister |= IDE_STATUS_RDY;
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
            
        case IDE_CMD_DIAG:
            // Execute Drive Diagnostic command - just reset error and return ready
            qDebug() << "IDE: Executing DIAGNOSTIC command";
            errorRegister = 0x01;  // No error
            statusRegister &= ~IDE_STATUS_ERR;
            statusRegister &= ~IDE_STATUS_BSY;
            statusRegister |= IDE_STATUS_RDY;
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
            
        case IDE_CMD_INIT:
            // Initialize Drive Parameters command - accept whatever was in the registers
            qDebug() << "IDE: Executing INITIALIZE PARAMETERS command";
            errorRegister = 0;
            statusRegister &= ~IDE_STATUS_ERR;
            statusRegister &= ~IDE_STATUS_BSY;
            statusRegister |= IDE_STATUS_RDY;
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
            
        default:
            // Unknown or unsupported command
            qDebug() << "IDE: Unknown command" << QString::number(command, 16);
            errorRegister = IDE_ERR_ABRT;
            statusRegister |= IDE_STATUS_ERR;
            statusRegister &= ~IDE_STATUS_BSY;
            statusRegister |= IDE_STATUS_RDY;
            
            // Signal interrupt if enabled
            if (interruptsEnabled) {
                emit interruptRequest(getIRQLine());
            }
            break;
    }
}

uint32_t IDEController::getCurrentLBA() {
    // Check if LBA mode is set in drive/head register
    if (driveHeadRegister & 0x40) {
        // LBA mode - combine sector, cylinder and head bits into LBA
        return ((driveHeadRegister & 0x0F) << 24) |
               ((cylinderHighRegister) << 16) |
               ((cylinderLowRegister) << 8) |
               sectorNumberRegister;
    } else {
        // CHS mode - calculate LBA from CHS
        uint16_t cylinder = (cylinderHighRegister << 8) | cylinderLowRegister;
        uint8_t head = driveHeadRegister & 0x0F;
        uint8_t sector = sectorNumberRegister;
        
        // Get drive geometry
        IDEDrive* drive = getCurrentDrive();
        if (!drive) return 0;
        
        // Convert CHS to LBA
        return ((cylinder * drive->getHeads() + head) * drive->getSectors()) + sector - 1;
    }
}

void IDEController::incrementSector() {
    // Increment sector number for multi-sector operations
    if (driveHeadRegister & 0x40) {
        // LBA mode - simply increment sector number
        if (++sectorNumberRegister == 0) {
            if (++cylinderLowRegister == 0) {
                if (++cylinderHighRegister == 0) {
                    driveHeadRegister = (driveHeadRegister & 0xF0) | ((driveHeadRegister + 1) & 0x0F);
                }
            }
        }
    } else {
        // CHS mode - increment with awareness of drive geometry
        IDEDrive* drive = getCurrentDrive();
        if (!drive) return;
        
        if (++sectorNumberRegister > drive->getSectors()) {
            sectorNumberRegister = 1;
            if (++driveHeadRegister > drive->getHeads()) {
                driveHeadRegister = 0;
                uint16_t cylinder = (cylinderHighRegister << 8) | cylinderLowRegister;
                cylinder++;
                cylinderLowRegister = cylinder & 0xFF;
                cylinderHighRegister = (cylinder >> 8) & 0xFF;
            }
        }
    }
}

IDEDrive* IDEController::getCurrentDrive() {
    return (selectedDrive == 0) ? masterDrive.get() : slaveDrive.get();
}

bool IDEController::attachDrive(int driveIndex, const std::string& imagePath) {
    try {
        if (driveIndex == 0) {
            // Master drive
            masterDrive = std::make_unique<IDEDrive>(imagePath, true);
            return masterDrive->isPresent();
        } else if (driveIndex == 1) {
            // Slave drive
            slaveDrive = std::make_unique<IDEDrive>(imagePath, false);
            return slaveDrive->isPresent();
        }
    } catch (const std::exception& e) {
        qCritical() << "Failed to attach drive" << driveIndex << ":" << e.what();
    }
    return false;
}
```

## Boot ROM Implementation

Let's now implement the boot ROM to correctly initialize the system and start the boot process:

```cpp
#ifndef BOOT_ROM_H
#define BOOT_ROM_H

#include <cstdint>
#include <string>
#include <vector>
#include <memory>

class Memory;
class CPU;

class BootROM {
public:
    BootROM(std::shared_ptr<Memory> memory, std::shared_ptr<CPU> cpu);
    ~BootROM();
    
    // Load the boot ROM into memory
    bool loadROM(const std::string& filename);
    
    // Generate a simple boot ROM for testing
    bool generateTestROM();
    
private:
    std::shared_ptr<Memory> memory;
    std::shared_ptr<CPU> cpu;
    std::vector<uint8_t> romData;
    
    // Internal helper methods
    bool loadROMFromFile(const std::string& filename);
    void createSimpleBootLoader();
};

#endif // BOOT_ROM_H
```

```cpp
#include "boot_rom.h"
#include "memory.h"
#include "cpu.h"
#include <fstream>
#include <iostream>

BootROM::BootROM(std::shared_ptr<Memory> memory, std::shared_ptr<CPU> cpu)
    : memory(memory), cpu(cpu) {
}

BootROM::~BootROM() {
}

bool BootROM::loadROM(const std::string& filename) {
    return loadROMFromFile(filename);
}

bool BootROM::generateTestROM() {
    createSimpleBootLoader();
    
    // Load the test ROM into memory at address 0x0000
    if (memory) {
        for (size_t i = 0; i < romData.size(); ++i) {
            memory->write8(static_cast<uint16_t>(i), romData[i]);
        }
        return true;
    }
    return false;
}

bool BootROM::loadROMFromFile(const std::string& filename) {
    std::ifstream file(filename, std::ios::binary);
    if (!file) {
        std::cerr << "Failed to open ROM file: " << filename << std::endl;
        return false;
    }
    
    // Get the file size
    file.seekg(0, std::ios::end);
    std::streamsize size = file.tellg();
    file.seekg(0, std::ios::beg);
    
    // Resize the ROM data buffer
    romData.resize(size);
    
    // Read the file
    if (!file.read(reinterpret_cast<char*>(romData.data()), size)) {
        std::cerr << "Failed to read ROM file: " << filename << std::endl;
        return false;
    }
    
    // Load the ROM into memory at address 0x0000
    if (memory) {
        for (size_t i = 0; i < romData.size(); ++i) {
            if (i < 0x4000) { // Only load into ROM area (0x0000-0x3FFF)
                memory->write8(static_cast<uint16_t>(i), romData[i]);
            }
        }
        return true;
    }
    
    return false;
}

void BootROM::createSimpleBootLoader() {
    // Create a minimal boot sequence that initializes the hardware 
    // and reads sector 2 from the disk to find the image table
    
    // Based on the documentation, replicating basic bootloader behavior
    romData = {
        // Interrupt vector table
        0x8B, 0x20,       // sbr +32         ; Branch over interrupt vector
        0x00, 0x00,       // defw 0x0000     ; IRQ5 (RTC)
        0x00, 0x00,       // defw 0x0000     ; IRQ4 (unassigned)
        0x00, 0x00,       // defw 0x0000     ; IRQ3 (UART0)
        0x00, 0x00,       // defw 0x0000     ; IRQ2 (UART1)
        0x00, 0x00,       // defw 0x0000     ; IRQ1 (IDE)
        0x00, 0x00,       // defw 0x0000     ; IRQ0 (unassigned)
        0x00, 0x00,       // defw 0x0000     ; DMA req
        0x00, 0x00,       // defw 0x0000     ; SYSCALL
        0x00, 0x00,       // defw 0x0000     ; 0x9
        0x00, 0x00,       // defw 0x0000     ; Overflow trap
        0x00, 0x00,       // defw 0x0000     ; Privilege violation
        0x00, 0x00,       // defw 0x0000     ; Breakpoint
        0x00, 0x00,       // defw 0x0000     ; Non-writeable page
        0x00, 0x00,       // defw 0x0000     ; Page not present
        0x00, 0x00,       // defw 0x0000     ; 0xF
        
        // Initialization code
        0x90, 0x00, 0x00, // ld.16 a,0x0000  ; Clear A
        0xD0,             // copy msw,a      ; Set MSW (interrupts off, system mode)
        0x90, 0x80, 0x00, // ld.16 a,0x8000  ; Stack address
        0xD1,             // copy sp,a       ; Set stack pointer
        0x90, 0x00, 0x00, // ld.16 a,0x0000  ; Data pointer base
        0xD2,             // copy dp,a       ; Set data pointer
        
        // Initialize UART
        0x90, 0xFF, 0xF0, // ld.16 a,0xFFF0  ; UART0 base address
        0x91, 0x80,       // ld.8 a,0x80     ; DLAB=1
        0xD7, 0x03,       // st.8 a,(0x03)   ; Set DLAB in LCR
        0x91, 0x0C,       // ld.8 a,0x0C     ; Divisor for 9600 baud
        0xD7, 0x00,       // st.8 a,(0x00)   ; Set divisor LSB
        0x91, 0x00,       // ld.8 a,0x00
        0xD7, 0x01,       // st.8 a,(0x01)   ; Set divisor MSB
        0x91, 0x03,       // ld.8 a,0x03     ; 8N1, DLAB=0
        0xD7, 0x03,       // st.8 a,(0x03)   ; Set LCR
        
        // Initialize IDE controller
        0x90, 0xFF, 0xB0, // ld.16 a,0xFFB0  ; IDE base address
        0x91, 0x04,       // ld.8 a,0x04     ; Reset command
        0xD7, 0x07,       // st.8 a,(0x07)   ; Send reset command
        
        // Wait loop (simple delay)
        0x90, 0x10, 0x00, // ld.16 a,0x1000  ; Delay count
        0x41,             // dec a           ; Decrement
        0x22, 0xFC,       // brnz -4         ; Loop until zero
        
        // Select master drive
        0x91, 0xE0,       // ld.8 a,0xE0     ; LBA mode, master drive
        0xD7, 0x06,       // st.8 a,(0x06)   ; Write to drive select register
        
        // Read sector 2 (image table)
        0x91, 0x01,       // ld.8 a,0x01     ; Read 1 sector
        0xD7, 0x02,       // st.8 a,(0x02)   ; Set sector count
        0x91, 0x02,       // ld.8 a,0x02     ; LBA low (sector 2)
        0xD7, 0x03,       // st.8 a,(0x03)   ; Set LBA low
        0x91, 0x00,       // ld.8 a,0x00     ; LBA mid
        0xD7, 0x04,       // st.8 a,(0x04)   ; Set LBA mid
        0x91, 0x00,       // ld.8 a,0x00     ; LBA high
        0xD7, 0x05,       // st.8 a,(0x05)   ; Set LBA high
        0x91, 0x20,       // ld.8 a,0x20     ; READ SECTORS command
        0xD7, 0x07,       // st.8 a,(0x07)   ; Execute command
        
        // Display "Magic-1" on UART
        0x90, 0x00, 0x80, // ld.16 a,0x0080  ; Address of message
        0x91, 0x4D,       // ld.8 a,'M'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x61,       // ld.8 a,'a'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x67,       // ld.8 a,'g'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x69,       // ld.8 a,'i'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x63,       // ld.8 a,'c'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x2D,       // ld.8 a,'-'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x31,       // ld.8 a,'1'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x0D,       // ld.8 a,'\r'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        0x91, 0x0A,       // ld.8 a,'\n'
        0xD7, 0xF0,       // st.8 a,(0xFFF0) ; Output to UART
        
        // Stop execution
        0x00              // halt            ; Stop execution
    };
}
```

## Integrating Components in the Main Emulator Class

Now let's create an `Emulator` class to tie everything together:

```cpp
#ifndef EMULATOR_H
#define EMULATOR_H

#include <QObject>
#include <memory>
#include <string>
#include <vector>

class CPU;
class Memory;
class BootROM;
class UART;
class RTC;
class IDEController;
class DeviceManager;

class Emulator : public QObject {
    Q_OBJECT
    
public:
    explicit Emulator(QObject* parent = nullptr);
    ~Emulator();
    
    // Initialize the emulator
    bool initialize();
    
    // Load ROM file
    bool loadROM(const std::string& filename);
    
    // Attach IDE/CF disk image
    bool attachDiskImage(int drive, const std::string& filename);
    
    // Run/stop emulation
    void start();
    void stop();
    void pause();
    bool isPaused() const;
    
    // Step execution by one instruction
    void step();
    
    // Reset the emulator
    void reset();
    
    // Get components
    std::shared_ptr<CPU> getCPU() const { return cpu; }
    std::shared_ptr<Memory> getMemory() const { return memory; }
    UART* getUART() const { return uart; }
    RTC* getRTC() const { return rtc; }
    IDEController* getIDEController() const { return ideController; }
    
signals:
    void emulationStarted();
    void emulationStopped();
    void emulationPaused();
    void cpuStateChanged();
    void memoryChanged(uint16_t address, uint16_t size);

private slots:
    void onUpdateTimer();
    
private:
    // Core components
    std::shared_ptr<Memory> memory;
    std::shared_ptr<CPU> cpu;
    std::unique_ptr<BootROM> bootROM;
    
    // Devices
    DeviceManager* deviceManager;
    UART* uart;
    RTC* rtc;
    IDEController* ideController;
    
    // Emulation state
    bool running;
    bool paused;
    
    // Timer for updates
    int timerID;
    
    // Settings
    int cpuSpeed; // Instructions per update
};

#endif // EMULATOR_H
```

```cpp
#include "emulator.h"
#include "core/cpu.h"
#include "core/memory.h"
#include "core/boot_rom.h"
#include "devices/uart.h"
#include "devices/rtc.h"
#include "devices/ide_controller.h"
#include "devices/device_manager.h"
#include <QTimer>
#include <QDateTime>
#include <iostream>

Emulator::Emulator(QObject* parent)
    : QObject(parent),
      running(false),
      paused(false),
      timerID(0),
      cpuSpeed(1000) // Default to 1000 instructions per update
{
}

Emulator::~Emulator()
{
    stop();
}

bool Emulator::initialize()
{
    try {
        // Create memory
        memory = std::make_shared<Memory>();
        if (!memory->initialize(64 * 1024)) { // 64KB memory space
            std::cerr << "Failed to initialize memory" << std::endl;
            return false;
        }
        
        // Create device manager
        deviceManager = new DeviceManager(this);
        memory->setDeviceManager(deviceManager);
        
        // Create CPU
        cpu = std::make_shared<CPU>(memory);
        if (!cpu) {
            std::// filepath: /home/buzbee/workspace/M1Dev/M1emu/src/emulator.cpp
#include "emulator.h"
#include "core/cpu.h"
#include "core/memory.h"
#include "core/boot_rom.h"
#include "devices/uart.h"
#include "devices/rtc.h"
#include "devices/ide_controller.h"
#include "devices/device_manager.h"
#include <QTimer>
#include <QDateTime>
#include <iostream>

Emulator::Emulator(QObject* parent)
    : QObject(parent),
      running(false),
      paused(false),
      timerID(0),
      cpuSpeed(1000) // Default to 1000 instructions per update
{
}

Emulator::~Emulator()
{
    stop();
}

bool Emulator::initialize()
{
    try {
        // Create memory
        memory = std::make_shared<Memory>();
        if (!memory->initialize(64 * 1024)) { // 64KB memory space
            std::cerr << "Failed to initialize memory" << std::endl;
            return false;
        }
        
        // Create device manager
        deviceManager = new DeviceManager(this);
        memory->setDeviceManager(deviceManager);
        
        // Create CPU
        cpu = std::make_shared<CPU>(memory);
        if (!cpu) {
            std::