In this document I go over installing Raspberry Pi OS (32-bit) Lite on Raspberry Pi 4B.
This process should work for any Raspberry Pi compatible OS.

Heads up! this guide goes over booting the Raspberry Pi 4B from a MicroSD card. For
instructions on booting the Raspberry Pi 4B from a USB drive see
[Booting-The-Raspberry-Pi-4B-from-a-USB-Drive](Booting-The-Raspberry-Pi-4B-from-a-USB-Drive).

Go to [Raspberry Pi OS downloads page](https://www.raspberrypi.org/downloads/raspberry-pi-os/),
right click the **Download ZIP** button and copy the link address.

## Download the OS image

Download the ZIP file with `curl`, like so:

```bash
$ curl -L 'https://downloads.raspberrypi.org/raspios_full_armhf_latest' -o 'raspios_full_armhf_latest.zip'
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

## Connecting a MicroSD Card

In order to flash the OS image to a MicroSD card, you need to connect the MicroSD card to
your computer somehow. Honestly, it's becoming increasingly unlikely that your computer
will have a MicroSD card port, or even an SD Card port to accomplish this, so I recommend
picking up an SD Card Reader to future proof your installations. This [UGREEN SD Card
Reader](https://www.amazon.com/UGREEN-Reader-Memory-Windows-Simultaneously/dp/B01EFPX9XA/)
works pretty well.

Insert the MicroSD card into the MicroSD card port like so:

<figure>
  <img src='images/misc-parts/UGREEN-USB-3_0-Dual-Slot-Flash-Memory-Card-Reader.jpg'
       title='A UGREEN USB 3.0 Dual Slot Flash Memory Card Reader'
  />
</figure>

Then plug it into the USB port on your computer.

<figure>
  <img src='images/misc-parts/UGREEN-Memory-Card-Reader-Plugged-Into-Laptop.jpg'
       title='A UGREEN USB 3.0 Dual Slot Flash Memory Card Reader'
  />
</figure>

## Unmounting the MicroSD Card to Prevent Filesystem Corruption

Since this guide uses `dd` to copy the OS image to the MicroSD Card, the filesystem on the
MicroSD Card needs to be unmounted prior to copying the OS image to it.  This is because
`dd` writes raw bytes to the filesystem. If the kernel decides to access the filesystem on
your MicroSD Card while you are writing to it, then your image may become corrupted. If
you're _lucky_, then the image won't boot when you plug it into your Pi. If you are
_unlucky_ then it will boot, and you will have strange problems down the road.

### Unmounting on Linux

Use the `lsblk` tool to list the block devices attached to your computer. You should see
the MicroSD Card listed:

```bash
$ lsblk -fs
mmcblk0p1                            vfat        boot   4AD7-B4D5
└─mmcblk0
mmcblk0p2                            ext4        rootfs 2887d26c-6ae7-449d-9701-c5a4018755b0
```

Some Linux distros automatically install auto-mounting software that will mount your boot
device as soon as it's recognized by `udev`. If that's the case for your OS then you will
need to manually unmount the MicroSD Card partitions, like so:

```bash
$ udisksctl unmount -b /dev/mmcblk0p1
Unmounted /dev/mmcblk0p1.
$ udisksctl unmount -b /dev/mmcblk0p2
Unmounted /dev/mmcblk0p2.
```

> In fact, just to be safe, it's good to be paranoid here and run this command regardless.

### Unmounting on Mac OS X

If you have the defaults set, then Mac OS X will automatically mount the MicroSD Card. Run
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

#### Installing pv on Linux using apt-get

```bash
$ sudo apt-get install -y pv
```

#### Installing pv on Mac OS X using Homebrew

```bash
$ brew install pv
```

#### Flash the image

Use `pv` to view the progress of the copy, like so:

```bash
$ pv -a -t raspios_full_armhf_latest.img | sudo dd of=/dev/mmcblk0
```

## Booting

Now disconnect the MicroSD Card from your computer, plug it into your Raspberry Pi's
MicroSD Card slot and connect a power supply to your Pi. It should boot right up.

If it doesn't boot successfully then go back and recopy the OS image to your MicroSD Card,
making sure that the device filesystem is unmounted prior to doing so.
