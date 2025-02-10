9/15/2004 By Bill Buzbee

First "MIPS" rating is in: I just got the old Dhrystone (1.1) benchmark running, and it reported Magic-1 at 178 dhrystones/second, which computes to 0.11 MIPS (normalized against a Vax 11/780's score of 1560).   One oddity is that when I ran it with both fast and slow clocks, I got the same score. This doesn't really surprise me - my bios code is constantly flipping between fast and slow clock speeds, and I bet somewhere I'm not setting it back properly.  So, I'm not sure whether that score corresponds to a 1.2 Mhz clock or a 2.4 Mhz clock (probably the latter).  For what it's worth, here's Magic-1's score in context:

    -	Apple IIe, 1.02 Mhz 65C02 - 37 dhrystones/second
    -	CPM 2.5Mhz Z-80 - 91 dhrystones/second
    -	Magic-1 2.4 Mhz - 178 dhrystones/second
    -	IBM PC/XT 4.77 Mhz 8088 - 259 dhrystones/second
    -	PDP-11/34A, Unix V7 - 406 dhrystones/second

Note that it's totally unfair to compare against these old machines for several reasons.  First, although my C compiler isn't optimizing, it likely does better than the ones used to compile dhrystone for the early machines.  Second, my SRAM is much faster (70ns) than what would have been commonly available on the Apple, CMP and PC/XT in the early 80's.  As a result, M-1's instructions don't have any need for wait states.  And finally, I designed M-1's ISA with a C compiler in mind.

On the other hand, I haven't even begun serious compiler tuning.  I'll bet I can at least double Magic-1's score by tweaking the compiler and pushing up the clock a bit.

I've left the dhrystone image in Magic1's process table, so it can be run by telnetting to Magic-1, selecting the "x" (eXecute) command and then process table slot 0.  It takes about half a minute to complete 5000 iterations.