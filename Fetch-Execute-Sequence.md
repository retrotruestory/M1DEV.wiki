Fetch/Execute Sequence

M1 features a single fetch/decode clock cycle, followed by 1 or more execute clock cycles.  A lot goes on in the fetch cycle.  First, note that we assume that the Memory Address Register (MAR) has been loaded with the next instruction address in T-1, and we require that all instructions set up PC for the next one.  Following is a typical instruction fetch/decode/execute cycle, an immediate add of #32 to the accumulator, or "ADD.8 A,#32".  To try to show the sequence of events, I'll tag the steps with [L] for low system clock, [R] for rising edge, [H] for high clock and [F] for falling system clock.

Clock 0
-	[F]  Fetch control signals (microcode address 0x100)  clocked in and start flowing out into the system.
-	[L]  Asynchronous reset clears MDR; memory byte addressed by MAR  and the code page table is read and flows onto DBUS; MAR and an immediate 1 are fed into the ALU and are added and fed to Z bus
-	[R] Memory byte (0x34 - opcode for add.32 a,u8) is clocked into IR; the current microcode instruction's NEXT field of 0xff designates the start of an an instruction decode cycle, which means take the value in the IR as the next microinstruction; current value of  MAR is stored into TPC; incremented MAR is clocked into both PC and MAR (note that on the same edge, MAR's output is clocked into TPC, and MAR gets a new value.  The circuitry should ensure that the edge copying MAR's old value arrives sufficiently before the edge clocking in a new value)
-	[H] The microcode sequencer goes to work, and the various muxes use the value of the IR (the 0x34 byte read from memory) as a direct opcode index into the microcode store.  Microcode address 0x34 is selected and read.

Clock 1
-	 [F] The first microcode instruction for the add.8 a,#32 - address 0x34, is retrieved and the control signals begin flowing out to the system.  This microinstruction will cause an immediate byte to be read and both PC and MAR advanced.
-	[L] Memory byte addressed by MAR and code page table is read (#32 - hex 0x20) from memory and flows onto the DBUS; MAR and an immediate 1 are fed into the ALU and are added and fed to the Z bus
-	[R] The immediate byte, #32, is clocked into the low byte of MDR and the incremented MAR is stored into both PC and MAR.  If no traps are pending, the value of the current microinstruction's NEXT field, 0x10, is or'd with 0x100 to select the next microinstruction to execute.
-	[H] The microcode sequencer goes to work, and the microcode instruction at address 0x110 is read from PROM.

Clock 2
-	[F] The second microcode instruction for the add.8 a,#32 - address 0x110, is fetched and the control signals begin flowing out  to the system.  This microinstruction will cause the contents of the low byte of MDR to be added to the low byte of A and the result stored in the low byte of A.
-	[L] The contents of register A flow onto the L bus, the contents of MDR go to the R bus, the ALU is set for an add, and the results flow onto the Z bus.
-	[R] The contents of the low byte of the Z bus are clocked into the low byte of register A.  The various condition codes are clocked into their appropriate spots in the MSW.  The value of the current microinstruction's NEXT field, 0x00, causes the microcode sequencer to select the output of the priority encoder to choose the next microinstruction.  Assuming no interrupts, the sequencer will return 0x0 and will be or'd with 0x100 to yield 0x100 - the address of the fetch microinstruction.
-	[H] The microcode sequencer goes to work, and the fetch microinstruction at address 0x100 is read from PROM.