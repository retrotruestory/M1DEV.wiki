On a Windows computer 

* Install [Putty](https://www.putty.org/)

* The cable I use is [Unitek](https://www.unitek-products.com/pages/drivers-adapters) Y-105 and Y-108 (both work fine, despite the different controllers)

* In connection type select 'serial', speed 19200, 8-bit words, 1 stop bit and no parity, echo off

* in the device manager determine on which COM port is your usb2rs232 cable

* in my case it is port 4, and select connect

* If everything works you will see:

<pre>
 - - - - - - - - - - - - - - - -
Magic-1 boot loader, Version 3.7
 - - - - - - - - - - - - - - - -

Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB
Slave IDE drive: none
Compact Flash drive: none

Active drive: IDE Master
Hit any key for menu ...
</pre>.