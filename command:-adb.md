Debugger: adb
* command in minix to run: adb ./program_name

command in adb:
* x/2i %pc <br>
will have this effect
<pre>
0x0067 | ld.8 a,0(a)
0x006a | and.16 a,#0xff
</pre>
* q = quit 