The usual way of cloning a drive is with the 'dd' tool. I've never
personally tried this with a CF card or any other type of flash memory
card, but I don't know of any reason why it shouldn't work.

Your card probably appears as something like /dev/sda1 depending on where
you plug it in (USB slot or memory card). So you would normally clone the
partition with:
dd if=/dev/sda1 of=cf-card.img
But since it's a bootable card, you might need to clone the whole thing:
sudo dd if=/dev/sdc of=cf-card.img status=progress

The above commands read the partition (or drive) device into a file that's a
bit-for-bit image of the device. You then write that image back out to
another card with one of these:
dd if=cf-card.img of=/dev/sda1
sudo dd if=cf-card.img of=/dev/sdc status=progress

sdc = CF cart 

Nobody seems to know this trick... dd is an asymmetrical copying program, meaning it will read first, then write, then back. You can pipe dd to itself and force it to perform the copy symmetrically, like this: dd if=/dev/sda | dd of=/dev/sdb. In my tests, running the command without the pipe gave me a throughput of ~112kb/s. With the pipe, I got ~235kb/s. I've never experienced any issues with this method. Good luck! – 
[mistiry](https://serverfault.com/users/47641/mistiry)
Commented Oct 19, 2010 at 20:50


add a "bs=100M conv=notrunc" and it's much faster in my experience. 



To save space, you can compress data produced by dd with gzip, e.g.:

dd if=/dev/hdb | gzip -c  > /image.img.gz

You can restore your disk with:

gunzip -c /image.img.gz | dd of=/dev/hdb

To save even more space, defragment the drive/partition you wish to clone beforehand (if appropriate), then zero-out all the remaining unused space, making it easier for gzip to compress:

mkdir /mnt/hdb
mount /dev/hdb /mnt/hdb
dd if=/dev/zero of=/mnt/hdb/zero

Wait a bit, dd will eventually fail with a "disk full" message, then:

rm /mnt/hdb/zero
umount /mnt/hdb
dd if=/dev/hdb | gzip -c  > /image.img.gz

Also, you can get a dd process running in the background to report status by sending it a signal with the kill command, e.g.:

dd if=/dev/hdb of=/image.img &
kill -SIGUSR1 1234

Check your system - the above command is for Linux, OSX and BSD dd commands differ in the signals they accept (OSX uses SIGINFO - you can press Ctrl+T to report the status).
