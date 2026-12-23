![MountWeazle](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/MountWeazle-Horizontal-Color.svg)

# Welcome to MountWeazle

**Have a Greaseweazle and want to see your floppy disks in Windows?**
That’s the goal of MountWeazle. There isn’t an installable MountWeazle
release for everyday use yet. You can leave your board exactly as it is.

**MountWeazle requires Greaseweazle V4.1.** Older versions of the board
aren’t supported.

## What would you like to do?

| I want to… | Start here |
|---|---|
| Connect a floppy drive and choose a power supply | [Hardware setup](Hardware-setup) |
| See a floppy drive in File Explorer | [Why there’s no A: or B: yet](What-you-can-do-today) |
| Find a drive that’s missing from the sidebar | [Finding floppy drives in Explorer](Finding-floppy-drives-in-Explorer) |
| Save files from an old disk | [Before you use a disk](Before-you-use-a-disk) |
| Unplug a drive when my computer says “disk busy” | [How to eject safely](Background-search-and-safe-eject) |
| Understand a download or find settings | [What’s available today](What-you-can-do-today) |
| Ask a question or report a problem | [Getting help](Getting-help) |

## How the pieces fit together

Think of a floppy drive as a record player. The disk holds the recording.
The drive reads it. The Greaseweazle board connects the drive to your
computer. The little program on the board is called **firmware**.

With regular Greaseweazle firmware, you use a program on your computer
to talk to the board. MountWeazle aims to add a way for Windows to use
the drive directly. It’s an independent project built on the work of
Keir Fraser and the Greaseweazle community.

**If Windows offers to format a disk you care about, choose Cancel.**
A computer that can’t read a disk doesn’t know whether it’s empty.

![Example Windows prompt asking to format drive A. Choose Cancel, to the right of Format disk.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/windows-format-prompt.svg)

[See the other Windows warnings and what to do](Before-you-use-a-disk)
