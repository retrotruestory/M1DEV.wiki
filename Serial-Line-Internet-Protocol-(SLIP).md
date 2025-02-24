The next thing will be to get internet connectivity.  For that, you'll need another null modem cable and access to a Linux machine or even a Raspberry Pi - and probably another USB->serial adapter.  In short, the second serial port will be connected to a computer running Linux (or derivative).  The Linux box will then talk with your Magic-1 using SLIP (Serial Line Internet Protocol) and be responsible for forwarding IP packets to and from it.

The software currently is set up assuming a local network of the form 192.168.0.xxx, with a router at 192.168.0.1.  
Your Magic-1 (Magic1s) assumes a static IP address of 192.168.0.78.  If this does not match your local network, edit the following files to change from 192.168.0.xxx to whatever you are using:
<pre>
/etc/hosts
/etc/hosts.equiv
/usr/etc/rc.slip
</pre>
Also, in /usr/etc/rc.slip make sure there are 2 lines of
<pre>
    daemonize nhttpd
</pre>
rather than just one.  I don't recall whether I noticed this in the version I sent to you.  This is the web server, and it works best if there are at least 2 copies running at the same time.

Also, it is critical for internet support that your clock is set correctly.  After becoming root, set the time via:
<pre>
    date -s MMDDYYHHMM
</pre>
It assumes a 24-hour clock, so Dec 20, 2024 1:33 PM would be
<pre>
    date -s 1220241333
</pre>
While you are at it, go ahead and edit /etc/profile to set TZ to match your timezone.  It is currently set to my timezone - Pacific/US.

Then, reboot Magic-1 and when you get to milo, do:
<pre>
    device c0d0p2

    set
</pre>


You should see "bootopts = -n"

This is telling Minix to disable networking.   Enable networking by:
<pre>
    unset bootopts
</pre>

And then boot into Minix.  It should take a bit longer as it spawns network processes.

On the Linux side, connect Magic-1's second serial port.  I use a USB-serial adapter which shows up in Linux as /dev/ttyUSB0.  

You'll need to enable ip forwarding.  In recent systems it is disabled by default.  On my system, I needed to edit /etc/sysctl.conf and uncomment the line:
<pre>
    net.ipv4.ip_forward=1
</pre>

and then reboot for it to take effect.

Then create a shell script containing the following as "do_slip".  If needed, edit TARGET to match the IP address you've chosen for Magic-1 and the slattach device "/dev/ttyUSB0".

<pre>
    #!/bin/bash
    TARGET=192.168.0.78
    IP=$(ip route get 8.8.8.8 | awk -F"src " 'NR==1{split($2,a," ");print a[1]}')
    IFACE=$(ip route get 8.8.8.8 | awk -F"dev " 'NR==1{split($2,a," ");print a[1]}')
    pkill slattach
    echo "Setting SLIP on host $IP, interface $IFACE, target $TARGET"
    slattach -s 19200 -p cslip /dev/ttyUSB0 &
    sleep 2
    ifconfig sl0 $IP pointopoint $TARGET mtu 1500 up
    route add -host $TARGET sl0
    arp -Ds $TARGET $IFACE pub
    iptables -P FORWARD ACCEPT
    iptables -F FORWARD
</pre>
Depending on Linux version and age, you may need to install a few things.  SLIP is a very old protocol, and may not be included on modern systems.  Make sure you have: slattach, ifconfig and iptables.

Then, do:
<pre>
    sudo ./do_slip
    ifconfig
</pre>

The ifconfig should show an "sl0" device.  That's Magic-1.  Try doing a "ping 192.168.0.78" (or whatever IP you've chosen) from the Linux machine and also from another computer on your network.  If that works, do a "ping kernel.org" from Magic-1 to see if packets are being correctly forwarded outside of your local network.  If all goes well (and it probably won't the first time 😀), then you should be able to use ftp to transfer programs between your Magic-1 development system and Magic-1.  Also, there should be a web server running on Magic-1, so try pointing your browser at it from a system in your local system.
<br><br>
DNS lookup is done via the "nonamed" daemon in Minix.  It is a very simple program that will first look at the /etc/hosts file for IP address, and then do a DNS lookup request to the name server "gateway".  I use 192.168.0.1 because that is the IP address of my local network router.  You might also change /usr/etc/rc.slip to invoke nonamed as "nonamed -v" to put it into verbose mode so you can see what it is doing.  Also, I found the open-source wireshark program to be useful to get a view of the IP packets going back and forth.  If 192.168.0.1 is already your local router, you might try using another nameserver (such as Google's 8.8.8.8).
<br><br>
Also, to make it clear, I use the Lantronix device for the console serial port (uart0) because it is more convenient than using a physical terminal.  Magic-1's internet connections for telnet, ftp and web pages have nothing to do with the Lantronix device.  When using SLIP, I used a physical serial port cable to a Linux box.
<br><br>
...Bill