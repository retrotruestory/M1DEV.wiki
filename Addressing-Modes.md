Addressing Modes

Ignoring some special-purpose instructions, the Accumulator (register A) is the source and destination of all unary operations, and destination and source 1 of binary operations with a memory operand or register B serving as source 2.  Both register A and register B may be the source or target registers for memory operations and memory adress generation operations.

The available memory addressing modes are:
-	Register Indirect with offset - uint8(A) and uint8(B)
-	Frame local with offset - uint8(SP) and uint16(SP)
-	Global with offset - uint16(DP)
-	Immediate - (PC++)
-	Push - (--SP)
-	Pop - (SP++)

Note that an emphasis is placed on base-relative addressing, and that absolute addressing is available only by first loading an immediate into a base register. The intent here is to encourage position independent code.  My expectation is that most  global variable addressing will be done relative to DP, and locals relative to SP.  Further towards the aim of position-independent code, all direct branching is PC-relative.