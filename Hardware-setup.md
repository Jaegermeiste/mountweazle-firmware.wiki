# Connecting your floppy drives

**MountWeazle requires a Greaseweazle V4.1 board.** Look for **Greaseweazle V4.1**
printed on the board itself. Older revisions, including V4.0,
aren’t supported. If the marking differs or you’re
unsure, stop here and [ask for help](Getting-help). A firmware update
can’t change the hardware revision.

This page explains the physical connections. MountWeazle is still in
development, and qualification on V4.1 is in progress. You don’t need a
disk or a firmware update to follow the diagram.

Keep the **[official Greaseweazle V4.1 setup guide](https://github.com/keirf/greaseweazle/wiki/V4.1-Setup)**
handy for connector orientation, jumper settings and unusual drives.

## What plugs into what?

**Green or purple?** We use green in the diagrams for clarity. These
instructions apply equally to green and purple Greaseweazle V4.1 boards.
Check the **V4.1** marking printed on the board to confirm its revision.

The board translates between the computer and the floppy drive.
Two cables carry messages. Separate power leads supply the electricity.

![A computer talks to Greaseweazle V4.1 over USB-C. A 34-pin ribbon connects the board to one or two drives. One external supply powers the board and the drives on separate leads.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/hardware-connections.svg)

- **Computer to board:** a USB data cable with a USB-C plug at the board end.
  A charge-only cable won’t work.
- **Board to drive:** a wide, flat 34-pin floppy ribbon cable. This cable
  carries signals. It won’t power the motor.
- **Power supply to board and drives:** MountWeazle recommends **one shared
  ATX power supply**. Power the V4.1
  through its **small four-pin floppy power connector (mini Molex)**.
  Give each drive its own power connection from the same supply.

### Installing inside a PC?

#### Which internal USB cable should I buy?

We strongly recommend an **internal USB header to USB-C data
cable**. It plugs into a spare USB connector on your motherboard, so you
won’t have to run a cable out of the case to a rear USB port. Check your
motherboard manual for the header type before buying. A USB-2 header
(usually a black rectangle with 9 pins) is perfectly fine - there is no
speed or throughput advantage to using a USB-3.x header (or beyond).
The Greaseweazle board end needs a USB-C plug.

A **header** is a connector inside your PC. Look for **USB** on the
motherboard and check the diagram in its manual. Other connectors
can look similar. Match the shape and the missing pin, since colors
and USB version names vary.

![The recommended USB 2.0 motherboard header has nine exposed pins. USB 3.0 has 19 pins inside a frame. A front USB-C Type-E header has a keyed slot. The cable needs a USB-C plug at the board end.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/hardware-usb.svg)

If you have the nine-pin header shown on the left, search for
**9-pin USB 2.0 motherboard header to USB-C male data cable**.
The flat end with holes goes on the motherboard. The USB-C plug goes
into the Greaseweazle.

#### Which power plug do I need?

![Mini Molex has four small square holes and fits the V4.1 and most 3½-inch drives. The larger Molex has four round holes and fits many 5¼-inch drives. SATA power has an L-shaped slot.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/hardware-power.svg)

Look at the **drive end** of the power lead. The small four-hole plug
is also called **mini Molex**, **Berg** or **SP4**. The larger four-hole
plug is often called **Molex** or **LP4**. A SATA power plug won’t
connect directly to either floppy power socket.

Check the spare cables that came with your PC’s ATX power
supply first. You may already have a **4-pin Molex-to-floppy (mini Molex)
adapter**. If you have a spare full-size Molex plug, these adapters are
usually inexpensive. Only use modular power supply cables approved for
your exact power supply model.

## Find the right jumper first

**Disconnect USB and switch off and unplug the power supply before touching
any cables or jumpers.** Unplugging USB alone can leave the board powered.

A jumper is a small removable piece that joins two pins. The board normally
comes with **USB 5V ENABLE** fitted, which lets USB power the board.
**For the external power setup shown here, remove the USB 5V ENABLE jumper before connecting
power.** Keep it somewhere safe. USB-C still carries your data.

![Top view of V4.1 with USB-C at the bottom. The mini Molex is at the upper right. USB 5V ENABLE just below it is shown with the jumper removed. The lower arrow points to WRITE-ENABLE. Pin 1 is on the far left of the ribbon socket.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/hardware-v41-jumper-guide.svg)

The separate **WRITE-ENABLE** jumper controls writing to disks. It doesn’t
select a power source. Removing it with the power off adds physical write
protection when you want to preserve an old disk.

## Connect everything with the power off

1. **Leave the drives empty.** Check the board says V4.1 and the
   **USB 5V ENABLE** jumper is off.
2. **Connect the ribbon.** Match the striped edge to **pin 1** at both
   ends. On V4.1, pin 1 is at the end farthest from the mini Molex.
   Check the drive’s own marking too. The connectors can face opposite
   ways. Stop if a plug doesn’t fit easily or you can’t identify pin 1.
3. **Connect the board’s power lead.** Use a correctly wired floppy power
   plug. Check that it covers all four pins without hanging over either
   end. The board uses **5 V**. Never apply 12 V to its 5 V input.
4. **Connect power to the drive or drives.** Read each drive’s label.
   Many 3½-inch drives use 5 V. Older 5¼-inch drives often need both 5 V
   and 12 V. Check that the supply can power everything together.
   If you’re unsure about the plug or voltages, stop before switching on.
5. **Connect the USB data cable** to the board and computer. Recheck the
   connections, then switch on the shared supply. Turn everything off
   and disconnect power again before changing the wiring.

## Which plug do I use on a twisted ribbon?

![Follow the ribbon from the V4.1 board to B before the twist and A after it. Each pair offers a card-edge slot for a typical 5¼-inch drive and a 34-hole socket for a typical 3½-inch drive. Use only one connector per pair.](https://raw.githubusercontent.com/wiki/Jaegermeiste/mountweazle-firmware/images/hardware-ribbon.svg)

**One drive?** Start at the single end marked V4.1 in the picture.
Follow the striped edge past the twist and use the **A:** position
at the far end. The stripe marks pin 1 and stays straight. Only a
small group of wires twists.

**Two drives?** Connect the second drive to the **B:** position
between the board and the twist.

On a five-plug ribbon like this one, choose **one plug from each pair**
you use. The two plugs at the same position are alternatives for the
same drive.

- If the drive has **two rows of pins**, use the **header socket**
  with two rows of holes. This is common on 3½-inch drives.
- If the drive has a **flat circuit board edge with metal contacts**,
  use the **card-edge slot**. This is common on 5¼-inch drives.

A three-plug ribbon has just one plug at each drive position. The twist
still tells you which is A: and which is B:.

These are the usual PC cable positions with standard drive jumper
settings. Windows may assign different letters.

With a straight cable, a combination drive or older equipment, check the
[drive selection guide](https://github.com/keirf/greaseweazle/wiki/Drive-Select).
For two older drives, also check
[drive termination](https://github.com/keirf/greaseweazle/wiki/V4.1-Setup#drive-terminations)
before powering up.

## Should I see a floppy drive in Windows now?

With stock Greaseweazle firmware, Windows may list a serial device instead.
[Here’s why a drive letter may be missing](What-you-can-do-today).
If nothing appears, check for a data-capable USB cable and remember that
the external supply must be on when the USB power jumper is off.

## Before disconnecting the USB cable

If your computer shows a disk, [eject it safely](Background-search-and-safe-eject)
before unplugging the board. Ejecting a disk doesn’t switch off the
board’s separate power supply.

[Before you use a disk](Before-you-use-a-disk) · [Getting help](Getting-help) · [Start here](Home)
