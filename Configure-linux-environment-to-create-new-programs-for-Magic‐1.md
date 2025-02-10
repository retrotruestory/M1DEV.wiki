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


(and substitute /home/buzbee for whatever your home user name and location is)
Add the following to your .profile:
PATH=$PATH:/home/buzbee/workspace/M1Dev/bin

In the file ~/.bashrc, I have the following lines:

    # Set up Magic-1 dev stuff
    export MINICOM='-o'
    export M1ROOT=~/workspace/M1Dev
    export M1BIN=${M1ROOT}/bin
    export PATH=${M1BIN}:"${PATH}"
    export M1INCLUDE=${M1ROOT}/non_minix/lcc_include
    export M1LIB=${M1ROOT}/non_minix/lib
    export LCCDIR=${M1ROOT}/lib/lcc
    export LCCLIBDIR=${M1ROOT}/lib/lcc
    export LCCBINDIR=${M1BIN}
    export MINIXROOT=${M1ROOT}/minix

    export CROOT=${M1ROOT}/root
    export MINIXINCLUDE=${CROOT}/usr/include
    export MINIXLIB=${CROOT}/usr/lib
</pre>

From a new Ubuntu install, you will need to get gcc, flex, bison and some other tools that I've forgotten about. <br> 
The top-level make will yield many warnings  which you can ignore, but will fail if some tools are missing.


Let me know if this helps.<br>
...Bill


***

after "sudo apt-get install libncurses5-dev" i get it to work :) 