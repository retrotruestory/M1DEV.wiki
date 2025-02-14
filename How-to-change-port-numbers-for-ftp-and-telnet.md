It should be simple to change the port numbers for ftp and telnet.  There are two ways that should work.  First, look at /usr/etc/rc.slip.  That's the script that launches networking.  The program "tcpd" is what associates a service with a service.  For example, "daemonize tcpd ftp in.ftpd" is what launches the ftp server.  The "ftp" in the command line is the port number.  So, you could change this to "daemonize tcpd 12345 ftp in.ftpd" to use port 12345 instead of the normal port 21.  Alternatively, I believe you could also change the file /etc/services - which is that tcpd used to translate a service name into a port number.  In that file, ftp is listed as "ftp 21/tcp".  You could instead change that to "ftp 12345/tcp" and leave "daemonize tcpd ftp in.ftpd" unchanged in /etc/rc.slip.
<br><br>
I haven't done either of those things, but I believe they should work - let me know if not.<br><br>
Oops - mistake in my last message.
<br><br>
Change "daemonize tcpd ftp in.ftpd" to "daemonize tcpd 12345 in.ftpd".  In other words, replace the "tcp" with the actual target port number.<br><br>
...Bill