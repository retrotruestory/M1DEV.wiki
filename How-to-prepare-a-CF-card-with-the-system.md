A simple copy of the card was not possible.
The CF card with the system was written in such a way that no program in either Windows or Linux could interpret its format correctly. Particularly problematic was the 'partition system' stored on the CF card.
The next diagnosed problem turned out to be the absolute lack of compatibility of the bootloader with card manufacturers other than Sandisk.
Probably different manufacturers have different microcontrollers or at least different 'bits' that they use for communication:
<br><br>
your system -> card reader -> commands for controller -> controller - memory chip 
<br><br>
On Linux, to create a copy (image) I used the command dd if=/dev/sdc of=sdimage.img and then dd if=sdimage.img of=/dev/sdc (the image didn't work)<br>
sudo dd if=/dev/sdb of=/dev/sdc bs=4096 conv=notrunc,noerror status=progress - also did not help

<br><br>
In windows I used rufus to generate a vhdx image of the cf card
<br><br>
The cf card on which I saved the new image using the rufus program on windows, previously prepared image gave the following results: 
<br><br>
<pre>
=~=~=~=~=~=~=~=~=~=~=~= PuTTY log 2025.02.15 11:42:07 =~=~=~=~=~=~=~=~=~=~=~=


 - - - - - - - - - - - - - - - -

Magic-1 boot loader, Version 3.7

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Active drive: IDE Master

Hit any key for menu .

=============================================

    Magic-1 boot loader command summary

          Version 3.7

---------------------------------------------

S - Set active drive

P - Show image table

3 - Display drive info

L - [p] Load boot image (Intel hex)

Z - [p] Set default boot image

D - [p] Delete boot image

B - Boot an image

R - Read image table from disk

W - [p]Write boot images to disk

Q - [p]Toggle pre-boot pause on zero switches

V - Toggle [kernel] verbose mode

H/? - Display this help screen

=============================================

Magic-1 boot loader [IDE Master] # v

Verbose = 1

Magic-1 boot loader [IDE Master] # 3

Master IDE drive

   Name:            SanDisk SDCFJ-256

   Serial #         012016C2408V5209

   Firmware rev:    HDX 4.06

   Current Cyl:     980

   Current Heads:   16

   Current sec/trk: 32

   Logical Cyl:     980

   Logical Heads:   16

   Logical sec/trk: 32

   LBA supported

   Total MB: 245

Slave IDE drive: none

Compact Flash drive: none

Magic-1 boot loader [IDE Master] # r

[kernel]:read_sector lsect: 2, cyl: 0, head: 0, sect: 3, drive: 0

[kernel]:Reading image table from disk

Magic-1 boot loader [IDE Master] # p

Available boot images:

   Slot 0 : "Milo 3.4", PID = 2, Split - Default image

   Slot 1 : "Mon11.0", PID = 3, Split

   Slot 2 : "Mon12.0", PID = 4, Split

   Slot 3 : "Mon12.1", PID = 5, Split

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Magic-1 boot loader [IDE Master] # b 0

Available boot images:

   Slot 0 : "Milo 3.4", PID = 2, Split - Default image

   Slot 1 : "Mon11.0", PID = 3, Split

   Slot 2 : "Mon12.0", PID = 4, Split

   Slot 3 : "Mon12.1", PID = 5, Split

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Image table slot to boot? b 0

[kernel]:Reading boot image "Milo 3.4" from drive 0

[kernel]:Created PID 2, Code base: 0x80, Data base: 0x80

  PID: 2 - sec 512: cylinder 1, head 0, sector 1

[kernel]:read_sector lsect: 512, cyl: 1, head: 0, sect: 1, drive: 0

  PID: 2 - sec 513: cylinder 1, head 0, sector 2

[kernel]:read_sector lsect: 513, cyl: 1, head: 0, sect: 2, drive: 0

  PID: 2 - sec 514: cylinder 1, head 0, sector 3

[kernel]:read_sector lsect: 514, cyl: 1, head: 0, sect: 3, drive: 0

  PID: 2 - sec 515: cylinder 1, head 0, sector 4

[kernel]:read_sector lsect: 515, cyl: 1, head: 0, sect: 4, drive: 0

  PID: 2 - sec 516: cylinder 1, head 0, sector 5

[kernel]:read_sector lsect: 516, cyl: 1, head: 0, sect: 5, drive: 0

  PID: 2 - sec 517: cylinder 1, head 0, sector 6

[kernel]:read_sector lsect: 517, cyl: 1, head: 0, sect: 6, drive: 0

  PID: 2 - sec 518: cylinder 1, head 0, sector 7

[kernel]:read_sector lsect: 518, cyl: 1, head: 0, sect: 7, drive: 0

  PID: 2 - sec 519: cylinder 1, head 0, sector 8

[kernel]:read_sector lsect: 519, cyl: 1, head: 0, sect: 8, drive: 0

  PID: 2 - sec 520: cylinder 1, head 0, sector 9

[kernel]:read_sector lsect: 520, cyl: 1, head: 0, sect: 9, drive: 0

  PID: 2 - sec 521: cylinder 1, head 0, sector 10

[kernel]:read_sector lsect: 521, cyl: 1, head: 0, sect: 10, drive: 0

  PID: 2 - sec 522: cylinder 1, head 0, sector 11

[kernel]:read_sector lsect: 522, cyl: 1, head: 0, sect: 11, drive: 0

  PID: 2 - sec 523: cylinder 1, head 0, sector 12

[kernel]:read_sector lsect: 523, cyl: 1, head: 0, sect: 12, drive: 0

  PID: 2 - sec 524: cylinder 1, head 0, sector 13

[kernel]:read_sector lsect: 524, cyl: 1, head: 0, sect: 13, drive: 0

  PID: 2 - sec 525: cylinder 1, head 0, sector 14

[kernel]:read_sector lsect: 525, cyl: 1, head: 0, sect: 14, drive: 0

  PID: 2 - sec 526: cylinder 1, head 0, sector 15

[kernel]:read_sector lsect: 526, cyl: 1, head: 0, sect: 15, drive: 0

  PID: 2 - sec 527: cylinder 1, head 0, sector 16

[kernel]:read_sector lsect: 527, cyl: 1, head: 0, sect: 16, drive: 0

  PID: 2 - sec 528: cylinder 1, head 0, sector 17

[kernel]:read_sector lsect: 528, cyl: 1, head: 0, sect: 17, drive: 0

  PID: 2 - sec 529: cylinder 1, head 0, sector 18

[kernel]:read_sector lsect: 529, cyl: 1, head: 0, sect: 18, drive: 0

  PID: 2 - sec 530: cylinder 1, head 0, sector 19

[kernel]:read_sector lsect: 530, cyl: 1, head: 0, sect: 19, drive: 0

  PID: 2 - sec 531: cylinder 1, head 0, sector 20

[kernel]:read_sector lsect: 531, cyl: 1, head: 0, sect: 20, drive: 0

  PID: 2 - sec 532: cylinder 1, head 0, sector 21

[kernel]:read_sector lsect: 532, cyl: 1, head: 0, sect: 21, drive: 0

  PID: 2 - sec 533: cylinder 1, head 0, sector 22

[kernel]:read_sector lsect: 533, cyl: 1, head: 0, sect: 22, drive: 0

  PID: 2 - sec 534: cylinder 1, head 0, sector 23

[kernel]:read_sector lsect: 534, cyl: 1, head: 0, sect: 23, drive: 0

  PID: 2 - sec 535: cylinder 1, head 0, sector 24

[kernel]:read_sector lsect: 535, cyl: 1, head: 0, sect: 24, drive: 0

  PID: 2 - sec 536: cylinder 1, head 0, sector 25

[kernel]:read_sector lsect: 536, cyl: 1, head: 0, sect: 25, drive: 0

  PID: 2 - sec 537: cylinder 1, head 0, sector 26

[kernel]:read_sector lsect: 537, cyl: 1, head: 0, sect: 26, drive: 0

  PID: 2 - sec 538: cylinder 1, head 0, sector 27

[kernel]:read_sector lsect: 538, cyl: 1, head: 0, sect: 27, drive: 0

  PID: 2 - sec 539: cylinder 1, head 0, sector 28

[kernel]:read_sector lsect: 539, cyl: 1, head: 0, sect: 28, drive: 0

  PID: 2 - sec 540: cylinder 1, head 0, sector 29

[kernel]:read_sector lsect: 540, cyl: 1, head: 0, sect: 29, drive: 0

  PID: 2 - sec 541: cylinder 1, head 0, sector 30

[kernel]:read_sector lsect: 541, cyl: 1, head: 0, sect: 30, drive: 0

  PID: 2 - sec 542: cylinder 1, head 0, sector 31

[kernel]:read_sector lsect: 542, cyl: 1, head: 0, sect: 31, drive: 0

  PID: 2 - sec 543: cylinder 1, head 0, sector 32

[kernel]:read_sector lsect: 543, cyl: 1, head: 0, sect: 32, drive: 0

  PID: 2 - sec 544: cylinder 1, head 1, sector 1

[kernel]:read_sector lsect: 544, cyl: 1, head: 1, sect: 1, drive: 0

  PID: 2 - sec 545: cylinder 1, head 1, sector 2

[kernel]:read_sector lsect: 545, cyl: 1, head: 1, sect: 2, drive: 0

  PID: 2 - sec 546: cylinder 1, head 1, sector 3

[kernel]:read_sector lsect: 546, cyl: 1, head: 1, sect: 3, drive: 0

  PID: 2 - sec 547: cylinder 1, head 1, sector 4

[kernel]:read_sector lsect: 547, cyl: 1, head: 1, sect: 4, drive: 0

  PID: 2 - sec 548: cylinder 1, head 1, sector 5

[kernel]:read_sector lsect: 548, cyl: 1, head: 1, sect: 5, drive: 0

  PID: 2 - sec 549: cylinder 1, head 1, sector 6

[kernel]:read_sector lsect: 549, cyl: 1, head: 1, sect: 6, drive: 0

  PID: 2 - sec 550: cylinder 1, head 1, sector 7

[kernel]:read_sector lsect: 550, cyl: 1, head: 1, sect: 7, drive: 0

  PID: 2 - sec 551: cylinder 1, head 1, sector 8

[kernel]:read_sector lsect: 551, cyl: 1, head: 1, sect: 8, drive: 0

  PID: 2 - sec 552: cylinder 1, head 1, sector 9

[kernel]:read_sector lsect: 552, cyl: 1, head: 1, sect: 9, drive: 0

  PID: 2 - sec 553: cylinder 1, head 1, sector 10

[kernel]:read_sector lsect: 553, cyl: 1, head: 1, sect: 10, drive: 0

  PID: 2 - sec 554: cylinder 1, head 1, sector 11

[kernel]:read_sector lsect: 554, cyl: 1, head: 1, sect: 11, drive: 0

  PID: 2 - sec 555: cylinder 1, head 1, sector 12

[kernel]:read_sector lsect: 555, cyl: 1, head: 1, sect: 12, drive: 0

  PID: 2 - sec 556: cylinder 1, head 1, sector 13

[kernel]:read_sector lsect: 556, cyl: 1, head: 1, sect: 13, drive: 0

  PID: 2 - sec 557: cylinder 1, head 1, sector 14

[kernel]:read_sector lsect: 557, cyl: 1, head: 1, sect: 14, drive: 0

  PID: 2 - sec 558: cylinder 1, head 1, sector 15

[kernel]:read_sector lsect: 558, cyl: 1, head: 1, sect: 15, drive: 0

  PID: 2 - sec 559: cylinder 1, head 1, sector 16

[kernel]:read_sector lsect: 559, cyl: 1, head: 1, sect: 16, drive: 0

  PID: 2 - sec 560: cylinder 1, head 1, sector 17

[kernel]:read_sector lsect: 560, cyl: 1, head: 1, sect: 17, drive: 0

  PID: 2 - sec 561: cylinder 1, head 1, sector 18

[kernel]:read_sector lsect: 561, cyl: 1, head: 1, sect: 18, drive: 0

  PID: 2 - sec 562: cylinder 1, head 1, sector 19

[kernel]:read_sector lsect: 562, cyl: 1, head: 1, sect: 19, drive: 0

  PID: 2 - sec 563: cylinder 1, head 1, sector 20

[kernel]:read_sector lsect: 563, cyl: 1, head: 1, sect: 20, drive: 0

  PID: 2 - sec 564: cylinder 1, head 1, sector 21

[kernel]:read_sector lsect: 564, cyl: 1, head: 1, sect: 21, drive: 0

  PID: 2 - sec 565: cylinder 1, head 1, sector 22

[kernel]:read_sector lsect: 565, cyl: 1, head: 1, sect: 22, drive: 0

  PID: 2 - sec 566: cylinder 1, head 1, sector 23

[kernel]:read_sector lsect: 566, cyl: 1, head: 1, sect: 23, drive: 0

  PID: 2 - sec 567: cylinder 1, head 1, sector 24

[kernel]:read_sector lsect: 567, cyl: 1, head: 1, sect: 24, drive: 0

  PID: 2 - sec 568: cylinder 1, head 1, sector 25

[kernel]:read_sector lsect: 568, cyl: 1, head: 1, sect: 25, drive: 0

  PID: 2 - sec 569: cylinder 1, head 1, sector 26

[kernel]:read_sector lsect: 569, cyl: 1, head: 1, sect: 26, drive: 0

  PID: 2 - sec 570: cylinder 1, head 1, sector 27

[kernel]:read_sector lsect: 570, cyl: 1, head: 1, sect: 27, drive: 0

  PID: 2 - sec 571: cylinder 1, head 1, sector 28

[kernel]:read_sector lsect: 571, cyl: 1, head: 1, sect: 28, drive: 0

  PID: 2 - sec 572: cylinder 1, head 1, sector 29

[kernel]:read_sector lsect: 572, cyl: 1, head: 1, sect: 29, drive: 0

  PID: 2 - sec 573: cylinder 1, head 1, sector 30

[kernel]:read_sector lsect: 573, cyl: 1, head: 1, sect: 30, drive: 0

  PID: 2 - sec 574: cylinder 1, head 1, sector 31

[kernel]:read_sector lsect: 574, cyl: 1, head: 1, sect: 31, drive: 0

  PID: 2 - sec 575: cylinder 1, head 1, sector 32

[kernel]:read_sector lsect: 575, cyl: 1, head: 1, sect: 32, drive: 0

  PID: 2 - sec 576: cylinder 1, head 2, sector 1

[kernel]:read_sector lsect: 576, cyl: 1, head: 2, sect: 1, drive: 0

  PID: 2 - sec 577: cylinder 1, head 2, sector 2

[kernel]:read_sector lsect: 577, cyl: 1, head: 2, sect: 2, drive: 0

  PID: 2 - sec 578: cylinder 1, head 2, sector 3

[kernel]:read_sector lsect: 578, cyl: 1, head: 2, sect: 3, drive: 0

  PID: 2 - sec 579: cylinder 1, head 2, sector 4

[kernel]:read_sector lsect: 579, cyl: 1, head: 2, sect: 4, drive: 0

  PID: 2 - sec 580: cylinder 1, head 2, sector 5

[kernel]:read_sector lsect: 580, cyl: 1, head: 2, sect: 5, drive: 0

  PID: 2 - sec 581: cylinder 1, head 2, sector 6

[kernel]:read_sector lsect: 581, cyl: 1, head: 2, sect: 6, drive: 0

  PID: 2 - sec 582: cylinder 1, head 2, sector 7

[kernel]:read_sector lsect: 582, cyl: 1, head: 2, sect: 7, drive: 0

  PID: 2 - sec 583: cylinder 1, head 2, sector 8

[kernel]:read_sector lsect: 583, cyl: 1, head: 2, sect: 8, drive: 0

  PID: 2 - sec 584: cylinder 1, head 2, sector 9

[kernel]:read_sector lsect: 584, cyl: 1, head: 2, sect: 9, drive: 0

  PID: 2 - sec 585: cylinder 1, head 2, sector 10

[kernel]:read_sector lsect: 585, cyl: 1, head: 2, sect: 10, drive: 0

  PID: 2 - sec 586: cylinder 1, head 2, sector 11

[kernel]:read_sector lsect: 586, cyl: 1, head: 2, sect: 11, drive: 0

  PID: 2 - sec 587: cylinder 1, head 2, sector 12

[kernel]:read_sector lsect: 587, cyl: 1, head: 2, sect: 12, drive: 0

  PID: 2 - sec 588: cylinder 1, head 2, sector 13

[kernel]:read_sector lsect: 588, cyl: 1, head: 2, sect: 13, drive: 0

  PID: 2 - sec 589: cylinder 1, head 2, sector 14

[kernel]:read_sector lsect: 589, cyl: 1, head: 2, sect: 14, drive: 0

  PID: 2 - sec 590: cylinder 1, head 2, sector 15

[kernel]:read_sector lsect: 590, cyl: 1, head: 2, sect: 15, drive: 0

  PID: 2 - sec 591: cylinder 1, head 2, sector 16

[kernel]:read_sector lsect: 591, cyl: 1, head: 2, sect: 16, drive: 0

  PID: 2 - sec 592: cylinder 1, head 2, sector 17

[kernel]:read_sector lsect: 592, cyl: 1, head: 2, sect: 17, drive: 0

  PID: 2 - sec 593: cylinder 1, head 2, sector 18

[kernel]:read_sector lsect: 593, cyl: 1, head: 2, sect: 18, drive: 0

  PID: 2 - sec 594: cylinder 1, head 2, sector 19

[kernel]:read_sector lsect: 594, cyl: 1, head: 2, sect: 19, drive: 0

  PID: 2 - sec 595: cylinder 1, head 2, sector 20

[kernel]:read_sector lsect: 595, cyl: 1, head: 2, sect: 20, drive: 0

  PID: 2 - sec 596: cylinder 1, head 2, sector 21

[kernel]:read_sector lsect: 596, cyl: 1, head: 2, sect: 21, drive: 0

  PID: 2 - sec 597: cylinder 1, head 2, sector 22

[kernel]:read_sector lsect: 597, cyl: 1, head: 2, sect: 22, drive: 0

  PID: 2 - sec 598: cylinder 1, head 2, sector 23

[kernel]:read_sector lsect: 598, cyl: 1, head: 2, sect: 23, drive: 0

  PID: 2 - sec 599: cylinder 1, head 2, sector 24

[kernel]:read_sector lsect: 599, cyl: 1, head: 2, sect: 24, drive: 0

  PID: 2 - sec 600: cylinder 1, head 2, sector 25

[kernel]:read_sector lsect: 600, cyl: 1, head: 2, sect: 25, drive: 0

  PID: 2 - sec 601: cylinder 1, head 2, sector 26

[kernel]:read_sector lsect: 601, cyl: 1, head: 2, sect: 26, drive: 0

  PID: 2 - sec 602: cylinder 1, head 2, sector 27

[kernel]:read_sector lsect: 602, cyl: 1, head: 2, sect: 27, drive: 0

  PID: 2 - sec 603: cylinder 1, head 2, sector 28

[kernel]:read_sector lsect: 603, cyl: 1, head: 2, sect: 28, drive: 0

  PID: 2 - sec 604: cylinder 1, head 2, sector 29

[kernel]:read_sector lsect: 604, cyl: 1, head: 2, sect: 29, drive: 0

  PID: 2 - sec 605: cylinder 1, head 2, sector 30

[kernel]:read_sector lsect: 605, cyl: 1, head: 2, sect: 30, drive: 0

  PID: 2 - sec 606: cylinder 1, head 2, sector 31

[kernel]:read_sector lsect: 606, cyl: 1, head: 2, sect: 31, drive: 0

  PID: 2 - sec 607: cylinder 1, head 2, sector 32

[kernel]:read_sector lsect: 607, cyl: 1, head: 2, sect: 32, drive: 0

  PID: 2 - sec 608: cylinder 1, head 3, sector 1

[kernel]:read_sector lsect: 608, cyl: 1, head: 3, sect: 1, drive: 0

  PID: 2 - sec 609: cylinder 1, head 3, sector 2

[kernel]:read_sector lsect: 609, cyl: 1, head: 3, sect: 2, drive: 0

  PID: 2 - sec 610: cylinder 1, head 3, sector 3

[kernel]:read_sector lsect: 610, cyl: 1, head: 3, sect: 3, drive: 0

  PID: 2 - sec 611: cylinder 1, head 3, sector 4

[kernel]:read_sector lsect: 611, cyl: 1, head: 3, sect: 4, drive: 0

  PID: 2 - sec 612: cylinder 1, head 3, sector 5

[kernel]:read_sector lsect: 612, cyl: 1, head: 3, sect: 5, drive: 0

  PID: 2 - sec 613: cylinder 1, head 3, sector 6

[kernel]:read_sector lsect: 613, cyl: 1, head: 3, sect: 6, drive: 0

  PID: 2 - sec 614: cylinder 1, head 3, sector 7

[kernel]:read_sector lsect: 614, cyl: 1, head: 3, sect: 7, drive: 0

  PID: 2 - sec 615: cylinder 1, head 3, sector 8

[kernel]:read_sector lsect: 615, cyl: 1, head: 3, sect: 8, drive: 0

  PID: 2 - sec 616: cylinder 1, head 3, sector 9

[kernel]:read_sector lsect: 616, cyl: 1, head: 3, sect: 9, drive: 0

  PID: 2 - sec 617: cylinder 1, head 3, sector 10

[kernel]:read_sector lsect: 617, cyl: 1, head: 3, sect: 10, drive: 0

  PID: 2 - sec 618: cylinder 1, head 3, sector 11

[kernel]:read_sector lsect: 618, cyl: 1, head: 3, sect: 11, drive: 0

  PID: 2 - sec 619: cylinder 1, head 3, sector 12

[kernel]:read_sector lsect: 619, cyl: 1, head: 3, sect: 12, drive: 0

  PID: 2 - sec 620: cylinder 1, head 3, sector 13

[kernel]:read_sector lsect: 620, cyl: 1, head: 3, sect: 13, drive: 0

  PID: 2 - sec 621: cylinder 1, head 3, sector 14

[kernel]:read_sector lsect: 621, cyl: 1, head: 3, sect: 14, drive: 0

  PID: 2 - sec 622: cylinder 1, head 3, sector 15

[kernel]:read_sector lsect: 622, cyl: 1, head: 3, sect: 15, drive: 0

  PID: 2 - sec 623: cylinder 1, head 3, sector 16

[kernel]:read_sector lsect: 623, cyl: 1, head: 3, sect: 16, drive: 0

  PID: 2 - sec 624: cylinder 1, head 3, sector 17

[kernel]:read_sector lsect: 624, cyl: 1, head: 3, sect: 17, drive: 0

  PID: 2 - sec 625: cylinder 1, head 3, sector 18

[kernel]:read_sector lsect: 625, cyl: 1, head: 3, sect: 18, drive: 0

  PID: 2 - sec 626: cylinder 1, head 3, sector 19

[kernel]:read_sector lsect: 626, cyl: 1, head: 3, sect: 19, drive: 0

  PID: 2 - sec 627: cylinder 1, head 3, sector 20

[kernel]:read_sector lsect: 627, cyl: 1, head: 3, sect: 20, drive: 0

  PID: 2 - sec 628: cylinder 1, head 3, sector 21

[kernel]:read_sector lsect: 628, cyl: 1, head: 3, sect: 21, drive: 0

  PID: 2 - sec 629: cylinder 1, head 3, sector 22

[kernel]:read_sector lsect: 629, cyl: 1, head: 3, sect: 22, drive: 0

  PID: 2 - sec 630: cylinder 1, head 3, sector 23

[kernel]:read_sector lsect: 630, cyl: 1, head: 3, sect: 23, drive: 0

  PID: 2 - sec 631: cylinder 1, head 3, sector 24

[kernel]:read_sector lsect: 631, cyl: 1, head: 3, sect: 24, drive: 0

  PID: 2 - sec 632: cylinder 1, head 3, sector 25

[kernel]:read_sector lsect: 632, cyl: 1, head: 3, sect: 25, drive: 0

  PID: 2 - sec 633: cylinder 1, head 3, sector 26

[kernel]:read_sector lsect: 633, cyl: 1, head: 3, sect: 26, drive: 0

  PID: 2 - sec 634: cylinder 1, head 3, sector 27

[kernel]:read_sector lsect: 634, cyl: 1, head: 3, sect: 27, drive: 0

  PID: 2 - sec 635: cylinder 1, head 3, sector 28

[kernel]:read_sector lsect: 635, cyl: 1, head: 3, sect: 28, drive: 0

  PID: 2 - sec 636: cylinder 1, head 3, sector 29

[kernel]:read_sector lsect: 636, cyl: 1, head: 3, sect: 29, drive: 0

  PID: 2 - sec 637: cylinder 1, head 3, sector 30

[kernel]:read_sector lsect: 637, cyl: 1, head: 3, sect: 30, drive: 0

  PID: 2 - sec 638: cylinder 1, head 3, sector 31

[kernel]:read_sector lsect: 638, cyl: 1, head: 3, sect: 31, drive: 0

  PID: 2 - sec 639: cylinder 1, head 3, sector 32

[kernel]:read_sector lsect: 639, cyl: 1, head: 3, sect: 32, drive: 0

[kernel]:Created PID 2, Code base: 0x80, Data base: 0xA0

  PID: 2 - sec 640: cylinder 1, head 4, sector 1

[kernel]:read_sector lsect: 640, cyl: 1, head: 4, sect: 1, drive: 0

  PID: 2 - sec 641: cylinder 1, head 4, sector 2

[kernel]:read_sector lsect: 641, cyl: 1, head: 4, sect: 2, drive: 0

  PID: 2 - sec 642: cylinder 1, head 4, sector 3

[kernel]:read_sector lsect: 642, cyl: 1, head: 4, sect: 3, drive: 0

  PID: 2 - sec 643: cylinder 1, head 4, sector 4

[kernel]:read_sector lsect: 643, cyl: 1, head: 4, sect: 4, drive: 0

  PID: 2 - sec 644: cylinder 1, head 4, sector 5

[kernel]:read_sector lsect: 644, cyl: 1, head: 4, sect: 5, drive: 0

  PID: 2 - sec 645: cylinder 1, head 4, sector 6

[kernel]:read_sector lsect: 645, cyl: 1, head: 4, sect: 6, drive: 0

  PID: 2 - sec 646: cylinder 1, head 4, sector 7

[kernel]:read_sector lsect: 646, cyl: 1, head: 4, sect: 7, drive: 0

  PID: 2 - sec 647: cylinder 1, head 4, sector 8

[kernel]:read_sector lsect: 647, cyl: 1, head: 4, sect: 8, drive: 0

  PID: 2 - sec 648: cylinder 1, head 4, sector 9

[kernel]:read_sector lsect: 648, cyl: 1, head: 4, sect: 9, drive: 0

  PID: 2 - sec 649: cylinder 1, head 4, sector 10

[kernel]:read_sector lsect: 649, cyl: 1, head: 4, sect: 10, drive: 0

  PID: 2 - sec 650: cylinder 1, head 4, sector 11

[kernel]:read_sector lsect: 650, cyl: 1, head: 4, sect: 11, drive: 0

  PID: 2 - sec 651: cylinder 1, head 4, sector 12

[kernel]:read_sector lsect: 651, cyl: 1, head: 4, sect: 12, drive: 0

  PID: 2 - sec 652: cylinder 1, head 4, sector 13

[kernel]:read_sector lsect: 652, cyl: 1, head: 4, sect: 13, drive: 0

  PID: 2 - sec 653: cylinder 1, head 4, sector 14

[kernel]:read_sector lsect: 653, cyl: 1, head: 4, sect: 14, drive: 0

  PID: 2 - sec 654: cylinder 1, head 4, sector 15

[kernel]:read_sector lsect: 654, cyl: 1, head: 4, sect: 15, drive: 0

  PID: 2 - sec 655: cylinder 1, head 4, sector 16

[kernel]:read_sector lsect: 655, cyl: 1, head: 4, sect: 16, drive: 0

  PID: 2 - sec 656: cylinder 1, head 4, sector 17

[kernel]:read_sector lsect: 656, cyl: 1, head: 4, sect: 17, drive: 0

  PID: 2 - sec 657: cylinder 1, head 4, sector 18

[kernel]:read_sector lsect: 657, cyl: 1, head: 4, sect: 18, drive: 0

  PID: 2 - sec 658: cylinder 1, head 4, sector 19

[kernel]:read_sector lsect: 658, cyl: 1, head: 4, sect: 19, drive: 0

  PID: 2 - sec 659: cylinder 1, head 4, sector 20

[kernel]:read_sector lsect: 659, cyl: 1, head: 4, sect: 20, drive: 0

  PID: 2 - sec 660: cylinder 1, head 4, sector 21

[kernel]:read_sector lsect: 660, cyl: 1, head: 4, sect: 21, drive: 0

  PID: 2 - sec 661: cylinder 1, head 4, sector 22

[kernel]:read_sector lsect: 661, cyl: 1, head: 4, sect: 22, drive: 0

  PID: 2 - sec 662: cylinder 1, head 4, sector 23

[kernel]:read_sector lsect: 662, cyl: 1, head: 4, sect: 23, drive: 0

  PID: 2 - sec 663: cylinder 1, head 4, sector 24

[kernel]:read_sector lsect: 663, cyl: 1, head: 4, sect: 24, drive: 0

  PID: 2 - sec 664: cylinder 1, head 4, sector 25

[kernel]:read_sector lsect: 664, cyl: 1, head: 4, sect: 25, drive: 0

  PID: 2 - sec 665: cylinder 1, head 4, sector 26

[kernel]:read_sector lsect: 665, cyl: 1, head: 4, sect: 26, drive: 0

  PID: 2 - sec 666: cylinder 1, head 4, sector 27

[kernel]:read_sector lsect: 666, cyl: 1, head: 4, sect: 27, drive: 0

  PID: 2 - sec 667: cylinder 1, head 4, sector 28

[kernel]:read_sector lsect: 667, cyl: 1, head: 4, sect: 28, drive: 0

  PID: 2 - sec 668: cylinder 1, head 4, sector 29

[kernel]:read_sector lsect: 668, cyl: 1, head: 4, sect: 29, drive: 0

  PID: 2 - sec 669: cylinder 1, head 4, sector 30

[kernel]:read_sector lsect: 669, cyl: 1, head: 4, sect: 30, drive: 0

  PID: 2 - sec 670: cylinder 1, head 4, sector 31

[kernel]:read_sector lsect: 670, cyl: 1, head: 4, sect: 31, drive: 0

  PID: 2 - sec 671: cylinder 1, head 4, sector 32

[kernel]:read_sector lsect: 671, cyl: 1, head: 4, sect: 32, drive: 0

  PID: 2 - sec 672: cylinder 1, head 5, sector 1

[kernel]:read_sector lsect: 672, cyl: 1, head: 5, sect: 1, drive: 0

  PID: 2 - sec 673: cylinder 1, head 5, sector 2

[kernel]:read_sector lsect: 673, cyl: 1, head: 5, sect: 2, drive: 0

  PID: 2 - sec 674: cylinder 1, head 5, sector 3

[kernel]:read_sector lsect: 674, cyl: 1, head: 5, sect: 3, drive: 0

  PID: 2 - sec 675: cylinder 1, head 5, sector 4

[kernel]:read_sector lsect: 675, cyl: 1, head: 5, sect: 4, drive: 0

  PID: 2 - sec 676: cylinder 1, head 5, sector 5

[kernel]:read_sector lsect: 676, cyl: 1, head: 5, sect: 5, drive: 0

  PID: 2 - sec 677: cylinder 1, head 5, sector 6

[kernel]:read_sector lsect: 677, cyl: 1, head: 5, sect: 6, drive: 0

  PID: 2 - sec 678: cylinder 1, head 5, sector 7

[kernel]:read_sector lsect: 678, cyl: 1, head: 5, sect: 7, drive: 0

  PID: 2 - sec 679: cylinder 1, head 5, sector 8

[kernel]:read_sector lsect: 679, cyl: 1, head: 5, sect: 8, drive: 0

  PID: 2 - sec 680: cylinder 1, head 5, sector 9

[kernel]:read_sector lsect: 680, cyl: 1, head: 5, sect: 9, drive: 0

  PID: 2 - sec 681: cylinder 1, head 5, sector 10

[kernel]:read_sector lsect: 681, cyl: 1, head: 5, sect: 10, drive: 0

  PID: 2 - sec 682: cylinder 1, head 5, sector 11

[kernel]:read_sector lsect: 682, cyl: 1, head: 5, sect: 11, drive: 0

  PID: 2 - sec 683: cylinder 1, head 5, sector 12

[kernel]:read_sector lsect: 683, cyl: 1, head: 5, sect: 12, drive: 0

  PID: 2 - sec 684: cylinder 1, head 5, sector 13

[kernel]:read_sector lsect: 684, cyl: 1, head: 5, sect: 13, drive: 0

  PID: 2 - sec 685: cylinder 1, head 5, sector 14

[kernel]:read_sector lsect: 685, cyl: 1, head: 5, sect: 14, drive: 0

  PID: 2 - sec 686: cylinder 1, head 5, sector 15

[kernel]:read_sector lsect: 686, cyl: 1, head: 5, sect: 15, drive: 0

  PID: 2 - sec 687: cylinder 1, head 5, sector 16

[kernel]:read_sector lsect: 687, cyl: 1, head: 5, sect: 16, drive: 0

  PID: 2 - sec 688: cylinder 1, head 5, sector 17

[kernel]:read_sector lsect: 688, cyl: 1, head: 5, sect: 17, drive: 0

  PID: 2 - sec 689: cylinder 1, head 5, sector 18

[kernel]:read_sector lsect: 689, cyl: 1, head: 5, sect: 18, drive: 0

  PID: 2 - sec 690: cylinder 1, head 5, sector 19

[kernel]:read_sector lsect: 690, cyl: 1, head: 5, sect: 19, drive: 0

  PID: 2 - sec 691: cylinder 1, head 5, sector 20

[kernel]:read_sector lsect: 691, cyl: 1, head: 5, sect: 20, drive: 0

  PID: 2 - sec 692: cylinder 1, head 5, sector 21

[kernel]:read_sector lsect: 692, cyl: 1, head: 5, sect: 21, drive: 0

  PID: 2 - sec 693: cylinder 1, head 5, sector 22

[kernel]:read_sector lsect: 693, cyl: 1, head: 5, sect: 22, drive: 0

  PID: 2 - sec 694: cylinder 1, head 5, sector 23

[kernel]:read_sector lsect: 694, cyl: 1, head: 5, sect: 23, drive: 0

  PID: 2 - sec 695: cylinder 1, head 5, sector 24

[kernel]:read_sector lsect: 695, cyl: 1, head: 5, sect: 24, drive: 0

  PID: 2 - sec 696: cylinder 1, head 5, sector 25

[kernel]:read_sector lsect: 696, cyl: 1, head: 5, sect: 25, drive: 0

  PID: 2 - sec 697: cylinder 1, head 5, sector 26

[kernel]:read_sector lsect: 697, cyl: 1, head: 5, sect: 26, drive: 0

  PID: 2 - sec 698: cylinder 1, head 5, sector 27

[kernel]:read_sector lsect: 698, cyl: 1, head: 5, sect: 27, drive: 0

  PID: 2 - sec 699: cylinder 1, head 5, sector 28

[kernel]:read_sector lsect: 699, cyl: 1, head: 5, sect: 28, drive: 0

  PID: 2 - sec 700: cylinder 1, head 5, sector 29

[kernel]:read_sector lsect: 700, cyl: 1, head: 5, sect: 29, drive: 0

  PID: 2 - sec 701: cylinder 1, head 5, sector 30

[kernel]:read_sector lsect: 701, cyl: 1, head: 5, sect: 30, drive: 0

  PID: 2 - sec 702: cylinder 1, head 5, sector 31

[kernel]:read_sector lsect: 702, cyl: 1, head: 5, sect: 31, drive: 0

  PID: 2 - sec 703: cylinder 1, head 5, sector 32

[kernel]:read_sector lsect: 703, cyl: 1, head: 5, sect: 32, drive: 0

  PID: 2 - sec 704: cylinder 1, head 6, sector 1

[kernel]:read_sector lsect: 704, cyl: 1, head: 6, sect: 1, drive: 0

  PID: 2 - sec 705: cylinder 1, head 6, sector 2

[kernel]:read_sector lsect: 705, cyl: 1, head: 6, sect: 2, drive: 0

  PID: 2 - sec 706: cylinder 1, head 6, sector 3

[kernel]:read_sector lsect: 706, cyl: 1, head: 6, sect: 3, drive: 0

  PID: 2 - sec 707: cylinder 1, head 6, sector 4

[kernel]:read_sector lsect: 707, cyl: 1, head: 6, sect: 4, drive: 0

  PID: 2 - sec 708: cylinder 1, head 6, sector 5

[kernel]:read_sector lsect: 708, cyl: 1, head: 6, sect: 5, drive: 0

  PID: 2 - sec 709: cylinder 1, head 6, sector 6

[kernel]:read_sector lsect: 709, cyl: 1, head: 6, sect: 6, drive: 0

  PID: 2 - sec 710: cylinder 1, head 6, sector 7

[kernel]:read_sector lsect: 710, cyl: 1, head: 6, sect: 7, drive: 0

  PID: 2 - sec 711: cylinder 1, head 6, sector 8

[kernel]:read_sector lsect: 711, cyl: 1, head: 6, sect: 8, drive: 0

  PID: 2 - sec 712: cylinder 1, head 6, sector 9

[kernel]:read_sector lsect: 712, cyl: 1, head: 6, sect: 9, drive: 0

  PID: 2 - sec 713: cylinder 1, head 6, sector 10

[kernel]:read_sector lsect: 713, cyl: 1, head: 6, sect: 10, drive: 0

  PID: 2 - sec 714: cylinder 1, head 6, sector 11

[kernel]:read_sector lsect: 714, cyl: 1, head: 6, sect: 11, drive: 0

  PID: 2 - sec 715: cylinder 1, head 6, sector 12

[kernel]:read_sector lsect: 715, cyl: 1, head: 6, sect: 12, drive: 0

  PID: 2 - sec 716: cylinder 1, head 6, sector 13

[kernel]:read_sector lsect: 716, cyl: 1, head: 6, sect: 13, drive: 0

  PID: 2 - sec 717: cylinder 1, head 6, sector 14

[kernel]:read_sector lsect: 717, cyl: 1, head: 6, sect: 14, drive: 0

  PID: 2 - sec 718: cylinder 1, head 6, sector 15

[kernel]:read_sector lsect: 718, cyl: 1, head: 6, sect: 15, drive: 0

  PID: 2 - sec 719: cylinder 1, head 6, sector 16

[kernel]:read_sector lsect: 719, cyl: 1, head: 6, sect: 16, drive: 0

  PID: 2 - sec 720: cylinder 1, head 6, sector 17

[kernel]:read_sector lsect: 720, cyl: 1, head: 6, sect: 17, drive: 0

  PID: 2 - sec 721: cylinder 1, head 6, sector 18

[kernel]:read_sector lsect: 721, cyl: 1, head: 6, sect: 18, drive: 0

  PID: 2 - sec 722: cylinder 1, head 6, sector 19

[kernel]:read_sector lsect: 722, cyl: 1, head: 6, sect: 19, drive: 0

  PID: 2 - sec 723: cylinder 1, head 6, sector 20

[kernel]:read_sector lsect: 723, cyl: 1, head: 6, sect: 20, drive: 0

  PID: 2 - sec 724: cylinder 1, head 6, sector 21

[kernel]:read_sector lsect: 724, cyl: 1, head: 6, sect: 21, drive: 0

  PID: 2 - sec 725: cylinder 1, head 6, sector 22

[kernel]:read_sector lsect: 725, cyl: 1, head: 6, sect: 22, drive: 0

  PID: 2 - sec 726: cylinder 1, head 6, sector 23

[kernel]:read_sector lsect: 726, cyl: 1, head: 6, sect: 23, drive: 0

  PID: 2 - sec 727: cylinder 1, head 6, sector 24

[kernel]:read_sector lsect: 727, cyl: 1, head: 6, sect: 24, drive: 0

  PID: 2 - sec 728: cylinder 1, head 6, sector 25

[kernel]:read_sector lsect: 728, cyl: 1, head: 6, sect: 25, drive: 0

  PID: 2 - sec 729: cylinder 1, head 6, sector 26

[kernel]:read_sector lsect: 729, cyl: 1, head: 6, sect: 26, drive: 0

  PID: 2 - sec 730: cylinder 1, head 6, sector 27

[kernel]:read_sector lsect: 730, cyl: 1, head: 6, sect: 27, drive: 0

  PID: 2 - sec 731: cylinder 1, head 6, sector 28

[kernel]:read_sector lsect: 731, cyl: 1, head: 6, sect: 28, drive: 0

  PID: 2 - sec 732: cylinder 1, head 6, sector 29

[kernel]:read_sector lsect: 732, cyl: 1, head: 6, sect: 29, drive: 0

  PID: 2 - sec 733: cylinder 1, head 6, sector 30

[kernel]:read_sector lsect: 733, cyl: 1, head: 6, sect: 30, drive: 0

  PID: 2 - sec 734: cylinder 1, head 6, sector 31

[kernel]:read_sector lsect: 734, cyl: 1, head: 6, sect: 31, drive: 0

  PID: 2 - sec 735: cylinder 1, head 6, sector 32

[kernel]:read_sector lsect: 735, cyl: 1, head: 6, sect: 32, drive: 0

  PID: 2 - sec 736: cylinder 1, head 7, sector 1

[kernel]:read_sector lsect: 736, cyl: 1, head: 7, sect: 1, drive: 0

  PID: 2 - sec 737: cylinder 1, head 7, sector 2

[kernel]:read_sector lsect: 737, cyl: 1, head: 7, sect: 2, drive: 0

  PID: 2 - sec 738: cylinder 1, head 7, sector 3

[kernel]:read_sector lsect: 738, cyl: 1, head: 7, sect: 3, drive: 0

  PID: 2 - sec 739: cylinder 1, head 7, sector 4

[kernel]:read_sector lsect: 739, cyl: 1, head: 7, sect: 4, drive: 0

  PID: 2 - sec 740: cylinder 1, head 7, sector 5

[kernel]:read_sector lsect: 740, cyl: 1, head: 7, sect: 5, drive: 0

  PID: 2 - sec 741: cylinder 1, head 7, sector 6

[kernel]:read_sector lsect: 741, cyl: 1, head: 7, sect: 6, drive: 0

  PID: 2 - sec 742: cylinder 1, head 7, sector 7

[kernel]:read_sector lsect: 742, cyl: 1, head: 7, sect: 7, drive: 0

  PID: 2 - sec 743: cylinder 1, head 7, sector 8

[kernel]:read_sector lsect: 743, cyl: 1, head: 7, sect: 8, drive: 0

  PID: 2 - sec 744: cylinder 1, head 7, sector 9

[kernel]:read_sector lsect: 744, cyl: 1, head: 7, sect: 9, drive: 0

  PID: 2 - sec 745: cylinder 1, head 7, sector 10

[kernel]:read_sector lsect: 745, cyl: 1, head: 7, sect: 10, drive: 0

  PID: 2 - sec 746: cylinder 1, head 7, sector 11

[kernel]:read_sector lsect: 746, cyl: 1, head: 7, sect: 11, drive: 0

  PID: 2 - sec 747: cylinder 1, head 7, sector 12

[kernel]:read_sector lsect: 747, cyl: 1, head: 7, sect: 12, drive: 0

  PID: 2 - sec 748: cylinder 1, head 7, sector 13

[kernel]:read_sector lsect: 748, cyl: 1, head: 7, sect: 13, drive: 0

  PID: 2 - sec 749: cylinder 1, head 7, sector 14

[kernel]:read_sector lsect: 749, cyl: 1, head: 7, sect: 14, drive: 0

  PID: 2 - sec 750: cylinder 1, head 7, sector 15

[kernel]:read_sector lsect: 750, cyl: 1, head: 7, sect: 15, drive: 0

  PID: 2 - sec 751: cylinder 1, head 7, sector 16

[kernel]:read_sector lsect: 751, cyl: 1, head: 7, sect: 16, drive: 0

  PID: 2 - sec 752: cylinder 1, head 7, sector 17

[kernel]:read_sector lsect: 752, cyl: 1, head: 7, sect: 17, drive: 0

  PID: 2 - sec 753: cylinder 1, head 7, sector 18

[kernel]:read_sector lsect: 753, cyl: 1, head: 7, sect: 18, drive: 0

  PID: 2 - sec 754: cylinder 1, head 7, sector 19

[kernel]:read_sector lsect: 754, cyl: 1, head: 7, sect: 19, drive: 0

  PID: 2 - sec 755: cylinder 1, head 7, sector 20

[kernel]:read_sector lsect: 755, cyl: 1, head: 7, sect: 20, drive: 0

  PID: 2 - sec 756: cylinder 1, head 7, sector 21

[kernel]:read_sector lsect: 756, cyl: 1, head: 7, sect: 21, drive: 0

  PID: 2 - sec 757: cylinder 1, head 7, sector 22

[kernel]:read_sector lsect: 757, cyl: 1, head: 7, sect: 22, drive: 0

  PID: 2 - sec 758: cylinder 1, head 7, sector 23

[kernel]:read_sector lsect: 758, cyl: 1, head: 7, sect: 23, drive: 0

  PID: 2 - sec 759: cylinder 1, head 7, sector 24

[kernel]:read_sector lsect: 759, cyl: 1, head: 7, sect: 24, drive: 0

  PID: 2 - sec 760: cylinder 1, head 7, sector 25

[kernel]:read_sector lsect: 760, cyl: 1, head: 7, sect: 25, drive: 0

  PID: 2 - sec 761: cylinder 1, head 7, sector 26

[kernel]:read_sector lsect: 761, cyl: 1, head: 7, sect: 26, drive: 0

  PID: 2 - sec 762: cylinder 1, head 7, sector 27

[kernel]:read_sector lsect: 762, cyl: 1, head: 7, sect: 27, drive: 0

  PID: 2 - sec 763: cylinder 1, head 7, sector 28

[kernel]:read_sector lsect: 763, cyl: 1, head: 7, sect: 28, drive: 0

  PID: 2 - sec 764: cylinder 1, head 7, sector 29

[kernel]:read_sector lsect: 764, cyl: 1, head: 7, sect: 29, drive: 0

  PID: 2 - sec 765: cylinder 1, head 7, sector 30

[kernel]:read_sector lsect: 765, cyl: 1, head: 7, sect: 30, drive: 0

  PID: 2 - sec 766: cylinder 1, head 7, sector 31

[kernel]:read_sector lsect: 766, cyl: 1, head: 7, sect: 31, drive: 0

  PID: 2 - sec 767: cylinder 1, head 7, sector 32

[kernel]:read_sector lsect: 767, cyl: 1, head: 7, sect: 32, drive: 0


[kernel]:Staging boot image, from base = 0x80, to base = 0x0

[kernel]:Booting image 0 now

,image_table[slot].pid[kernel]:Image is Split


 - - - - - - - - - - - - - - - -

Minix Loader, Version 3.4

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Booting default image in  60

# help

Commands:  set unset device dir ls super partition quit bye cat help ? save clear read verbose default curr boot b 

# partition 0

Invalid device: 0

Couldn't open disk 0

# partition 1

Invalid device: 1

Couldn't open disk 1

# device 0

Invalid device: 0

Error - failed to open 0

# device 1

Invalid device: 1

Error - failed to open 1

# b 0 1



 *********** Minix boot **************


No current device - using default: c0d0p2

Device c0d0p2[4] is current device

Bad or unsupported magic: 0x5379

bootdir var not set, using default: /minix/

Booting from c0d0p2:/minix/

Read error

Failed to boot directory "/minix/"

Read error

Didn't find inode for kernel

Read error

Didn't find inode for mm

Read error

Didn't find inode for fs

Read error

Didn't find inode for mapper

Read error

Didn't find inode for init

 Here we go!

================================================




Relocating remap_supervisor from 0x1FFE to 0xEABC, len 186

Relocating switch_to_minix from 0x6E to 0xEB76, len 4

Relocating code_pte from 0x27 to 0xEB7A, len 9

Relocating data_pte from 0x30 to 0xEB83, len 9

Jumping to remap supervisor page table and launch Minix

Start_phys_page:64, ssp:0xEAAE, new_sp:0xF000, tgt_location:0xFABC


 - - - - - - - - - - - - - - - -

Magic-1 boot loader, Version 3.7

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Active drive: IDE Master

Hit any key for menu .

=============================================

    Magic-1 boot loader command summary

          Version 3.7

---------------------------------------------

S - Set active drive

P - Show image table

3 - Display drive info

L - [p] Load boot image (Intel hex)

Z - [p] Set default boot image

D - [p] Delete boot image

B - Boot an image

R - Read image table from disk

W - [p]Write boot images to disk

Q - [p]Toggle pre-boot pause on zero switches

V - Toggle [kernel] verbose mode

H/? - Display this help screen

=============================================

Magic-1 boot loader [IDE Master] # q

Password? *****

Pause before boot set - (FP switches==0) causes tight pause loop

Magic-1 boot loader [IDE Master] # b 0

Available boot images:

   Slot 0 : Free : 2

   Slot 1 : Free : 3

   Slot 2 : Free : 4

   Slot 3 : Free : 5

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Image table slot to boot? b 0

Error: Invalid/empty slot address: 0

Magic-1 boot loader [IDE Master] #  
</pre>

Cards from manufacturers other than Sandisk - do not correctly display what is stored on them. You can not even see the names of the images that are stored on them. Sandisk cards display information that there are images stored on them, but they load data only to a certain extent, as can be seen on the log. 

The original card along with the Magic-1 system image, which was most likely accidentally modified by one of the programs copying it, here are the logs:

<pre>
=~=~=~=~=~=~=~=~=~=~=~= PuTTY log 2025.02.15 11:42:07 =~=~=~=~=~=~=~=~=~=~=~=


 - - - - - - - - - - - - - - - -

Magic-1 boot loader, Version 3.7

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Active drive: IDE Master

Hit any key for menu .

=============================================

    Magic-1 boot loader command summary

          Version 3.7

---------------------------------------------

S - Set active drive

P - Show image table

3 - Display drive info

L - [p] Load boot image (Intel hex)

Z - [p] Set default boot image

D - [p] Delete boot image

B - Boot an image

R - Read image table from disk

W - [p]Write boot images to disk

Q - [p]Toggle pre-boot pause on zero switches

V - Toggle [kernel] verbose mode

H/? - Display this help screen

=============================================

Magic-1 boot loader [IDE Master] # v

Verbose = 1

Magic-1 boot loader [IDE Master] # 3

Master IDE drive

   Name:            SanDisk SDCFJ-256

   Serial #         012016C2408V5209

   Firmware rev:    HDX 4.06

   Current Cyl:     980

   Current Heads:   16

   Current sec/trk: 32

   Logical Cyl:     980

   Logical Heads:   16

   Logical sec/trk: 32

   LBA supported

   Total MB: 245

Slave IDE drive: none

Compact Flash drive: none

Magic-1 boot loader [IDE Master] # r

[kernel]:read_sector lsect: 2, cyl: 0, head: 0, sect: 3, drive: 0

[kernel]:Reading image table from disk

Magic-1 boot loader [IDE Master] # p

Available boot images:

   Slot 0 : "Milo 3.4", PID = 2, Split - Default image

   Slot 1 : "Mon11.0", PID = 3, Split

   Slot 2 : "Mon12.0", PID = 4, Split

   Slot 3 : "Mon12.1", PID = 5, Split

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Magic-1 boot loader [IDE Master] # b 0

Available boot images:

   Slot 0 : "Milo 3.4", PID = 2, Split - Default image

   Slot 1 : "Mon11.0", PID = 3, Split

   Slot 2 : "Mon12.0", PID = 4, Split

   Slot 3 : "Mon12.1", PID = 5, Split

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Image table slot to boot? b 0

[kernel]:Reading boot image "Milo 3.4" from drive 0

[kernel]:Created PID 2, Code base: 0x80, Data base: 0x80

  PID: 2 - sec 512: cylinder 1, head 0, sector 1

[kernel]:read_sector lsect: 512, cyl: 1, head: 0, sect: 1, drive: 0

  PID: 2 - sec 513: cylinder 1, head 0, sector 2

[kernel]:read_sector lsect: 513, cyl: 1, head: 0, sect: 2, drive: 0

  PID: 2 - sec 514: cylinder 1, head 0, sector 3

[kernel]:read_sector lsect: 514, cyl: 1, head: 0, sect: 3, drive: 0

  PID: 2 - sec 515: cylinder 1, head 0, sector 4

[kernel]:read_sector lsect: 515, cyl: 1, head: 0, sect: 4, drive: 0

  PID: 2 - sec 516: cylinder 1, head 0, sector 5

[kernel]:read_sector lsect: 516, cyl: 1, head: 0, sect: 5, drive: 0

  PID: 2 - sec 517: cylinder 1, head 0, sector 6

[kernel]:read_sector lsect: 517, cyl: 1, head: 0, sect: 6, drive: 0

  PID: 2 - sec 518: cylinder 1, head 0, sector 7

[kernel]:read_sector lsect: 518, cyl: 1, head: 0, sect: 7, drive: 0

  PID: 2 - sec 519: cylinder 1, head 0, sector 8

[kernel]:read_sector lsect: 519, cyl: 1, head: 0, sect: 8, drive: 0

  PID: 2 - sec 520: cylinder 1, head 0, sector 9

[kernel]:read_sector lsect: 520, cyl: 1, head: 0, sect: 9, drive: 0

  PID: 2 - sec 521: cylinder 1, head 0, sector 10

[kernel]:read_sector lsect: 521, cyl: 1, head: 0, sect: 10, drive: 0

  PID: 2 - sec 522: cylinder 1, head 0, sector 11

[kernel]:read_sector lsect: 522, cyl: 1, head: 0, sect: 11, drive: 0

  PID: 2 - sec 523: cylinder 1, head 0, sector 12

[kernel]:read_sector lsect: 523, cyl: 1, head: 0, sect: 12, drive: 0

  PID: 2 - sec 524: cylinder 1, head 0, sector 13

[kernel]:read_sector lsect: 524, cyl: 1, head: 0, sect: 13, drive: 0

  PID: 2 - sec 525: cylinder 1, head 0, sector 14

[kernel]:read_sector lsect: 525, cyl: 1, head: 0, sect: 14, drive: 0

  PID: 2 - sec 526: cylinder 1, head 0, sector 15

[kernel]:read_sector lsect: 526, cyl: 1, head: 0, sect: 15, drive: 0

  PID: 2 - sec 527: cylinder 1, head 0, sector 16

[kernel]:read_sector lsect: 527, cyl: 1, head: 0, sect: 16, drive: 0

  PID: 2 - sec 528: cylinder 1, head 0, sector 17

[kernel]:read_sector lsect: 528, cyl: 1, head: 0, sect: 17, drive: 0

  PID: 2 - sec 529: cylinder 1, head 0, sector 18

[kernel]:read_sector lsect: 529, cyl: 1, head: 0, sect: 18, drive: 0

  PID: 2 - sec 530: cylinder 1, head 0, sector 19

[kernel]:read_sector lsect: 530, cyl: 1, head: 0, sect: 19, drive: 0

  PID: 2 - sec 531: cylinder 1, head 0, sector 20

[kernel]:read_sector lsect: 531, cyl: 1, head: 0, sect: 20, drive: 0

  PID: 2 - sec 532: cylinder 1, head 0, sector 21

[kernel]:read_sector lsect: 532, cyl: 1, head: 0, sect: 21, drive: 0

  PID: 2 - sec 533: cylinder 1, head 0, sector 22

[kernel]:read_sector lsect: 533, cyl: 1, head: 0, sect: 22, drive: 0

  PID: 2 - sec 534: cylinder 1, head 0, sector 23

[kernel]:read_sector lsect: 534, cyl: 1, head: 0, sect: 23, drive: 0

  PID: 2 - sec 535: cylinder 1, head 0, sector 24

[kernel]:read_sector lsect: 535, cyl: 1, head: 0, sect: 24, drive: 0

  PID: 2 - sec 536: cylinder 1, head 0, sector 25

[kernel]:read_sector lsect: 536, cyl: 1, head: 0, sect: 25, drive: 0

  PID: 2 - sec 537: cylinder 1, head 0, sector 26

[kernel]:read_sector lsect: 537, cyl: 1, head: 0, sect: 26, drive: 0

  PID: 2 - sec 538: cylinder 1, head 0, sector 27

[kernel]:read_sector lsect: 538, cyl: 1, head: 0, sect: 27, drive: 0

  PID: 2 - sec 539: cylinder 1, head 0, sector 28

[kernel]:read_sector lsect: 539, cyl: 1, head: 0, sect: 28, drive: 0

  PID: 2 - sec 540: cylinder 1, head 0, sector 29

[kernel]:read_sector lsect: 540, cyl: 1, head: 0, sect: 29, drive: 0

  PID: 2 - sec 541: cylinder 1, head 0, sector 30

[kernel]:read_sector lsect: 541, cyl: 1, head: 0, sect: 30, drive: 0

  PID: 2 - sec 542: cylinder 1, head 0, sector 31

[kernel]:read_sector lsect: 542, cyl: 1, head: 0, sect: 31, drive: 0

  PID: 2 - sec 543: cylinder 1, head 0, sector 32

[kernel]:read_sector lsect: 543, cyl: 1, head: 0, sect: 32, drive: 0

  PID: 2 - sec 544: cylinder 1, head 1, sector 1

[kernel]:read_sector lsect: 544, cyl: 1, head: 1, sect: 1, drive: 0

  PID: 2 - sec 545: cylinder 1, head 1, sector 2

[kernel]:read_sector lsect: 545, cyl: 1, head: 1, sect: 2, drive: 0

  PID: 2 - sec 546: cylinder 1, head 1, sector 3

[kernel]:read_sector lsect: 546, cyl: 1, head: 1, sect: 3, drive: 0

  PID: 2 - sec 547: cylinder 1, head 1, sector 4

[kernel]:read_sector lsect: 547, cyl: 1, head: 1, sect: 4, drive: 0

  PID: 2 - sec 548: cylinder 1, head 1, sector 5

[kernel]:read_sector lsect: 548, cyl: 1, head: 1, sect: 5, drive: 0

  PID: 2 - sec 549: cylinder 1, head 1, sector 6

[kernel]:read_sector lsect: 549, cyl: 1, head: 1, sect: 6, drive: 0

  PID: 2 - sec 550: cylinder 1, head 1, sector 7

[kernel]:read_sector lsect: 550, cyl: 1, head: 1, sect: 7, drive: 0

  PID: 2 - sec 551: cylinder 1, head 1, sector 8

[kernel]:read_sector lsect: 551, cyl: 1, head: 1, sect: 8, drive: 0

  PID: 2 - sec 552: cylinder 1, head 1, sector 9

[kernel]:read_sector lsect: 552, cyl: 1, head: 1, sect: 9, drive: 0

  PID: 2 - sec 553: cylinder 1, head 1, sector 10

[kernel]:read_sector lsect: 553, cyl: 1, head: 1, sect: 10, drive: 0

  PID: 2 - sec 554: cylinder 1, head 1, sector 11

[kernel]:read_sector lsect: 554, cyl: 1, head: 1, sect: 11, drive: 0

  PID: 2 - sec 555: cylinder 1, head 1, sector 12

[kernel]:read_sector lsect: 555, cyl: 1, head: 1, sect: 12, drive: 0

  PID: 2 - sec 556: cylinder 1, head 1, sector 13

[kernel]:read_sector lsect: 556, cyl: 1, head: 1, sect: 13, drive: 0

  PID: 2 - sec 557: cylinder 1, head 1, sector 14

[kernel]:read_sector lsect: 557, cyl: 1, head: 1, sect: 14, drive: 0

  PID: 2 - sec 558: cylinder 1, head 1, sector 15

[kernel]:read_sector lsect: 558, cyl: 1, head: 1, sect: 15, drive: 0

  PID: 2 - sec 559: cylinder 1, head 1, sector 16

[kernel]:read_sector lsect: 559, cyl: 1, head: 1, sect: 16, drive: 0

  PID: 2 - sec 560: cylinder 1, head 1, sector 17

[kernel]:read_sector lsect: 560, cyl: 1, head: 1, sect: 17, drive: 0

  PID: 2 - sec 561: cylinder 1, head 1, sector 18

[kernel]:read_sector lsect: 561, cyl: 1, head: 1, sect: 18, drive: 0

  PID: 2 - sec 562: cylinder 1, head 1, sector 19

[kernel]:read_sector lsect: 562, cyl: 1, head: 1, sect: 19, drive: 0

  PID: 2 - sec 563: cylinder 1, head 1, sector 20

[kernel]:read_sector lsect: 563, cyl: 1, head: 1, sect: 20, drive: 0

  PID: 2 - sec 564: cylinder 1, head 1, sector 21

[kernel]:read_sector lsect: 564, cyl: 1, head: 1, sect: 21, drive: 0

  PID: 2 - sec 565: cylinder 1, head 1, sector 22

[kernel]:read_sector lsect: 565, cyl: 1, head: 1, sect: 22, drive: 0

  PID: 2 - sec 566: cylinder 1, head 1, sector 23

[kernel]:read_sector lsect: 566, cyl: 1, head: 1, sect: 23, drive: 0

  PID: 2 - sec 567: cylinder 1, head 1, sector 24

[kernel]:read_sector lsect: 567, cyl: 1, head: 1, sect: 24, drive: 0

  PID: 2 - sec 568: cylinder 1, head 1, sector 25

[kernel]:read_sector lsect: 568, cyl: 1, head: 1, sect: 25, drive: 0

  PID: 2 - sec 569: cylinder 1, head 1, sector 26

[kernel]:read_sector lsect: 569, cyl: 1, head: 1, sect: 26, drive: 0

  PID: 2 - sec 570: cylinder 1, head 1, sector 27

[kernel]:read_sector lsect: 570, cyl: 1, head: 1, sect: 27, drive: 0

  PID: 2 - sec 571: cylinder 1, head 1, sector 28

[kernel]:read_sector lsect: 571, cyl: 1, head: 1, sect: 28, drive: 0

  PID: 2 - sec 572: cylinder 1, head 1, sector 29

[kernel]:read_sector lsect: 572, cyl: 1, head: 1, sect: 29, drive: 0

  PID: 2 - sec 573: cylinder 1, head 1, sector 30

[kernel]:read_sector lsect: 573, cyl: 1, head: 1, sect: 30, drive: 0

  PID: 2 - sec 574: cylinder 1, head 1, sector 31

[kernel]:read_sector lsect: 574, cyl: 1, head: 1, sect: 31, drive: 0

  PID: 2 - sec 575: cylinder 1, head 1, sector 32

[kernel]:read_sector lsect: 575, cyl: 1, head: 1, sect: 32, drive: 0

  PID: 2 - sec 576: cylinder 1, head 2, sector 1

[kernel]:read_sector lsect: 576, cyl: 1, head: 2, sect: 1, drive: 0

  PID: 2 - sec 577: cylinder 1, head 2, sector 2

[kernel]:read_sector lsect: 577, cyl: 1, head: 2, sect: 2, drive: 0

  PID: 2 - sec 578: cylinder 1, head 2, sector 3

[kernel]:read_sector lsect: 578, cyl: 1, head: 2, sect: 3, drive: 0

  PID: 2 - sec 579: cylinder 1, head 2, sector 4

[kernel]:read_sector lsect: 579, cyl: 1, head: 2, sect: 4, drive: 0

  PID: 2 - sec 580: cylinder 1, head 2, sector 5

[kernel]:read_sector lsect: 580, cyl: 1, head: 2, sect: 5, drive: 0

  PID: 2 - sec 581: cylinder 1, head 2, sector 6

[kernel]:read_sector lsect: 581, cyl: 1, head: 2, sect: 6, drive: 0

  PID: 2 - sec 582: cylinder 1, head 2, sector 7

[kernel]:read_sector lsect: 582, cyl: 1, head: 2, sect: 7, drive: 0

  PID: 2 - sec 583: cylinder 1, head 2, sector 8

[kernel]:read_sector lsect: 583, cyl: 1, head: 2, sect: 8, drive: 0

  PID: 2 - sec 584: cylinder 1, head 2, sector 9

[kernel]:read_sector lsect: 584, cyl: 1, head: 2, sect: 9, drive: 0

  PID: 2 - sec 585: cylinder 1, head 2, sector 10

[kernel]:read_sector lsect: 585, cyl: 1, head: 2, sect: 10, drive: 0

  PID: 2 - sec 586: cylinder 1, head 2, sector 11

[kernel]:read_sector lsect: 586, cyl: 1, head: 2, sect: 11, drive: 0

  PID: 2 - sec 587: cylinder 1, head 2, sector 12

[kernel]:read_sector lsect: 587, cyl: 1, head: 2, sect: 12, drive: 0

  PID: 2 - sec 588: cylinder 1, head 2, sector 13

[kernel]:read_sector lsect: 588, cyl: 1, head: 2, sect: 13, drive: 0

  PID: 2 - sec 589: cylinder 1, head 2, sector 14

[kernel]:read_sector lsect: 589, cyl: 1, head: 2, sect: 14, drive: 0

  PID: 2 - sec 590: cylinder 1, head 2, sector 15

[kernel]:read_sector lsect: 590, cyl: 1, head: 2, sect: 15, drive: 0

  PID: 2 - sec 591: cylinder 1, head 2, sector 16

[kernel]:read_sector lsect: 591, cyl: 1, head: 2, sect: 16, drive: 0

  PID: 2 - sec 592: cylinder 1, head 2, sector 17

[kernel]:read_sector lsect: 592, cyl: 1, head: 2, sect: 17, drive: 0

  PID: 2 - sec 593: cylinder 1, head 2, sector 18

[kernel]:read_sector lsect: 593, cyl: 1, head: 2, sect: 18, drive: 0

  PID: 2 - sec 594: cylinder 1, head 2, sector 19

[kernel]:read_sector lsect: 594, cyl: 1, head: 2, sect: 19, drive: 0

  PID: 2 - sec 595: cylinder 1, head 2, sector 20

[kernel]:read_sector lsect: 595, cyl: 1, head: 2, sect: 20, drive: 0

  PID: 2 - sec 596: cylinder 1, head 2, sector 21

[kernel]:read_sector lsect: 596, cyl: 1, head: 2, sect: 21, drive: 0

  PID: 2 - sec 597: cylinder 1, head 2, sector 22

[kernel]:read_sector lsect: 597, cyl: 1, head: 2, sect: 22, drive: 0

  PID: 2 - sec 598: cylinder 1, head 2, sector 23

[kernel]:read_sector lsect: 598, cyl: 1, head: 2, sect: 23, drive: 0

  PID: 2 - sec 599: cylinder 1, head 2, sector 24

[kernel]:read_sector lsect: 599, cyl: 1, head: 2, sect: 24, drive: 0

  PID: 2 - sec 600: cylinder 1, head 2, sector 25

[kernel]:read_sector lsect: 600, cyl: 1, head: 2, sect: 25, drive: 0

  PID: 2 - sec 601: cylinder 1, head 2, sector 26

[kernel]:read_sector lsect: 601, cyl: 1, head: 2, sect: 26, drive: 0

  PID: 2 - sec 602: cylinder 1, head 2, sector 27

[kernel]:read_sector lsect: 602, cyl: 1, head: 2, sect: 27, drive: 0

  PID: 2 - sec 603: cylinder 1, head 2, sector 28

[kernel]:read_sector lsect: 603, cyl: 1, head: 2, sect: 28, drive: 0

  PID: 2 - sec 604: cylinder 1, head 2, sector 29

[kernel]:read_sector lsect: 604, cyl: 1, head: 2, sect: 29, drive: 0

  PID: 2 - sec 605: cylinder 1, head 2, sector 30

[kernel]:read_sector lsect: 605, cyl: 1, head: 2, sect: 30, drive: 0

  PID: 2 - sec 606: cylinder 1, head 2, sector 31

[kernel]:read_sector lsect: 606, cyl: 1, head: 2, sect: 31, drive: 0

  PID: 2 - sec 607: cylinder 1, head 2, sector 32

[kernel]:read_sector lsect: 607, cyl: 1, head: 2, sect: 32, drive: 0

  PID: 2 - sec 608: cylinder 1, head 3, sector 1

[kernel]:read_sector lsect: 608, cyl: 1, head: 3, sect: 1, drive: 0

  PID: 2 - sec 609: cylinder 1, head 3, sector 2

[kernel]:read_sector lsect: 609, cyl: 1, head: 3, sect: 2, drive: 0

  PID: 2 - sec 610: cylinder 1, head 3, sector 3

[kernel]:read_sector lsect: 610, cyl: 1, head: 3, sect: 3, drive: 0

  PID: 2 - sec 611: cylinder 1, head 3, sector 4

[kernel]:read_sector lsect: 611, cyl: 1, head: 3, sect: 4, drive: 0

  PID: 2 - sec 612: cylinder 1, head 3, sector 5

[kernel]:read_sector lsect: 612, cyl: 1, head: 3, sect: 5, drive: 0

  PID: 2 - sec 613: cylinder 1, head 3, sector 6

[kernel]:read_sector lsect: 613, cyl: 1, head: 3, sect: 6, drive: 0

  PID: 2 - sec 614: cylinder 1, head 3, sector 7

[kernel]:read_sector lsect: 614, cyl: 1, head: 3, sect: 7, drive: 0

  PID: 2 - sec 615: cylinder 1, head 3, sector 8

[kernel]:read_sector lsect: 615, cyl: 1, head: 3, sect: 8, drive: 0

  PID: 2 - sec 616: cylinder 1, head 3, sector 9

[kernel]:read_sector lsect: 616, cyl: 1, head: 3, sect: 9, drive: 0

  PID: 2 - sec 617: cylinder 1, head 3, sector 10

[kernel]:read_sector lsect: 617, cyl: 1, head: 3, sect: 10, drive: 0

  PID: 2 - sec 618: cylinder 1, head 3, sector 11

[kernel]:read_sector lsect: 618, cyl: 1, head: 3, sect: 11, drive: 0

  PID: 2 - sec 619: cylinder 1, head 3, sector 12

[kernel]:read_sector lsect: 619, cyl: 1, head: 3, sect: 12, drive: 0

  PID: 2 - sec 620: cylinder 1, head 3, sector 13

[kernel]:read_sector lsect: 620, cyl: 1, head: 3, sect: 13, drive: 0

  PID: 2 - sec 621: cylinder 1, head 3, sector 14

[kernel]:read_sector lsect: 621, cyl: 1, head: 3, sect: 14, drive: 0

  PID: 2 - sec 622: cylinder 1, head 3, sector 15

[kernel]:read_sector lsect: 622, cyl: 1, head: 3, sect: 15, drive: 0

  PID: 2 - sec 623: cylinder 1, head 3, sector 16

[kernel]:read_sector lsect: 623, cyl: 1, head: 3, sect: 16, drive: 0

  PID: 2 - sec 624: cylinder 1, head 3, sector 17

[kernel]:read_sector lsect: 624, cyl: 1, head: 3, sect: 17, drive: 0

  PID: 2 - sec 625: cylinder 1, head 3, sector 18

[kernel]:read_sector lsect: 625, cyl: 1, head: 3, sect: 18, drive: 0

  PID: 2 - sec 626: cylinder 1, head 3, sector 19

[kernel]:read_sector lsect: 626, cyl: 1, head: 3, sect: 19, drive: 0

  PID: 2 - sec 627: cylinder 1, head 3, sector 20

[kernel]:read_sector lsect: 627, cyl: 1, head: 3, sect: 20, drive: 0

  PID: 2 - sec 628: cylinder 1, head 3, sector 21

[kernel]:read_sector lsect: 628, cyl: 1, head: 3, sect: 21, drive: 0

  PID: 2 - sec 629: cylinder 1, head 3, sector 22

[kernel]:read_sector lsect: 629, cyl: 1, head: 3, sect: 22, drive: 0

  PID: 2 - sec 630: cylinder 1, head 3, sector 23

[kernel]:read_sector lsect: 630, cyl: 1, head: 3, sect: 23, drive: 0

  PID: 2 - sec 631: cylinder 1, head 3, sector 24

[kernel]:read_sector lsect: 631, cyl: 1, head: 3, sect: 24, drive: 0

  PID: 2 - sec 632: cylinder 1, head 3, sector 25

[kernel]:read_sector lsect: 632, cyl: 1, head: 3, sect: 25, drive: 0

  PID: 2 - sec 633: cylinder 1, head 3, sector 26

[kernel]:read_sector lsect: 633, cyl: 1, head: 3, sect: 26, drive: 0

  PID: 2 - sec 634: cylinder 1, head 3, sector 27

[kernel]:read_sector lsect: 634, cyl: 1, head: 3, sect: 27, drive: 0

  PID: 2 - sec 635: cylinder 1, head 3, sector 28

[kernel]:read_sector lsect: 635, cyl: 1, head: 3, sect: 28, drive: 0

  PID: 2 - sec 636: cylinder 1, head 3, sector 29

[kernel]:read_sector lsect: 636, cyl: 1, head: 3, sect: 29, drive: 0

  PID: 2 - sec 637: cylinder 1, head 3, sector 30

[kernel]:read_sector lsect: 637, cyl: 1, head: 3, sect: 30, drive: 0

  PID: 2 - sec 638: cylinder 1, head 3, sector 31

[kernel]:read_sector lsect: 638, cyl: 1, head: 3, sect: 31, drive: 0

  PID: 2 - sec 639: cylinder 1, head 3, sector 32

[kernel]:read_sector lsect: 639, cyl: 1, head: 3, sect: 32, drive: 0

[kernel]:Created PID 2, Code base: 0x80, Data base: 0xA0

  PID: 2 - sec 640: cylinder 1, head 4, sector 1

[kernel]:read_sector lsect: 640, cyl: 1, head: 4, sect: 1, drive: 0

  PID: 2 - sec 641: cylinder 1, head 4, sector 2

[kernel]:read_sector lsect: 641, cyl: 1, head: 4, sect: 2, drive: 0

  PID: 2 - sec 642: cylinder 1, head 4, sector 3

[kernel]:read_sector lsect: 642, cyl: 1, head: 4, sect: 3, drive: 0

  PID: 2 - sec 643: cylinder 1, head 4, sector 4

[kernel]:read_sector lsect: 643, cyl: 1, head: 4, sect: 4, drive: 0

  PID: 2 - sec 644: cylinder 1, head 4, sector 5

[kernel]:read_sector lsect: 644, cyl: 1, head: 4, sect: 5, drive: 0

  PID: 2 - sec 645: cylinder 1, head 4, sector 6

[kernel]:read_sector lsect: 645, cyl: 1, head: 4, sect: 6, drive: 0

  PID: 2 - sec 646: cylinder 1, head 4, sector 7

[kernel]:read_sector lsect: 646, cyl: 1, head: 4, sect: 7, drive: 0

  PID: 2 - sec 647: cylinder 1, head 4, sector 8

[kernel]:read_sector lsect: 647, cyl: 1, head: 4, sect: 8, drive: 0

  PID: 2 - sec 648: cylinder 1, head 4, sector 9

[kernel]:read_sector lsect: 648, cyl: 1, head: 4, sect: 9, drive: 0

  PID: 2 - sec 649: cylinder 1, head 4, sector 10

[kernel]:read_sector lsect: 649, cyl: 1, head: 4, sect: 10, drive: 0

  PID: 2 - sec 650: cylinder 1, head 4, sector 11

[kernel]:read_sector lsect: 650, cyl: 1, head: 4, sect: 11, drive: 0

  PID: 2 - sec 651: cylinder 1, head 4, sector 12

[kernel]:read_sector lsect: 651, cyl: 1, head: 4, sect: 12, drive: 0

  PID: 2 - sec 652: cylinder 1, head 4, sector 13

[kernel]:read_sector lsect: 652, cyl: 1, head: 4, sect: 13, drive: 0

  PID: 2 - sec 653: cylinder 1, head 4, sector 14

[kernel]:read_sector lsect: 653, cyl: 1, head: 4, sect: 14, drive: 0

  PID: 2 - sec 654: cylinder 1, head 4, sector 15

[kernel]:read_sector lsect: 654, cyl: 1, head: 4, sect: 15, drive: 0

  PID: 2 - sec 655: cylinder 1, head 4, sector 16

[kernel]:read_sector lsect: 655, cyl: 1, head: 4, sect: 16, drive: 0

  PID: 2 - sec 656: cylinder 1, head 4, sector 17

[kernel]:read_sector lsect: 656, cyl: 1, head: 4, sect: 17, drive: 0

  PID: 2 - sec 657: cylinder 1, head 4, sector 18

[kernel]:read_sector lsect: 657, cyl: 1, head: 4, sect: 18, drive: 0

  PID: 2 - sec 658: cylinder 1, head 4, sector 19

[kernel]:read_sector lsect: 658, cyl: 1, head: 4, sect: 19, drive: 0

  PID: 2 - sec 659: cylinder 1, head 4, sector 20

[kernel]:read_sector lsect: 659, cyl: 1, head: 4, sect: 20, drive: 0

  PID: 2 - sec 660: cylinder 1, head 4, sector 21

[kernel]:read_sector lsect: 660, cyl: 1, head: 4, sect: 21, drive: 0

  PID: 2 - sec 661: cylinder 1, head 4, sector 22

[kernel]:read_sector lsect: 661, cyl: 1, head: 4, sect: 22, drive: 0

  PID: 2 - sec 662: cylinder 1, head 4, sector 23

[kernel]:read_sector lsect: 662, cyl: 1, head: 4, sect: 23, drive: 0

  PID: 2 - sec 663: cylinder 1, head 4, sector 24

[kernel]:read_sector lsect: 663, cyl: 1, head: 4, sect: 24, drive: 0

  PID: 2 - sec 664: cylinder 1, head 4, sector 25

[kernel]:read_sector lsect: 664, cyl: 1, head: 4, sect: 25, drive: 0

  PID: 2 - sec 665: cylinder 1, head 4, sector 26

[kernel]:read_sector lsect: 665, cyl: 1, head: 4, sect: 26, drive: 0

  PID: 2 - sec 666: cylinder 1, head 4, sector 27

[kernel]:read_sector lsect: 666, cyl: 1, head: 4, sect: 27, drive: 0

  PID: 2 - sec 667: cylinder 1, head 4, sector 28

[kernel]:read_sector lsect: 667, cyl: 1, head: 4, sect: 28, drive: 0

  PID: 2 - sec 668: cylinder 1, head 4, sector 29

[kernel]:read_sector lsect: 668, cyl: 1, head: 4, sect: 29, drive: 0

  PID: 2 - sec 669: cylinder 1, head 4, sector 30

[kernel]:read_sector lsect: 669, cyl: 1, head: 4, sect: 30, drive: 0

  PID: 2 - sec 670: cylinder 1, head 4, sector 31

[kernel]:read_sector lsect: 670, cyl: 1, head: 4, sect: 31, drive: 0

  PID: 2 - sec 671: cylinder 1, head 4, sector 32

[kernel]:read_sector lsect: 671, cyl: 1, head: 4, sect: 32, drive: 0

  PID: 2 - sec 672: cylinder 1, head 5, sector 1

[kernel]:read_sector lsect: 672, cyl: 1, head: 5, sect: 1, drive: 0

  PID: 2 - sec 673: cylinder 1, head 5, sector 2

[kernel]:read_sector lsect: 673, cyl: 1, head: 5, sect: 2, drive: 0

  PID: 2 - sec 674: cylinder 1, head 5, sector 3

[kernel]:read_sector lsect: 674, cyl: 1, head: 5, sect: 3, drive: 0

  PID: 2 - sec 675: cylinder 1, head 5, sector 4

[kernel]:read_sector lsect: 675, cyl: 1, head: 5, sect: 4, drive: 0

  PID: 2 - sec 676: cylinder 1, head 5, sector 5

[kernel]:read_sector lsect: 676, cyl: 1, head: 5, sect: 5, drive: 0

  PID: 2 - sec 677: cylinder 1, head 5, sector 6

[kernel]:read_sector lsect: 677, cyl: 1, head: 5, sect: 6, drive: 0

  PID: 2 - sec 678: cylinder 1, head 5, sector 7

[kernel]:read_sector lsect: 678, cyl: 1, head: 5, sect: 7, drive: 0

  PID: 2 - sec 679: cylinder 1, head 5, sector 8

[kernel]:read_sector lsect: 679, cyl: 1, head: 5, sect: 8, drive: 0

  PID: 2 - sec 680: cylinder 1, head 5, sector 9

[kernel]:read_sector lsect: 680, cyl: 1, head: 5, sect: 9, drive: 0

  PID: 2 - sec 681: cylinder 1, head 5, sector 10

[kernel]:read_sector lsect: 681, cyl: 1, head: 5, sect: 10, drive: 0

  PID: 2 - sec 682: cylinder 1, head 5, sector 11

[kernel]:read_sector lsect: 682, cyl: 1, head: 5, sect: 11, drive: 0

  PID: 2 - sec 683: cylinder 1, head 5, sector 12

[kernel]:read_sector lsect: 683, cyl: 1, head: 5, sect: 12, drive: 0

  PID: 2 - sec 684: cylinder 1, head 5, sector 13

[kernel]:read_sector lsect: 684, cyl: 1, head: 5, sect: 13, drive: 0

  PID: 2 - sec 685: cylinder 1, head 5, sector 14

[kernel]:read_sector lsect: 685, cyl: 1, head: 5, sect: 14, drive: 0

  PID: 2 - sec 686: cylinder 1, head 5, sector 15

[kernel]:read_sector lsect: 686, cyl: 1, head: 5, sect: 15, drive: 0

  PID: 2 - sec 687: cylinder 1, head 5, sector 16

[kernel]:read_sector lsect: 687, cyl: 1, head: 5, sect: 16, drive: 0

  PID: 2 - sec 688: cylinder 1, head 5, sector 17

[kernel]:read_sector lsect: 688, cyl: 1, head: 5, sect: 17, drive: 0

  PID: 2 - sec 689: cylinder 1, head 5, sector 18

[kernel]:read_sector lsect: 689, cyl: 1, head: 5, sect: 18, drive: 0

  PID: 2 - sec 690: cylinder 1, head 5, sector 19

[kernel]:read_sector lsect: 690, cyl: 1, head: 5, sect: 19, drive: 0

  PID: 2 - sec 691: cylinder 1, head 5, sector 20

[kernel]:read_sector lsect: 691, cyl: 1, head: 5, sect: 20, drive: 0

  PID: 2 - sec 692: cylinder 1, head 5, sector 21

[kernel]:read_sector lsect: 692, cyl: 1, head: 5, sect: 21, drive: 0

  PID: 2 - sec 693: cylinder 1, head 5, sector 22

[kernel]:read_sector lsect: 693, cyl: 1, head: 5, sect: 22, drive: 0

  PID: 2 - sec 694: cylinder 1, head 5, sector 23

[kernel]:read_sector lsect: 694, cyl: 1, head: 5, sect: 23, drive: 0

  PID: 2 - sec 695: cylinder 1, head 5, sector 24

[kernel]:read_sector lsect: 695, cyl: 1, head: 5, sect: 24, drive: 0

  PID: 2 - sec 696: cylinder 1, head 5, sector 25

[kernel]:read_sector lsect: 696, cyl: 1, head: 5, sect: 25, drive: 0

  PID: 2 - sec 697: cylinder 1, head 5, sector 26

[kernel]:read_sector lsect: 697, cyl: 1, head: 5, sect: 26, drive: 0

  PID: 2 - sec 698: cylinder 1, head 5, sector 27

[kernel]:read_sector lsect: 698, cyl: 1, head: 5, sect: 27, drive: 0

  PID: 2 - sec 699: cylinder 1, head 5, sector 28

[kernel]:read_sector lsect: 699, cyl: 1, head: 5, sect: 28, drive: 0

  PID: 2 - sec 700: cylinder 1, head 5, sector 29

[kernel]:read_sector lsect: 700, cyl: 1, head: 5, sect: 29, drive: 0

  PID: 2 - sec 701: cylinder 1, head 5, sector 30

[kernel]:read_sector lsect: 701, cyl: 1, head: 5, sect: 30, drive: 0

  PID: 2 - sec 702: cylinder 1, head 5, sector 31

[kernel]:read_sector lsect: 702, cyl: 1, head: 5, sect: 31, drive: 0

  PID: 2 - sec 703: cylinder 1, head 5, sector 32

[kernel]:read_sector lsect: 703, cyl: 1, head: 5, sect: 32, drive: 0

  PID: 2 - sec 704: cylinder 1, head 6, sector 1

[kernel]:read_sector lsect: 704, cyl: 1, head: 6, sect: 1, drive: 0

  PID: 2 - sec 705: cylinder 1, head 6, sector 2

[kernel]:read_sector lsect: 705, cyl: 1, head: 6, sect: 2, drive: 0

  PID: 2 - sec 706: cylinder 1, head 6, sector 3

[kernel]:read_sector lsect: 706, cyl: 1, head: 6, sect: 3, drive: 0

  PID: 2 - sec 707: cylinder 1, head 6, sector 4

[kernel]:read_sector lsect: 707, cyl: 1, head: 6, sect: 4, drive: 0

  PID: 2 - sec 708: cylinder 1, head 6, sector 5

[kernel]:read_sector lsect: 708, cyl: 1, head: 6, sect: 5, drive: 0

  PID: 2 - sec 709: cylinder 1, head 6, sector 6

[kernel]:read_sector lsect: 709, cyl: 1, head: 6, sect: 6, drive: 0

  PID: 2 - sec 710: cylinder 1, head 6, sector 7

[kernel]:read_sector lsect: 710, cyl: 1, head: 6, sect: 7, drive: 0

  PID: 2 - sec 711: cylinder 1, head 6, sector 8

[kernel]:read_sector lsect: 711, cyl: 1, head: 6, sect: 8, drive: 0

  PID: 2 - sec 712: cylinder 1, head 6, sector 9

[kernel]:read_sector lsect: 712, cyl: 1, head: 6, sect: 9, drive: 0

  PID: 2 - sec 713: cylinder 1, head 6, sector 10

[kernel]:read_sector lsect: 713, cyl: 1, head: 6, sect: 10, drive: 0

  PID: 2 - sec 714: cylinder 1, head 6, sector 11

[kernel]:read_sector lsect: 714, cyl: 1, head: 6, sect: 11, drive: 0

  PID: 2 - sec 715: cylinder 1, head 6, sector 12

[kernel]:read_sector lsect: 715, cyl: 1, head: 6, sect: 12, drive: 0

  PID: 2 - sec 716: cylinder 1, head 6, sector 13

[kernel]:read_sector lsect: 716, cyl: 1, head: 6, sect: 13, drive: 0

  PID: 2 - sec 717: cylinder 1, head 6, sector 14

[kernel]:read_sector lsect: 717, cyl: 1, head: 6, sect: 14, drive: 0

  PID: 2 - sec 718: cylinder 1, head 6, sector 15

[kernel]:read_sector lsect: 718, cyl: 1, head: 6, sect: 15, drive: 0

  PID: 2 - sec 719: cylinder 1, head 6, sector 16

[kernel]:read_sector lsect: 719, cyl: 1, head: 6, sect: 16, drive: 0

  PID: 2 - sec 720: cylinder 1, head 6, sector 17

[kernel]:read_sector lsect: 720, cyl: 1, head: 6, sect: 17, drive: 0

  PID: 2 - sec 721: cylinder 1, head 6, sector 18

[kernel]:read_sector lsect: 721, cyl: 1, head: 6, sect: 18, drive: 0

  PID: 2 - sec 722: cylinder 1, head 6, sector 19

[kernel]:read_sector lsect: 722, cyl: 1, head: 6, sect: 19, drive: 0

  PID: 2 - sec 723: cylinder 1, head 6, sector 20

[kernel]:read_sector lsect: 723, cyl: 1, head: 6, sect: 20, drive: 0

  PID: 2 - sec 724: cylinder 1, head 6, sector 21

[kernel]:read_sector lsect: 724, cyl: 1, head: 6, sect: 21, drive: 0

  PID: 2 - sec 725: cylinder 1, head 6, sector 22

[kernel]:read_sector lsect: 725, cyl: 1, head: 6, sect: 22, drive: 0

  PID: 2 - sec 726: cylinder 1, head 6, sector 23

[kernel]:read_sector lsect: 726, cyl: 1, head: 6, sect: 23, drive: 0

  PID: 2 - sec 727: cylinder 1, head 6, sector 24

[kernel]:read_sector lsect: 727, cyl: 1, head: 6, sect: 24, drive: 0

  PID: 2 - sec 728: cylinder 1, head 6, sector 25

[kernel]:read_sector lsect: 728, cyl: 1, head: 6, sect: 25, drive: 0

  PID: 2 - sec 729: cylinder 1, head 6, sector 26

[kernel]:read_sector lsect: 729, cyl: 1, head: 6, sect: 26, drive: 0

  PID: 2 - sec 730: cylinder 1, head 6, sector 27

[kernel]:read_sector lsect: 730, cyl: 1, head: 6, sect: 27, drive: 0

  PID: 2 - sec 731: cylinder 1, head 6, sector 28

[kernel]:read_sector lsect: 731, cyl: 1, head: 6, sect: 28, drive: 0

  PID: 2 - sec 732: cylinder 1, head 6, sector 29

[kernel]:read_sector lsect: 732, cyl: 1, head: 6, sect: 29, drive: 0

  PID: 2 - sec 733: cylinder 1, head 6, sector 30

[kernel]:read_sector lsect: 733, cyl: 1, head: 6, sect: 30, drive: 0

  PID: 2 - sec 734: cylinder 1, head 6, sector 31

[kernel]:read_sector lsect: 734, cyl: 1, head: 6, sect: 31, drive: 0

  PID: 2 - sec 735: cylinder 1, head 6, sector 32

[kernel]:read_sector lsect: 735, cyl: 1, head: 6, sect: 32, drive: 0

  PID: 2 - sec 736: cylinder 1, head 7, sector 1

[kernel]:read_sector lsect: 736, cyl: 1, head: 7, sect: 1, drive: 0

  PID: 2 - sec 737: cylinder 1, head 7, sector 2

[kernel]:read_sector lsect: 737, cyl: 1, head: 7, sect: 2, drive: 0

  PID: 2 - sec 738: cylinder 1, head 7, sector 3

[kernel]:read_sector lsect: 738, cyl: 1, head: 7, sect: 3, drive: 0

  PID: 2 - sec 739: cylinder 1, head 7, sector 4

[kernel]:read_sector lsect: 739, cyl: 1, head: 7, sect: 4, drive: 0

  PID: 2 - sec 740: cylinder 1, head 7, sector 5

[kernel]:read_sector lsect: 740, cyl: 1, head: 7, sect: 5, drive: 0

  PID: 2 - sec 741: cylinder 1, head 7, sector 6

[kernel]:read_sector lsect: 741, cyl: 1, head: 7, sect: 6, drive: 0

  PID: 2 - sec 742: cylinder 1, head 7, sector 7

[kernel]:read_sector lsect: 742, cyl: 1, head: 7, sect: 7, drive: 0

  PID: 2 - sec 743: cylinder 1, head 7, sector 8

[kernel]:read_sector lsect: 743, cyl: 1, head: 7, sect: 8, drive: 0

  PID: 2 - sec 744: cylinder 1, head 7, sector 9

[kernel]:read_sector lsect: 744, cyl: 1, head: 7, sect: 9, drive: 0

  PID: 2 - sec 745: cylinder 1, head 7, sector 10

[kernel]:read_sector lsect: 745, cyl: 1, head: 7, sect: 10, drive: 0

  PID: 2 - sec 746: cylinder 1, head 7, sector 11

[kernel]:read_sector lsect: 746, cyl: 1, head: 7, sect: 11, drive: 0

  PID: 2 - sec 747: cylinder 1, head 7, sector 12

[kernel]:read_sector lsect: 747, cyl: 1, head: 7, sect: 12, drive: 0

  PID: 2 - sec 748: cylinder 1, head 7, sector 13

[kernel]:read_sector lsect: 748, cyl: 1, head: 7, sect: 13, drive: 0

  PID: 2 - sec 749: cylinder 1, head 7, sector 14

[kernel]:read_sector lsect: 749, cyl: 1, head: 7, sect: 14, drive: 0

  PID: 2 - sec 750: cylinder 1, head 7, sector 15

[kernel]:read_sector lsect: 750, cyl: 1, head: 7, sect: 15, drive: 0

  PID: 2 - sec 751: cylinder 1, head 7, sector 16

[kernel]:read_sector lsect: 751, cyl: 1, head: 7, sect: 16, drive: 0

  PID: 2 - sec 752: cylinder 1, head 7, sector 17

[kernel]:read_sector lsect: 752, cyl: 1, head: 7, sect: 17, drive: 0

  PID: 2 - sec 753: cylinder 1, head 7, sector 18

[kernel]:read_sector lsect: 753, cyl: 1, head: 7, sect: 18, drive: 0

  PID: 2 - sec 754: cylinder 1, head 7, sector 19

[kernel]:read_sector lsect: 754, cyl: 1, head: 7, sect: 19, drive: 0

  PID: 2 - sec 755: cylinder 1, head 7, sector 20

[kernel]:read_sector lsect: 755, cyl: 1, head: 7, sect: 20, drive: 0

  PID: 2 - sec 756: cylinder 1, head 7, sector 21

[kernel]:read_sector lsect: 756, cyl: 1, head: 7, sect: 21, drive: 0

  PID: 2 - sec 757: cylinder 1, head 7, sector 22

[kernel]:read_sector lsect: 757, cyl: 1, head: 7, sect: 22, drive: 0

  PID: 2 - sec 758: cylinder 1, head 7, sector 23

[kernel]:read_sector lsect: 758, cyl: 1, head: 7, sect: 23, drive: 0

  PID: 2 - sec 759: cylinder 1, head 7, sector 24

[kernel]:read_sector lsect: 759, cyl: 1, head: 7, sect: 24, drive: 0

  PID: 2 - sec 760: cylinder 1, head 7, sector 25

[kernel]:read_sector lsect: 760, cyl: 1, head: 7, sect: 25, drive: 0

  PID: 2 - sec 761: cylinder 1, head 7, sector 26

[kernel]:read_sector lsect: 761, cyl: 1, head: 7, sect: 26, drive: 0

  PID: 2 - sec 762: cylinder 1, head 7, sector 27

[kernel]:read_sector lsect: 762, cyl: 1, head: 7, sect: 27, drive: 0

  PID: 2 - sec 763: cylinder 1, head 7, sector 28

[kernel]:read_sector lsect: 763, cyl: 1, head: 7, sect: 28, drive: 0

  PID: 2 - sec 764: cylinder 1, head 7, sector 29

[kernel]:read_sector lsect: 764, cyl: 1, head: 7, sect: 29, drive: 0

  PID: 2 - sec 765: cylinder 1, head 7, sector 30

[kernel]:read_sector lsect: 765, cyl: 1, head: 7, sect: 30, drive: 0

  PID: 2 - sec 766: cylinder 1, head 7, sector 31

[kernel]:read_sector lsect: 766, cyl: 1, head: 7, sect: 31, drive: 0

  PID: 2 - sec 767: cylinder 1, head 7, sector 32

[kernel]:read_sector lsect: 767, cyl: 1, head: 7, sect: 32, drive: 0


[kernel]:Staging boot image, from base = 0x80, to base = 0x0

[kernel]:Booting image 0 now

,image_table[slot].pid[kernel]:Image is Split


 - - - - - - - - - - - - - - - -

Minix Loader, Version 3.4

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Booting default image in  60

# help

Commands:  set unset device dir ls super partition quit bye cat help ? save clear read verbose default curr boot b 

# partition 0

Invalid device: 0

Couldn't open disk 0

# partition 1

Invalid device: 1

Couldn't open disk 1

# device 0

Invalid device: 0

Error - failed to open 0

# device 1

Invalid device: 1

Error - failed to open 1

# b 0 1



 *********** Minix boot **************


No current device - using default: c0d0p2

Device c0d0p2[4] is current device

Bad or unsupported magic: 0x5379

bootdir var not set, using default: /minix/

Booting from c0d0p2:/minix/

Read error

Failed to boot directory "/minix/"

Read error

Didn't find inode for kernel

Read error

Didn't find inode for mm

Read error

Didn't find inode for fs

Read error

Didn't find inode for mapper

Read error

Didn't find inode for init

 Here we go!

================================================




Relocating remap_supervisor from 0x1FFE to 0xEABC, len 186

Relocating switch_to_minix from 0x6E to 0xEB76, len 4

Relocating code_pte from 0x27 to 0xEB7A, len 9

Relocating data_pte from 0x30 to 0xEB83, len 9

Jumping to remap supervisor page table and launch Minix

Start_phys_page:64, ssp:0xEAAE, new_sp:0xF000, tgt_location:0xFABC


 - - - - - - - - - - - - - - - -

Magic-1 boot loader, Version 3.7

 - - - - - - - - - - - - - - - -


Master IDE drive: SanDisk SDCFJ-256, LBA supported, 245 MB

Slave IDE drive: none

Compact Flash drive: none


Active drive: IDE Master

Hit any key for menu .

=============================================

    Magic-1 boot loader command summary

          Version 3.7

---------------------------------------------

S - Set active drive

P - Show image table

3 - Display drive info

L - [p] Load boot image (Intel hex)

Z - [p] Set default boot image

D - [p] Delete boot image

B - Boot an image

R - Read image table from disk

W - [p]Write boot images to disk

Q - [p]Toggle pre-boot pause on zero switches

V - Toggle [kernel] verbose mode

H/? - Display this help screen

=============================================

Magic-1 boot loader [IDE Master] # q

Password? *****

Pause before boot set - (FP switches==0) causes tight pause loop

Magic-1 boot loader [IDE Master] # b 0

Available boot images:

   Slot 0 : Free : 2

   Slot 1 : Free : 3

   Slot 2 : Free : 4

   Slot 3 : Free : 5

   Slot 4 : Free : 6

   Slot 5 : Free : 7

   Slot 6 : Free : 8

   Slot 7 : Free : 9

Image table slot to boot? b 0

Error: Invalid/empty slot address: 0

Magic-1 boot loader [IDE Master] #  
</pre>


Need to test This info:<br><br>

https://www.minix3.org/doc/partitions.html

<br>

https://minix1.woodhull.com/current/2.0.4/wwwman/man8/partition.8.html

<br>

https://groups.google.com/g/minix3/c/9Y__od8xIZ0

<br>

https://stackoverflow.com/questions/72088698/why-is-the-size-of-partitions-64m-in-minix-filesystem

<br>

https://minix1.woodhull.com/faq/filesize.html

<br>

https://superuser.com/questions/76044/mounting-minix-filesystem-on-ubuntu

<br>

https://github.com/rafalh/minix_fs

<br>

https://minix1.woodhull.com/faq/mxfromlx.html

<br>

https://manpages.ubuntu.com/manpages/noble/man8/mkfs.minix.8.html 

