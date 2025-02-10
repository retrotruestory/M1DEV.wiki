Doing a top-level "make" should build everything.  <br>
However, I probably have a few hard-coded paths in some portions of the makefiles.  <br>

On my machine, the path is: /usr/home/buzbee/workspace <br>
<br>

Add the following to your shell environment (updated to your workspace/M1Dev location).
<pre>
MINIXROOT=/home/buzbee/workspace/M1Dev/minix
CROOT=/home/buzbee/workspace/M1Dev/root
LCCLIBDIR=/home/buzbee/workspace/M1Dev/lib/lcc
M1INCLUDE=/home/buzbee/workspace/M1Dev/non_minix/lcc_include
M1BIN=/home/buzbee/workspace/M1Dev/bin
MINIXLIB=/home/buzbee/workspace/M1Dev/root/usr/lib
MINIXINCLUDE=/home/buzbee/workspace/M1Dev/root/usr/include
M1LIB=/home/buzbee/workspace/M1Dev/non_minix/lib
LCCDIR=/home/buzbee/workspace/M1Dev/lib/lcc
LCCBINDIR=/home/buzbee/workspace/M1Dev/bin
M1ROOT=/home/buzbee/workspace/M1Dev

(and also add ~/workspace/M1Dev/bin to your PATH)
PATH=$PATH:/home/buzbee/workspace/M1Dev/bin

(and substitute /home/buzbee for whatever your home user name and location is)

The Makefile is looking for ~/workspace/M1Dev/bin/clcc and not finding it.  "clcc" is the Magic-1's C compiler.

</pre>

From a new Ubuntu install, you will need to get gcc, flex, bison and some other tools that I've forgotten about. <br> 
The top-level make will yield many warnings  which you can ignore, but will fail if some tools are missing.


Let me know if this helps.<br>
...Bill


