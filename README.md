Reinstalling Windows 11 from scratch on Beelink ME Mini
=======================================================

Very rough and ready notes...

Connect the ME Mini to ethernet.

Use Rufus to create bootable USB stick with Windows 11.

Rufus can retrieve Windows 11 itself but for some reason the Windows site thought I was in a jurisdiction without the rights to download the necessary files.

So instead, I went to <https://www.microsoft.com/en-us/software-download/windows11> and downloaded the ISO version there and then used Rufus to install that.

Note: I tried all this on macOS first using balenaEtcher but for whatever reason this didn't result in a bootable Windows USB stick. So I did it all again on Windows using Rufus.

Download I226-V ethernet driver and stick on a USB stick (you may even be able to put it on the bootable Windows 11 stick).

Change BIOS so USB is top of boot order.

Reboot and nuke existing partitions on 64GB eMMC card.

At some point during the installation process, it'll ask for a network driver, point it at the _containing_ folder of the I226-V ethernet driver (if you go into the folder itself, it'll claim there are no relevant files there).

You can find the driver (select the Windows 11 version) here: <https://www.intel.com/content/www/us/en/products/sku/210599/intel-ethernet-controller-i226v/downloads.html>

This is a bundle of every conceivable Intel ethernet driver. Once you download the retrieved zip the relevant driver is in `Wired_driver_30.4_x64/PRO2500/Winx64/W11`.

Once setup, go to the Beelink website's download section, ignore anything about entering a username and password (press the login button if you want), you can still access the files there.

Go to the the [_Mini ME_ folder](https://dr.bee-link.cn/?dir=uploads%2FMEmini%2F), then into _MEmini-N150-driver_ and download `Driver.zip`.

**Update:** don't do steps 5 and 6 below - jump on to Intel-GNA-Driver and Inovation-Platform-Framerwork.

Once unpacked, you'll find:

1. Intel(R) Dual Band Wireless AX101 - install to add WiFi.
2. Intel(R) UHD Graphics - in there, you'll find `win64.zip` (watch out, on Windows it looks like a normal folder, so I was a bit confused when I double clicked the installer and it started unpacking something, but it was Windows unpacking the containing `.zip` so I could actually run the installer). It had a checkbox for a "clean installation" which I ticked. It's extremely slow, when I clicked _show details_, it just seemed to be stuck on installing `iigd_dch.inf`. But finishes after about 5 mins (and you have to reboot).
3. Intel(R) Serial IO Controller - go into the SerialIO subfolder and double-click SetupSerialIO. This installs GPIO, SPI, UART and I2C drivers.
4. Chipset - double-click SetupChipset. This resolved no missing drivers but I suspect it's a must to install, ChatGPT brought it up as something that has to be installed.
5. Intel(R) Management Engine Interface - right clicking on heci and selecting install or selecting the _Base System Device_ in Device Manager and going for _Update Driver_ and pointing it at this directory didn't work.
6. I downloaded Intel Management Engine drivers for Windows 11 here: <https://www.intel.com/content/www/us/en/download/682431/intel-management-engine-drivers-for-windows-10-and-windows-11.html> but that didn't resolve any missing drivers either.
7. Tried the Intel-GNA-Driver (not in the N150 folder but at the top-level) - amazingly that did address the driver for the "Base System Device".
8. And the Inovation-Platform-Framerwork (also at top-level) resolved the last missing driver (for the "PCI Data Acquisition and Signal Processing Controller").

So, of the various drivers in _MEmini-N150-driver_, this left the audio and bt ones but Windows seemed to be able to find suitable versions itself for these so I didn't install them.

At this point, I ran Disk Cleanup - I selected everythig but the only significant saving was 2.53GB for "Delivery Optimization Files" and at the end of all this 19GB of the eMMC were left free.

Then I went to Settings / System / Windows update / Advanced options / Optional updates and selected the Bluetooth and Display drivers to be updated. The Bluetooth driver updated almost instantly, the Display took some time to download and then stayed stuck on "Installing 0%" for a long time before the screen blinked and the resolution changed before changing back to what it had been and that was the installation done.
My ME Mini would sometimes boot to some kind of BIOS prompt, entering exit would seem to get me back to the same thing but entering exit the second time would proceed to the green-screen style BIOS where if I selected Discard change & Reset (or Save changes & Reset), it would boot to the OS (selected Save/Discard & Exit doesn't achieve the same result).
33

BIOS
----

Typing Win+R and entering msinfo32 showing the "System Information", in the main panel the BIOS version showed as:

> American Megatrends International, LLC M1V305, 25.06.2025.

On the ME Mini downloads page, there's a BIOS subfolder that contains:

* M1V3* BIOS versions.
* M1V4* BIOS versions.
* M95A* BIOS versions.

From the [Blog update](https://www.bee-link.com/blogs/all/beelink-april-may-bios-update-summary) covering some of the earlier M1V3 and M1V4, it's clear the M1V4 updates are strictly only for a 16GB version of the ME Mini (that I haven't seen released on the international market).

And as the M95A01 version is marked as an "original BIOS", in the same way as the M1V303 version is, I presume this is also for a distinct variant of the ME Mini.

So my version was M1V305 and there was no M1V306 version, so I downloaded the M1V307 version (I'm hoping it's always safe to update to the latest version without having to install intermediary versions like the non-available M1V306).

So I downloaded the M1V307 `.zip` and unpacked it and read the `.docx` (at the same level as the `.zip`).

I didn't believe that the USB stick needed to be formatted as FAT32 or named WINPE but using ExFAT (macOS doesn't support FAT32) definitely didn't work. So I formatted it as FAT32 and named the volume WINPE on Windows. Restarted, hit F7 until the Boot Manager menu came up and selected the row that clearly corresponded to my USB stick (it included the name of the drive - a Kingston Datatraveler). Unlike stated in the `.docx` instructions, I could just leave it then to automatically pick up the BIOS update. It then reboots and unfortunately (presumably because I've got BIOS set to boot from USB), it just did the whole update again so second time when it rebooted, I pulled out the USB drive when it was clearly showing the Beelink logo (and just before it would have tried to boot off the USB drive once more).

Now, on running msinfo32 again, it showed version M1V307.
