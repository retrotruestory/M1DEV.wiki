The key things of interest are:

* workspace/M1Dev/root -> this is the Minix source code / Minix build
* workspace/M1Dev/lcc -> my retargeted LCC C compiler
* workspace/M1Dev/PromData/LastUsed -> microcode eprom images
* workspace/M1Dev/bin -> linux binaries for the cross tools also There you can find the assembler (m1_as), linker (m1_ld), etc.
* workspace/non_minix folder has the boot code (bootloader) and the original pre-minix monitor program.
* The Minix build is in workspace/M1Dev/root

Doing a top-level "make" should build everything.  However, I probably have a few hard-coded paths in some portions of the makefiles.  
On my machine, the path is: /usr/home/buzbee/workspace