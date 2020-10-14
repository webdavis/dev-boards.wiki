As of **September 2020**, USB msd boot for the Raspberry Pi 4B is out of beta! This means
that you can now boot from a device attached via one of the Raspberry Pi 4's USB 3.0
ports, for increased performance across various benchmarks.

# Updating the Firmware

USB msd (mass storage device) boot is available for the Raspberry Pi 4B for the 2020-09-03
and later bootloader version. This means that USB boot is being shipped to the default
raspbian `apt` repo, which means that once you update your Raspberry Pi's firmware, USB
boot will be supported by default. So, enabling it is simple as running a full system
upgrade while booting via a MicroSD card.

Let's get to it!

## Boot from a MicroSD Card

For instructions on booting via a MicroSD Card, check out the
[Booting a Raspberry Pi 4B from a MicroSD Card](Booting-a-Raspberry-Pi-4B-from-a-MicroSD-Card)
guide on this wiki.

Once you have a MicroSD card with some flavor of Raspberry Pi OS on it, plug it into the
Raspberry Pi 4B's MicroSD Card slot and connect a power supply, and the Raspberry Pi
should begin booting.

Once the Raspberry Pi has booted up, login via the default username `pi`, and password
`raspberry`.

## Upgrade the System and Bootloader

Run the following command:

```bash
sudo apt-get update && sudo apt-get full-upgrade -y
```

> This may take a while...

## Verify the Firmware is Up to Date

To verify that the Pi's firmware is up to date, run the following command:

```bash
$ sudo rpi-eeprom-update
BCM2711 detected
VL805 firmware in bootloader EEPROM
BOOTLOADER: up-to-date
CURRENT: Thu 16 Jul 15:15:46 UTC 2020 (1594912546)
 LATEST: Thu 16 Apr 17:11:26 UTC 2020 (1587057086)
 FW DIR: /lib/firmware/raspberrypi/bootloader/critical
VL805: up-to-date
CURRENT: 000138a1
 LATEST: 000138a1
```

Great! The `BOOTLOADER` field says `up-to-date`, and the `CURRENT: 000138a1` and `LATEST:
000138a1` fields match. This indicates that the bootloader is up to date and is the latest
version. If your Pi needs to be updated then the `CURRENT` and
`LATEST` fields won't match. (Pretty straight forward!)

If they don't match then run the following command to update the bootloader:

```bash
$ sudo rpi-eeprom-update -a
```

## Reboot the Pi

For the changes to take effect, the Pi needs to be rebooted.

```bash
$ sudo reboot
```

If it reboots normally then everything should be good. Time to boot from a USB device!


# Flashing an Image to the USB Drive

It's important to note that as of the time of this writing, the only OS that supports
booting from a USB drive on the Raspberry Pi 4B is Raspberry Pi OS. So if you want to use
an alternative Raspberry Pi compatible OS, consult the distros documentation first to make
sure that it supports USB boot on the Raspberry Pi 4B.

## Download the OS image

Go to [Raspberry Pi OS downloads page](https://www.raspberrypi.org/downloads/raspberry-pi-os/),
right click the **Download ZIP** button and copy the link address. In my case
https://downloads.raspberrypi.org/raspios_full_armhf_latest was copied to my system clipboard.

Download the ZIP file with `curl`, like so:

```bash
$ curl -L 'https://downloads.raspberrypi.org/raspios_full_armhf_latest' \
    -o 'raspios_full_armhf_latest.zip'
```

Alternatively, use `wget`:

```bash
$ wget 'https://downloads.raspberrypi.org/raspios_full_armhf_latest' -O 'raspios_full_armhf_latest.zip'
```

## Extract the IMG file

Install the `unzip` tool if you don't have it. On Debian-based systems you can use
`apt-get`:

```bash
$ sudo apt-get install -y unzip
```

> On Mac OS X `unzip` comes preinstalled:

Now extract the image from the ZIP file, like so:

```bash
$ unzip raspios_full_armhf_latest.zip 
```

## Unmounting the USB Drive to Prevent Filesystem Corruption

Since this guide uses `dd` to copy the OS image to the USB Drive, the filesystem on the
USB Drive needs to be unmounted prior to copying the OS image to it. This is because `dd`
writes raw bytes to the filesystem. If the kernel decides to access the filesystem on your
USB Drive while you are writing to it, then your image may become corrupted. If you're
_lucky_, then the image won't boot when you plug it into your Pi. If you are _unlucky_
then it will boot, and you will have strange problems down the road.

### Unmounting on Linux

Use the `lsblk` tool to list the block devices attached to your computer. You should see
the USB Drive listed:

```bash
$ lsblk -fs
sda1                            vfat        boot   4AD7-B4D5
└─sda
sda2                            ext4        rootfs 2887d26c-6ae7-449d-9701-c5a4018755b0
```

Some Linux distros automatically install auto-mounting software that will mount your boot
device as soon as it's recognized by `udev`. If that's the case for your OS then you will
need to manually unmount the USB Drive partitions, like so:

```bash
$ udisksctl unmount -b /dev/sda1
Unmounted /dev/sda1.
$ udisksctl unmount -b /dev/sda2
Unmounted /dev/sda2.
```

> In fact, just to be safe, it's good to be paranoid here and run this command regardless.

### Unmounting on Mac OS X

If you have the defaults set, then Mac OS X will automatically mount the USB Drive. Run
the following command to locate the disk label that the macOS kernel assigned the boot
device:

```bash
$ diskutil list
/dev/disk2 (external, physical):
   #:                       TYPE NAME                  SIZE       IDENTIFIER
   0:     Apple_partition_scheme                      *63.7 GB    disk2
   1:        Apple_partition_map                       4.1 KB     disk2s1
   2:                  Apple_HFS                       4.1 MB     disk2s2
```

Then unmount it from the system, like so:

```bash
$ diskutil unmountDisk /dev/disk2
Unmount of all volumes on disk2 was successful
```

## Flash the Image using dd

`dd` comes installed by default on both Linux and Mac OS X.

Use `dd` to copy the image to the MicroSD Card. Note that it may take `dd` a while to
finish, depending on how big the image is.

```bash
$ sudo dd if=raspios_full_armhf_latest.img of=/dev/mmcblk0
```

Once `dd` finishes copying the image to the USB Drive, make sure your OS didn't remount
the device. If it did then just unmount it one more time.

## Optionally use pv to view the progress of dd

You can use `pv` to view the progress of `dd` while its flashing the image to the MicroSD
Card.

#### Installing pv on Linux

You can install `pv` using `apt-get`:

```bash
$ sudo apt-get install -y pv
```

#### Installing pv on Mac OS X

You can install `pv` using Homebrew:

```bash
$ brew install pv
```

Use `pv` to view the progress of the copy, like so:

#### Flash the image

```bash
$ pv -a -t raspios_full_armhf_latest.img | sudo dd of=/dev/mmcblk0
```

## Booting

Now disconnect the USB Drive from your computer, plug it into your Raspberry Pi's USB 3.0
port and connect a power supply to your Pi. It should boot right up. Consult the [Boot
Issues](Booting-a-Raspberry-Pi-4B-from-USB-Attached-Storage#boot-issues) section if it
doesn't.

# Boot Issues

If your Raspberry Pi 4B doesn't boot successfully, there could be a number of culprits.
You'll have to investigate! I've listed some of the issues that I've had, here.

## Corrupted Filesystem

If it doesn't boot successfully then go back and recopy the OS image to your USB Drive,
**making sure to unmounted the filesystem** prior to doing so.

## The USB device is not Getting Enough Power

This issue is more likely if you are booting from a NVMe SSD via a USB 3.0 to NVMe M.2 SSD
Adapter. If that's the case then you may need to use an external power source to power the
NVMe drive.
