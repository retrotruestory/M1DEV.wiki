Visible Registers
-	A - Accumulator.  Can be addressed as 8 or 16 bits.  Implied target of most operations and also used as a general load/store base register and memop operand.
-	B - General load/store base register, plus source operand of alu ops and memops and target of some loads..  
-	C - Special-purpose count register for block moves and variable shifts.
-	MSW.  Alu flags: Carry, Zero, Sign and oVerflow.  Control flags: Mode (0 for supervisor, 1 for user), Paging enable and EI (Enable Interrupts).  Also, following a memory fault, a  status bit, Data,  will appear in the saved MSW describing whether the faulting address was referencing the code or data portion of the page table.
-	DP - Global data pointer.  Most data references are relative to a base.
-	SP - Stack pointer.  Always pushes and pop 16 bits at a time (though doesn't need to be aligned.
-	SSP - Supervisor stack pointer.  Used when in supervisor mode.
-	PC - Program Counter
-	PTB - Base of page table for current process in user mode.  Supervisor mode base is hardwired to 0x0000.  Note that the address refers to the special page table memory - not main memory.