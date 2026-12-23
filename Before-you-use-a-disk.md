# Before you use a disk

**Start by deciding whether the disk contains anything you want to keep.**
If you’re unsure, treat it as your only copy.

## I found a box of old disks

1. Read the labels. Keep disks from the same set together and note their order.
2. Put aside anything that looks damaged, dirty or moldy. Get advice before putting it in a drive.
3. If you have a working Greaseweazle setup, use the
   [original Greaseweazle guide](https://github.com/keirf/greaseweazle/wiki)
   to plan a read-only copy. If you’re unsure of the disk type or drive setup,
   [ask first](Getting-help). There’s no need to try a MountWeazle test build.

A **disk image** is a file that holds a copy of a disk. Copying the disk
and opening its files are different jobs. You can sometimes make a copy
even when Windows doesn’t understand the original filing system.
Keep the original safe until you’ve checked what you recovered.

## The computer asks to format, initialize or repair the disk

**If you want to keep the files or you’re unsure what’s on the disk, pause.**
Match the words on your screen to the examples below. Drive letters, disk
numbers and button positions can vary. These illustrations show Windows
prompts you might encounter with different kinds of storage.

### You need to format the disk

**Click Cancel.** Windows may offer to format a disk simply because it
can’t read it. Formatting sets up a new filing system and can erase
information needed to find old files.

![Example Windows prompt asking to format drive A. Choose Cancel, to the right of Format disk.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/windows-format-prompt.svg)

### Initialize Disk

**Click Cancel, even if a disk and an option are already selected.**
This is a Disk Management window for setting up a new disk. You don’t
need to choose between MBR and GPT to read an old floppy. Those are two
ways of organizing a disk, and initializing it can erase existing data.

![Initialize Disk example with Disk 2 checked and GPT selected. Click Cancel to the right of OK.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/windows-initialize-disk.svg)

**Disk 2** is just an example. A disk number and a drive letter are
different labels. The window could be asking about another drive entirely.

### There’s a problem with this drive

**Dismiss the small notification with the X, or let it disappear.**
You can do this without starting a repair.

![AutoPlay warning about USB Drive H. The X at the top right dismisses the notification.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/windows-drive-warning.svg)

### Do you want to scan and fix this drive?

**If Windows is still asking permission, close the window with the X.**
If you see **Cancel** instead, use that. Windows might say a repair is
recommended, but a repair can change the information that tells the
computer where your files are.

![Scan and fix prompt for USB Drive H. Close the window with the X in the upper right before starting a repair.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/windows-scan-and-fix.svg)

**Continue without scanning** skips this check. It doesn’t protect the disk
against changes. If the contents matter, plan a read-only copy before
trying repairs.

### What if a repair already started?

If you see a progress bar, the examples above no longer apply. Don’t
pull out the disk, unplug the drive or switch off the computer mid-repair.
Note the exact message, leave personal details out of any screenshots and
[ask for help](Getting-help).

## I’m finished. Can I unplug the drive?

Save your work, close the files and choose **Eject**. If the computer
says the disk is busy, leave the cable connected and
[follow the safe eject guide](Background-search-and-safe-eject).

## I only want to try the software

No floppy is needed to explore this guide. Keep irreplaceable disks
away from experiments. When a release offers a practice exercise,
use a disk you’re happy to lose and follow that version’s instructions.

[Back to the guide](Home)
