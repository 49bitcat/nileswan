---
title: 'Troubleshooting'
weight: 40
---

This page lists issues with nileswan which may be encountered, as well as potential solutions.

## Console startup issues

### Console does not turn on

First, please try to check if the console works with a different cartridge. If not, this would imply a fault with the console itself.

If the issue is specific to your nileswan, the most common cause is dirty cartridge contacts, which can happen for example by touching the golden contacts. Clean up any dirt, grease or corrosion on the contacts, then try re-inserting the cartridge.

Another potential cause is voltage ramp-up problems: especially on original "mono" WS consoles, is that the capacitors have aged to a point where voltage ramps up too slowly for the nileswan cartridge to initialize. If the same cartridge works fine on other consoles, this could be one of the reasons. In this situation, it is recommend to replace the console's capacitors.

{{< hint type=caution >}}
If you own a batch 1 nileswan, making a full *reflash* firmware update to version 1.2.0 or newer should help alleviate the problem.
{{< /hint >}}

If the cartridge works on no console, the SPI chip data - particularly the factory FPGA bit stream - may be corrupt. This is a brick scenario which cannot be recovered in software; as such, you will need to use an external SPI chip flasher to resolve it.

Failing all that, there may be an unknown hardware fault with the cartridge itself.

### Console keeps restarting / turning off

There are multiple known kits available for sale, which replace the original console display through a new backlit screen ("IPS screen mod"). Please note that this modification increases power draw by up to 4-7 times over stock. Besides the lower battery life, this is not a problem, assuming the battery can handle the increased load.

One particular kit design is known to tap into the power regulator of the console instead of directly attaching to the battery. This puts particular stress onto the power delivery circuit of the console, and combined with a power draw spike (caused by microcontroller or file system initialization), in rare and extreme cases, can lead to a brown-out. In this case, we recommend trying to mitigate the spike by using the console with a lower IPS display brightness, by trying a different storage card, or a combination of the two. Different batteries may also help.

## Boot loader issues

If the console started successfully, it should display the following screen for a little while as the menu software is loaded from the file system:

![](/docs/nileswan/img/ipl1_boot.png)

### The above screen is not displayed at all / A blank or unrecognizable screen is shown

This issue typically points to SPI chip data corruption.

The factory FPGA and IPL data on the SPI chip may be intact. If so, follow the [Recovery -> Fixing corrupt update data](recovery#fixing-corrupt-update-data) guide, then install the latest firmware update.

If this alone does not help, the factory data is most likely corrupt. In this case, software recovery cannot be guaranteed; as such, you will need to use an external SPI chip flasher to resolve it.

### Console turns off / reboots before finishing the loading process

See "Console keeps restarting / turning off" above for more information.

### Display turns black with white text / An error is displayed

In the case of an error, the screen turns black and an error message is displayed, like so:

![](/docs/nileswan/img/ipl1_error.png)

Here is a list of common error messages:

**Pin contact error**

This can mean one of two issues:

- More commonly, this means a contact issue has been detected on one or more of the cartridge pins. Clean the cartridge contacts and try again.
- Less commonly, it can point towards a PSRAM chip fault. Launch the safe mode menu and use the *board check* or *memory test* option to diagnose the memory chips.

**Storage not ready**

The removable storage card was not detected. Please try re-inserting it.

**Storage I/O error**

The removable storage card was detected, but an error occured while reading from it. This could point to a hardware fault with the card itself.

**FAT filesystem not found**

The removable storage card was detected, but a FAT16/FAT32 file system was not detected.

nileswan does not currently support exFAT file systems or GPT partition tables. If your card is formatted using exFAT, you will need to manually format it to use FAT32. This is typically a problem for cards larger than 32 GiB.

**File not found**

The menu file (`/NILESWAN/MENU.WS`) was not found on the cartridge.

## Other issues

### Persistent data (save data, date/time, ...) corruption

This issue implies the SRAM and/or MCU are not receiving power.

Make sure a battery is inserted and that the battery holds charge. If that does not resolve the issue, it may point to a software bug or hardware fault.
