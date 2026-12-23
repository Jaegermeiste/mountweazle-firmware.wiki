# Why is my disk busy when I’m not using it?

You closed your file, clicked **Eject**, and your computer still says
the disk is in use. **Leave it plugged in.** A program can be using the
disk even when you can’t see a window for it.

## How do I unplug it safely?

![Save and close your files, then choose Eject. If the disk is busy, stay connected and retry. Unplug only when your computer says it’s safe.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/safe-eject.svg)

1. **Save and close** any files on the disk. Close windows showing its contents too.
2. Choose **Eject** or **Safely Remove** on your computer.
3. **If it says “busy,”** wait about 30 seconds and try Eject again.
   If it still refuses, leave the cable connected and [get help](Getting-help).
4. **Once your computer says it’s safe**, you can unplug the USB cable.

Waiting gives programs time to finish. **Only unplug after your computer
confirms it’s safe.**

If you see a request to **format, repair or initialize** a disk, cancel it.
[See examples of those messages](Before-you-use-a-disk).

## Who else might be using my disk?

Think of the index at the back of a book. You can look up a word there
and jump straight to the right page. Your computer keeps a similar list
so it can find your files quickly.

![A search indexer reads the names of files on a disk and records where they are. Later, searching for Cats finds Cats.txt.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/search-indexer.svg)

The program that builds this list is called a **search indexer**.
It checks file names, where files live and sometimes what’s inside them.
For example, if you remember typing “kittens” but forget which document
you used, the index can help you find it.

Even a tiny disk can stay busy if the indexer keeps a file open.
Antivirus software and other apps can use the disk too.

## Do I need to change anything?

**Usually, no.** If the second eject worked, you’re done.

**Your computer decides what gets searched.** MountWeazle can leave a
hint on its settings disk, but your computer can ignore it. If you want
to skip a disk, **check the search settings on each computer you use**
and change them if needed.

You can still open a disk you’ve told search to skip and browse its
files yourself. Some files may be harder to find using desktop search.
Results vary by computer. Other programs can still write to the disk.

Choose your computer below. Take a picture of the current settings
before changing anything so you can put them back.

### Windows

**Windows Search** is the search indexer on Windows.

[MountWeazle’s optional Windows Search files](https://github.com/Jaegermeiste/mountweazle-firmware/tree/mountweazle-dev/mountweazle/tools/search)
ask Windows Search to skip **both A: and B:** for everyone on the PC.
The setting goes by drive letter. If your floppy appears as **H:**,
it won’t be affected. If another drive gets **A:** later, the setting
will apply to that drive too.

**Check first.** Windows keeps each rule on its own line. Other locations
stay on the list. The Revert file removes both A: and B: rules, even if
someone else added one earlier. If either rule is already there, skip
the two files. The linked guide shows where to look.

### Mac

**Spotlight** is your Mac’s search tool. Open **System Settings → Spotlight → Search Privacy**. If your disk is available, add it to the list.
To undo, remove just the disk you added. [See Apple’s instructions](https://support.apple.com/guide/mac-help/mchl1bb43b84/mac).

Finder may still save hidden files to remember how you like a folder to look.

### Linux with GNOME

**LocalSearch** is GNOME’s search indexer. Open **Settings → Search**
and check the list of places to search. If the disk is listed, turn off
that location. Turn it back on to undo. If it isn’t listed, leave things
as they are.

### Linux with KDE Plasma

**Baloo** is KDE’s search indexer. Open **System Settings** and search
for **File Search**. Linux shows your disk as a folder. Look for the
folder that opens when you click the disk in your file manager.

If that folder is included in File Search, add it to the list of folders
to skip. To undo, remove only the exclusion you added. Be careful to
choose the disk’s own folder so other disks stay searchable.

## Want to know more?

[How computers use hidden files on a disk](https://github.com/Jaegermeiste/mountweazle-firmware/blob/mountweazle-dev/docs/mountweazle/engineering/M1_OS_METADATA.md#what-a-volume-can-request)
goes into the technical details.

[Back to the guide](Home)
