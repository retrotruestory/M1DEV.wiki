The key things of interest are:

* workspace/M1Dev/root -> this is the Minix source code / Minix build
* workspace/M1Dev/lcc -> my retargeted LCC C compiler
* workspace/M1Dev/PromData/LastUsed -> microcode eprom images
* workspace/M1Dev/bin -> linux binaries for the cross tools also There you can find the assembler (m1_as), linker (m1_ld), etc.
* workspace/non_minix folder has the boot code (bootloader) and the original pre-minix monitor program.

Doing a top-level "make" should build everything.  <br>
However, I probably have a few hard-coded paths in some portions of the makefiles.  <br>
On my machine, the path is: /usr/home/buzbee/workspace <br>
<br><br>
From a new Ubuntu install, you will need to get gcc, flex, bison and some other tools that I've forgotten about. <br> 
The top-level make will yield many warnings  which you can ignore, but will fail if some tools are missing.


