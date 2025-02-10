Unassigned resources that can be used.
 
<pre>
**Top half of PROM - continuation microcode:**

```
0x1fa  0x109
0x1fb  0x10f
0x1fc  
0x1fd  
```

**OxIfe Unreachable**
**Ox1ff UNUSABLE**

**Memory Map:**
```
0xFF90-0xFF9F: unassigned  
0xFF80-0xFF8F: unassigned  
```

**Interrupt Vector:**
```
IRQ0 - unassigned
IRQ4 - unassigned
```

**// BEGIN mcode.h**

```
unsigned e_l:4;  // Enable L bus
// 0xc : 
// 0xd : 
// 0xe :
unsigned e_r:2;  // Enable R bus
// 0x3 :

unsigned misc:4;  // Controls signals which never occur at the
// 0x3 :
// 0xe : 
// 0xf : 
</pre>