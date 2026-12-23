# What can I use today?

**If you already have a working Greaseweazle, keep using your current setup.**
Visiting this wiki, downloading the project or plugging in your board
doesn’t install MountWeazle.

## Why doesn’t a floppy drive appear in Windows?

The standard Greaseweazle lets a program read the pattern of magnetic signals
on the disk. You might see this called **flux**. Windows normally expects
a drive that can hand it small numbered pieces of data instead.

MountWeazle is working on that translation. A missing A: or B: with a
standard Greaseweazle is expected. Changing a drive letter or formatting
the disk won’t add that translation.

If Windows already recognizes your floppy drive but you can’t find it in the sidebar, [see where to look in File Explorer](Finding-floppy-drives-in-Explorer).

## Do I need to install or configure anything?

No. There’s no MountWeazle setup step, drive profile or settings file
you need to create today. You don’t need to switch firmware or change
Windows security settings to follow development.

If a disk shows up but won’t eject, [learn why it might be busy](Background-search-and-safe-eject).
The search settings in that guide are optional. They won’t make a
missing drive appear.

If you see references to a **diagnostic drive**, that’s a planned place
to check the board and its settings. It’s separate from your floppy.
You haven’t missed a setup step if you can’t see one.

## What do the project updates mean?

- **M0** was a feasibility check. The team could build the original
  Greaseweazle 1.8 software and try out the building blocks for new code.
  That didn’t update anyone’s board.
- **M1** is development work on how the computer and board talk. You may
  see the term **simulated disk**. That means the computer or board
  uses memory or a file to stand in for a real floppy.
- **A release** is a download the project deliberately publishes for
  a stated purpose. Files attached to automated tests are for development.

Check [MountWeazle releases](https://github.com/Jaegermeiste/mountweazle-firmware/releases)
for a version that explicitly supports your board and intended use.
An empty list means there’s nothing to install from this project.
**MountWeazle requires Greaseweazle V4.1.** Older revisions aren’t
supported. See [Hardware setup](Hardware-setup) to identify the board.
Neither a particular drive letter nor support for every disk format is guaranteed.

[Back to the guide](Home) · [Before you use a disk](Before-you-use-a-disk)
