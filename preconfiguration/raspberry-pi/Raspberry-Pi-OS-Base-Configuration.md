This page documents my base configuration for a dev board running Raspberry Pi OS. I view
the steps taken here as a default configuration for my Pi's.

> **Heads up!**  
> This guide assumes you already have an installation medium with Raspberry Pi OS flashed
> to it. Specifically, all of the configuration in this guide was done on Raspberry Pi OS
> (32-bit) Lite, but these steps should work on any Debian-based Raspberry Pi OS version.
> If you don't have an installation medium with a Raspberry Pi OS version flashed to it,
> then I recommend following the steps in my [Booting a Raspberry Pi 4B from a MicroSD
> Card](Booting-a-Raspberry-Pi-4B-from-a-MicroSD-Card) guide to set one up, before moving
> on.

# Preboot

The steps taken in this section should be done prior to booting Raspberry Pi OS on the
Raspberry Pi. Your installation medium (e.g. a MicroSD Card) should be plugged into your
development computer with Raspberry Pi OS flashed to it. The `boot` partition should be
mounted on your development computer. If your development computer is a Linux distro, you
can run the following command to locate the block device that contains the `boot`
partition.

```bash
$ lsblk -fs
mmcblk0p1        vfat       boot   4AD7-B4D5
└─mmcblk0
mmcblk0p2        ext4       rootfs 2887d26c-6ae7-449d-9701-c5a4018755b0
└─mmcblk0
```

Now mount the `boot` partition, like so:

```bash
$ udisksctl mount -b /dev/mmcblk0p1
Mounted /dev/mmcblk0p1 at /media/user/boot
```

The partition should be mounted somewhere on your root filesystem. Mine mounted at
`/media/user/boot`.

## Connecting To The WLAN At Boot

By default, the `wlan0` interface is DOWN on a fresh Raspberry Pi OS installation. You may
think that it would be as simple as turning the `wlan0` interface on, but that's not the
case with wireless capable RPi's!

When you try to turn the interface on you get the following error:

```bash
$ sudo ip link set wlan0 up
RTNETLINK answers: Operation not possible due to RF-kill
```

### Investigation

This error happens because the boot scripts on Raspberry Pi OS soft-block the wireless
card until you set your country code using: `raspi-config` -> `Localisation Options` ->
`Change WLAN Country`.

Once you set the WLAN Country Code, the boot scripts issue an `rfkill` command to unblock
the wireless card when the Pi boots. That `rfkill` command alters the flags in the
`/var/lib/systemd/rfkill` directory.

However, there's is another way to fix this that it more automation friendly. There is a
service `/lib/systemd/system/raspberrypi-net-mods.service` which has the following
contents:

```ini
[Unit]
Description=Copy user wpa_supplicant.conf
ConditionPathExists=/boot/wpa_supplicant.conf
Before=dhcpcd.service
After=systemd-rfkill.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/mv /boot/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf
ExecStartPost=/bin/chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
ExecStartPost=/usr/sbin/rfkill unblock wifi

[Install]
WantedBy=multi-user.target
```

This service looks for a `/boot/wpa_supplicant.conf` file, copies it to
`/etc/wpa_supplicant/wpa_supplicant.conf`, and then uses `rfkill` to unblock the wireless card.

### The fix

The fix is simple: create a `/boot/wpa_supplicant.conf` file prior to booting the Pi.

Compose a `wpa_passphrase.conf` file, like so:

```bash
$ tmp=$(mktemp -d)
$ pushd $tmp
/tmp/tmp.9zygfPuoR8 /path/to/original_directory
$ cat <<EOF | tee wpa_supplicant.conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
# Configure roaming such that wpa_supplicant scans the network for APs every 30 seconds
# when the WiFi signal is below 70%, and every 3600 seconds otherwise.
bgscan="simple:30:-70:3600"

EOF
```

Then generate and append an encrypted WPA PSK to the file using `wpa_passphrase`:

```bash
$ wpa_passphrase 'ssid' 'passphrase' >> wpa_supplicant.conf
# wpa_passphrase stupidly prints the unhashed psk to stdout, so remove it with sed.
$ sed -i '/#psk/d' wpa_supplicant.conf
```

The contents of the `wpa_supplicant.conf` file should now look like this:

```conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
# Configure roaming such that wpa_supplicant scans the network for APs every 30 seconds
# when the WiFi signal is below 70%, and every 3600 seconds otherwise.
bgscan="simple:30:-70:3600"

network={
	ssid="ssid"
	psk=2b1d17285c5410ed5eabe7151291b9744af3182b0eb8af20cc4edd325928e7a2
}
```

Copy the file to the `/media/user/boot` directory:

```bash
$ mv wpa_supplicant.conf /media/user/boot/
```

From the `$tmp` directory (that you are currently in), securely erase the
`wpa_supplicant.conf` file.

```bash
$ shred --random-source=/dev/urandom --iterations=1 -u "wpa_supplicant.conf"
$ popd
```

### What if your Pi still doesn't connect to WiFi?

From a booted Pi, you can troubleshoot the `wpa_supplicant` daemon by running it in the
foreground with debug enabled.

```bash
$ wpa_supplicant -c /etc/wpa_supplicant.conf -iwlan0 -d
```

### While you're at it, enable SSH

It's helpful to be able to connect to the Pi using SSH.

During the boot process Raspberry Pi OS will execute
`/lib/systemd/system/sshswitch.service`, which has the following contents:

```ini
[Unit]
Description=Turn on SSH if /boot/ssh is present
ConditionPathExistsGlob=/boot/ssh{,.txt}
After=regenerate_ssh_host_keys.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c "systemctl enable --now ssh && rm -f /boot/ssh ; rm -f /boot/ssh.txt"

[Install]
WantedBy=multi-user.target
```

This service starts SSH if a `/boot/ssh` file is present during boot. Therefore, all
that's needed to enable SSH during boot is to create an `ssh` file in the `/boot`
directory. Go ahead and create it.

```bash
$ touch /media/user/boot/ssh
```

### Optionally set a static IP address

If you are only going to use the Pi on a LAN that you are familiar with, then it may be
worth it to set a static IP address so that you can easily find it on the network. To do
this you can add your settings to the `/etc/network/interfaces` file.

I generally use a configuration similar to the following:

```conf
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

##
# This Raspberry Pi has the following network interfaces:
#
# - eth0: The ethernet port directly attached to the PCB.
# - wlan0: The WiFi card soldered onto the PCB.
#
# Run the following command to list the available interfaces of the device:
#
#   $ ls /sys/class/net/
##

# The WiFi connection for WLAN connectivity.
auto wlan0
iface wlan0 inet static
    address 10.0.0.143/24
    netmask 255.255.255.0
    gateway 10.0.0.1
    dns-nameservers 8.8.8.8 8.8.4.4

# The ethernet connection for LAN connectivity.
auto eth0
iface eth0 inet static
    address 10.0.0.142/24
    netmask 255.255.255.0
    gateway 10.0.0.1
    dns-nameservers 8.8.8.8 8.8.4.4
```

> **Caution!**  
> Don't just copy and paste the configuration above. Make sure to replace the gateway for
> each interface with your routers private LAN IP address.

## Enable The Serial Console

For those times that you don't have an internet connection, nor access to a monitor with
an HDMI cable, it's helpful to be able to connect to your Pi using a serial console.

Pi's can be configured to host a serial console on one of their UARTs. You can then
connect to the serial console by interfacing with which ever GPIO pins the UART is present
on.

But your options for setting up serial console access depends on what Raspberry Pi model
you are using.

> **Extra Reading!**  
> Before going any further you may want to consult the Raspberry Pi [UART
> configuration](https://www.raspberrypi.org/documentation/configuration/uart.md) page,
> and also read through the `/boot/overlays/README`, to find out what is the best method
> for your Pi.

The Raspberry Pi models: - 3, 4, and Zero W use the mini UART as their primary UART, and
PL011 as their secondary UART. You can configure these models to use either of these
UARTs, and which one you should pick depends on your use case. For the Raspberry Pi 4B you
have even more UARTs to choose from, and picking the right one can be difficult. This
[Stack Exchange answer](https://raspberrypi.stackexchange.com/a/107780) is helpful for
deciding which one to use.

I usually pick which UART I want to use by answering the following question. **"Do I need
access to bluetooth or not?**

### If bluetooth access IS needed

Then I put the following line in the `media/user/boot/config.txt` file.

```text
enable_uart=1
```

This enables the access to a serial console using the mini UART on GPIO pins 14 (Tx) and
15 (Rx). The mini UART comes with [reduced functionality](), but is generally fine for a
serial console connection.

### If bluetooth access is NOT needed

Then I put the following line in the `media/user/boot/config.txt` file.

```text
enable_uart=1
```

And once I've booted into Raspberry Pi OS for the first time I remove the line
`enable_uart=1` in the `/boot/config.txt` file, and put the following line in it instead:

```text
btoverlay=disable-bt
```

Then I run the following command to instruct Raspberry Pi OS to not configure the
Bluetooth Modems:

```bash
$ sudo systemctl disable hciuart
```

and reboot for the changes to take effect.

This will switch the PL011 UART from the bluetooth controller to GPIO pins 14 (Tx) and 15
(Rx), which disables bluetooth on the board. If you don't need bluetooth then it's not a
big deal and you get a more efficient UART.

## Time To Boot

Unmount the boot paritition.

```bash
$ udisksctl unmount -b /dev/mmcblk0p1
Unmounted /dev/mmcblk0p1.
```

Insert the installation medium (e.g. MicroSD card) with Raspberry Pi OS on it into the Pi
and power it on.

> **Attention!**  
> That's it for the preboot configuration part of this guide. The rest of the steps in
> this guide require that the Pi is booted and that _you are logged into it_.

# Login

Remember that we enabled SSH, so you can log into Raspberry Pi OS using SSH. However, in
order to do this, you need to know the IP address of the Pi interface on your LAN. You can
either find the IP by logging into your router, or if you set a static IP then you can use
whatever you set it to. I'll assume you set a static IP.

From another machine on your LAN, run the following command to login using SSH:

```bash
$ ssh pi@10.0.0.143
```

## Change The Default User Account

Raspberry Pi OS comes with the default user account `pi`, with the password `raspberry`.
For security reasons it's a good idea to change these.

Begin by first logging in to Raspberry Pi OS using the default username and password:

```bash
Raspbian GNU/Linux 10 raspberrypi ttyS0

raspberrypi login: pi
Password:
Last login: Mon Oct 19 22:59:22 BST 2020 on ttyS0
Linux raspberrypi 5.4.51-v7l+ #1333 SMP Mon Aug 10 16:51:40 BST 2020 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

SSH is enabled and the default password for the 'pi' user has not been changed.
This is a security risk - please login as the 'pi' user and type 'passwd' to set a new password.
```

### Enable the root account

It's impossible to rename an account that you are currently logged into. So the easiest
way to accomplish renaming the user account is by logging into `root`.

But you can't login to the `root` account until you've enabled it. You can enable it by
assigning it a password, like so:

```bash
$ sudo passwd root
New password: **********
Retype new password: **********
```

Create a secure password for `root` and store it somewhere.

Now change to the `root` account using the password you just created.

```bash
$ sudo su -
```

### Rename the default user account

The benefit of renaming the default user account (`pi`), instead of creating a new one and
then deleting `pi`, is that you don't have go reassign the new user account to all of the
groups that the default account was assigned to. In a production setting you may want to
manually assign the user account to groups one at a time and really think about what
attack vectors each presents for the user account. However, for dev boards that I am
constantly experimenting with, it makes sense to stick with the defaults.

Rename the default `pi` account by running the following command:

```bash
$ usermod -l user pi
```

Now change the user's home directory and move all of the contents of the original home
directory to the new users home directory by running this command:

```bash
$ usermod -m -d /home/user user
```

Create the user group and add the new user to it.

```bash
$ groupadd user
$ usermod -g user user
```

### Change the default password

Run the following command to change the new user's account password:

```bash
$ passwd user
Changing password for user.
Current password: raspberry
New password: **********
Retype new password: **********
passwd: password updated successfully
```

Now it's time to logout.

```bash
$ root@raspberry:# logout
$ user@raspberry:$ logout
Shared connection to 10.0.0.143 closed.
```

## Secure The SSH Connection

It's risky to login over SSH using a password. It's more secure to authenticate using an
SSH key pair. In this section you will be setting up a secure SSH connection.

### Copy over your SSH public key

First create the `~/.ssh` directory.

```bash
$ ssh user@10.0.0.143 mkdir ~/.ssh
```

Run the following command to copy your public key from your machine to the Pi.

```bash
$ scp ~/.ssh/id_rsa.pub user@10.0.0.143:~/.ssh/
```

Then login to the Pi again.

```bash
$ ssh user@10.0.0.143
```

### Configure SSH Server

Set the contents of `/etc/ssh/sshd_config` to the following:

```conf
Port 7888
LogLevel VERBOSE
PermitRootLogin no
PasswordAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
```

### Create the sshusers group

I find that it's easier to manage who is allowed to connect to my machines using a
dedicated `sshusers` group and the `AllowGroups` option in the `/etc/ssh/sshd_config`
file.

First create the group:

```bash
$ sudo groupadd sshusers
```

Then add your username to this group:

```bash
$ usermod -a -G sshusers user
```

Append the following option to the end of the `/etc/ssh/sshd_config` file:

```conf
AllowGroups sshusers
```

Restart the SSH service.

```bash
$ sudo systemctl restart ssh.service
```

This should have kicked you out of the SSH session.

SSH back into the machine using publickey authentication.

```bash
$ ssh -i ~/.ssh/id_rsa user@10.0.0.143
```

## Authorize The User For No Password sudo Access

Create the file `/etc/sudoers.d/01_sudoers` with the following contents, using the
following command to initiate the edit:

```bash
$ sudo visudo -f /etc/sudoers.d/01_sudoers
```

```ini
# Set the default editor used by visudo, and do not allow visudo to use EDITOR/VISUAL.
Defaults editor=/usr/bin/rvim, !env_editor

# Allow members of group wheel to execute any command.
%wheel ALL=(ALL) ALL

# Authorize user to have sudo access without requiring a password.
Defaults:user !authenticate

# Replace feedback with humorous insults.
Defaults insults
```

## Setup The Hostname

Change the hostname. by editing the `/etc/hosts` file to the following contents:

```conf
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters

127.0.1.1       newhostname.localdomain newhostname
```

Then run the following command:

```bash
$ sudo hostnamectl set-hostname newhostname
```

Test the change with the `getent` command:

```bash
$ getent hosts
127.0.0.1       localhost
127.0.0.1       localhost ip6-localhost ip6-loopback
127.0.1.1       newhostname.localdomain newhostname
```

## Install The Latest Upgrades

Update the package repository and install the latest updates for the OS.

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

### Ensure that the firmware is up to date

Run the following command:

```bash
sudo apt-get update && sudo apt-get full-upgrade -y
```

> **Note**  
> If the firmware does need to be updated, then this may take a while...

### Verify the firmware is up to date

To verify that the Pi's firmware is up to date, run the following command:

```bash
$ sudo rpi-eeprom-update
BCM2711 detected
Dedicated VL805 EEPROM detected
BOOTLOADER: up-to-date
CURRENT: Thu  3 Sep 12:11:43 UTC 2020 (1599135103)
 LATEST: Thu  3 Sep 12:11:43 UTC 2020 (1599135103)
 FW DIR: /lib/firmware/raspberrypi/bootloader/critical
VL805: up-to-date
CURRENT: 000138a1
 LATEST: 000138a1
```

Great! The `BOOTLOADER` field says `up-to-date`, and the `CURRENT: 000138a1` and `LATEST:
000138a1` fields match. This indicates that the bootloader is up to date and is the latest
version. If your Pi needs to be updated then the `CURRENT` and `LATEST` fields won't
match. (Pretty straight forward!)

If they don't match then run the following command to update the bootloader:

```bash
$ sudo rpi-eeprom-update -a
```

## Configure Some Basic Tooling

There are some basic tools that should be installed on every Pi, regardless of the use case.

```bash
$ sudo apt-get install -y neovim git build-essential
```

## Configure A UFW firewall

Install UFW:

```bash
$ sudo apt-get install -y ufw
```

By default UFW will deny all incoming connections, and allow all outgoing connections.

If you plan on using IPv6 addresses on your Pi, then UFW support for IPv6 will have to be
enabled. Run the following command to ensure IPv6 is enabled:

```bash
$ sudo sed -i 's/IPV6=no/IPV6=yes/' /etc/default/ufw
```

UFW will now be configured to write both IPv4 and IPv6 firewall rules.

### Reverting to the defaults

If at any point you want to reset UFW to its defaults, then run the following
command:

```bash
$ sudo ufw reset
Resetting all rules to installed defaults. Proceed with operation (y|n)? y
Backing up 'user.rules' to '/etc/ufw/user.rules.20201015_205956'
Backing up 'before.rules' to '/etc/ufw/before.rules.20201015_205956'
Backing up 'after.rules' to '/etc/ufw/after.rules.20201015_205956'
Backing up 'user6.rules' to '/etc/ufw/user6.rules.20201015_205956'
Backing up 'before6.rules' to '/etc/ufw/before6.rules.20201015_205956'
Backing up 'after6.rules' to '/etc/ufw/after6.rules.20201015_205956'
```

### Allow SSH connections

UFW comes with a built in OpenSSH profile.

If you want to change the behavior of the OpenSSH profile, then edit the
`/etc/ufw/applications.d/openssh-server` file prior to enabling it. For example, you can
edit the file so that the OpenSSH profile uses port `7888` instead of the default port
`22`, like so:

```ini
[OpenSSH]
title=Secure shell server, an rshd replacement
description=OpenSSH is a free implementation of the Secure Shell protocol.
ports=7888/tcp
```

Then start the OpenSSH profile:

```bash
$ sudo ufw allow "OpenSSH"
```

### Fix UFW and iptables-persistent conflict

Sometimes I deploy Docker containers on my Pi's. Docker uses `iptables-persistent` to
manager the same firewall as UFW. This presents a boot time conflict between the two
firewall services.

If Docker is enabled at boot time, then it will start `iptables-persistent`, which will
prevent UFW from starting. To fix this you need to alter the `/lib/systemd/system/ufw.service`
file to instruct UFW to start after `iptables-persistent`.

> **But why not just use `iptables-persistent` instead of UFW?**  
> Personally, I think UFW is much easier to use. Also, UFW does a lot of the work for you.
> `iptables-persistent` is powerful, but complex.

Before you change the original service file, you should make a backup of it:

```bash
$ sudo cp /lib/systemd/system/ufw.service /lib/systemd/system/ufw.service.original
```

Now add the `After=netfilter-persistent.service` option to the
`/lib/systemd/system/ufw.service` file so that the file contents look like the following:

```ini
[Unit]
Description=Uncomplicated firewall
Documentation=man:ufw(8)
DefaultDependencies=no
Before=network.target
After=netfilter-persistent.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/lib/ufw/ufw-init start quiet
ExecStop=/lib/ufw/ufw-init stop

[Install]
WantedBy=multi-user.target
```

### Configure logging

Turn on logging and set the logging level to `medium`. This makes it easier to figure out
what's going on with the firewall:

```bash
$ sudo ufw logging medium
Logging enabled
```

### Enable UFW

```bash
$ sudo ufw enable
Firewall is active and enabled on system startup
```

### Check the status

Ensure the desired firewall rules are set:

```bash
$ sudo ufw status verbose
Status: active
Logging: on (medium)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
7888/tcp (OpenSSH)         ALLOW IN    Anywhere
7888/tcp (OpenSSH (v6))    ALLOW IN    Anywhere (v6)
```

## Install SSH Security Modules

Enabling SSH on your device creates a vector of attack and paints your devices as a
potential target on a network.

If you want to test this out just go expose a service over public internet, set a
relatively strong account password, allow incoming SSH connections via port 22 (or
whatever you changed your port to) on your firewall, and then run `tail -f
/var/log/auth.log` and you will see systematic and periodic failed login attempts to your
machine. These periodic login attempts represent brute force attacks by bots and malicious
users.

Fail2Ban can stuff this attack vector by automatically banning an attackers network
address on your `iptables` firewall once that attacker has reached a predefined number of
failed login attempts when logging in via a password.

**Why use Fail2Ban if you are using passwordless login?** Given the nature of Fail2Ban,
that's a reasonable question. Fail2Ban will only jail IPs that attempt to login using a
password. If your server is using passwordless login then Fail2Ban won't be able to jail
them. However, good security practice assumes that we humans are prone to making mistakes.
What if I accidentally setup SSH incorrectly, allowing password authentication? Well then
I like to have Fail2Ban running for when I fuck up.

But Fail2Ban also cuts down on system log spam, and will intercept login attempts,
preventing them from spamming the system logs. So I like to run it for that reason, too.

### Configure an email client for Fail2Ban

Fail2Ban has the capability of sending emails to notify you of activity on your computer
when one of its jails intercepts traffic. Since this is a dev machine I prefer to use
`msmtp`, which is a send-only SMTP client that can be used to send the emails. `msmtp` is
lightweight, and requires minimal configuration to get it working.

Getting Fail2Ban to interface directly with `msmtp` requires quite a few lines of Bash, so
I don't like that option. Instead, I prefer to configure Fail2Ban to use `sendmail`, and
then configure `msmtp` with a `sendmail` alias.

Install the following packages:

```bash
$ sudo apt-get install -y sendmail
$ sudo apt-get install -y msmtp msmtp-mta
```

The `msmtp-mta` package automatically creates a `sendmail` alias to `msmtp` so that
services that call `sendmail` will subsequently call `msmtp`.

Now all that's left to do is setup `msmtp`.

Create the `/etc/msmtprc` file with the following contents, replacing the relevant fields
with your email domain's configuration:

```conf
defaults
host mail.example.com
port 587
protocol smtp
auth on
tls on
tls_starttls on
tls_certcheck on
tls_trust_file /etc/ssl/certs/ca-certificates.crt

# Enable logging. (msmtp will append one line to the log file for each account it emails.
logfile /var/log/msmtp.log

account default
from username@example.com
user username
password "<super-secret-password>"

# vim:filetype=msmtp
```

The last thing to do is make sure the `/etc/msmtprc` file is readable and writable,
otherwise `msmstp` will fail:

```bash
$ sudo chmod 600 /etc/msmtprc
```

### Configure Fail2Ban

Install Fail2Ban:

```bash
sudo apt-get install -y fail2ban
```

By default, Fail2Ban stores its default configuration in the `/etc/fail2ban/jail.conf`
file. However, the `jail.conf` file is distributed by Fail2Ban, and may by modified by the
Fail2Ban devs during upgrades. This means that you shouldn't alter this file. The `man`
page for the `jail.conf` file: `man jail.conf` instructs us to add our custimizations of
Fail2Ban in the `/etc/fail2ban/jail.local` file. First, you create this file by copying the
`jail.conf`, like so:

```bash
$ sudo cp -a /etc/fail2ban/jail.conf /etc/fail2ban/jail.d/jail.local
```

Then you add the following settings to the `/etc/fail2ban/jail.local` file:

```conf
[DEFAULT]

bantime  = 15m
findtime  = 30m
maxretry = 3
destemail = username@gmail.com
sender = fail2ban@hostname
mta = sendmail
action = %(action_mwl)s

[sshd]
# Set the port number to match the port number that you are using for OpenSSH server.
enabled = true
port = 7888
```

> Note: for more information on `jail.local` settings, see `man jail.conf`.

Restart Fail2Ban:

```bash
$ sudo systemctl restart fail2ban.service
```

## System Time

Now it's time to configure the system clock on the Pi.

### Set the locale

Locales are used by `glibc` and other locale-aware programs and libraries for all sorts of
things. In fact, if you don't set the locale, when you go to set the timezone with
`timedatectl`, `timedatectl` will complain.

First you must edit the `/etc/locale.gen` file, commenting out the default locale, and
uncommenting the nearest locale. For example:

```conf
# en_GB.UTF-8 UTF-8
en_US.UTF-8 UTF-8
```

After editing the file, generate the locale, like so:

```bash
$ sudo locale-gen
```

### Change the timezone

Run the following command to set your timezone:

```conf
$ sudo timedatectl set-timezone America/New_York
```

### Install ntp

Many services won't work correctly if their system clocks aren't in sync. NTP will keep
the Pi's system clock in sync with the other servers on my LAN.

```bash
$ sudo apt-get install -y ntp
```

## Configure Auto Upgrades

Since the Pi is exposed on the network it should be configured so that the latest
regular and security upgrades are installed automatically.

The `unattended-upgrades` package can take of this for you; however, in order for it to
notify you of errors using email, the `mailx` command must be available on the system. The
`bsd-xmail` package provides this command, and the `msmtp-mta` package already provides an
alias to `msmtp` for `mailx`, so it should work out the gate.

Install `bsd-xmail` and `unattended-upgrades`:

```bash
$ sudo apt-get install -y bsd-xmail unattended-upgrades
```

This will create the files `50unattended-upgrades` and `20auto-upgrades` in the
`/etc/apt/apt.conf.d/` directory. Since you will be modifying them, first create backups
of the original files:

```bash
$ cd /etc/apt/apt.conf.d/
# We put the original files in the parent directory so that apt doesn't complain about them.
$ sudo cp -a 50unattended-upgrades ../50unattended-upgrades.original
$ sudo cp -a 20auto-upgrades ../20auto-upgrades.original
```

Then edit the `/etc/apt/apt.conf.d/50unattended-upgrades` file so that it has the
following contents:

```conf
Unattended-Upgrade::Origins-Pattern {
  "origin=Debian,codename=${distro_codename}-updates";
  "origin=Debian,codename=${distro_codename},label=Debian";
  "origin=Debian,codename=${distro_codename},label=Debian-Security";
};

Unattended-Upgrade::Package-Blacklist {
  //"linux-";

  // Use $ to explicitly define the end of a package name. Without the $, "libc6" would
  // match all of them.
  //"libc6$";
  //"libc6-dev$";
  //"libc6-i686$";

  // The following matches packages like xen-system-amd64, xen-utils-4.1,
  // xenstore-utils and libxenstore3.0
  //"(lib)?xen(store)?";
};

Unattended-Upgrade::Mail "user@gmail.com";
Unattended-Upgrade::MailOnlyOnError "true";
Unattended-Upgrade::Remove-Unused-Dependencies "false";
Unattended-Upgrade::Verbose "false";
```

Then edit the `/etc/apt/apt.conf.d/20auto-upgrades` file.

```conf
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

Ensure that each file has the correct permissions:

```bash
$ sudo chmod 644 20auto-upgrades 50unattended-upgrades
```

Install the `apt-listchanges` package. `apt-listchanges` is a package change history
notification tool which can be configured to send you emails when an update goes wrong.

```bash
$ sudo apt-get install -y apt-listchanges
```

Assuming you are still in the `/etc/apt/apt.conf.d` directory, change into its parent
directory and create a backup of the `/etc/apt/listchanges.conf` file.

```bash
$ cd ..
$ sudo cp -a listchanges.conf listchanges.conf.original
```

Then edit `listchanges.conf` so that it has the following contents:

```conf
[apt]
frontend=pager
which=both
email_address=user@gmail.com
email_format=html
confirm=false
headers=true
reverse=false
save_seen=/var/lib/apt/listchanges.db
```

## Install Ansible Stuff

Ansible's `become_user` feature requires the `setfactl` command which is provided by the
`acl` utilities package 

```bash
$ sudo apt-get install -y acl
```

## Configure GitHub Authentication

I like to be able to manage my GitHub projects from my Pi at times.

### gitconfig

I will usually copy over the `~/.gitconfig` file from my main dev machine using `scp` like
so:

```bash
$ scp ~/.gitconfig user@10.0.0.20:~/.gitconfig
```

My `~/.gitconfig` usually has the following contents.

```gitconfig
[user]
	name = Frederick P. Brooks
	email = user@example.com

[core]
	editor = nvim
	autocrlf = input
	excludesfile = ~/.gitignore_global
        pager = less -eFRX

        # Treat spaces before tabs and all kinds of trailing whitespace as an error
	# [default] trailing-space: looks for spaces at the end of a line
	# [default] space-before-tab: looks for spaces before tabs at the beginning of a line
	whitespace = space-before-tab,-indent-with-non-tab,trailing-space

[status]
	submodulesummary = true

[diff]
	submodule = log
	tool = nvimdiff

[difftool "nvimdiff"]
	cmd = /usr/local/bin/nvim -d -u ~/.vimrc \"$LOCAL\" \"$REMOTE\"

[log]
	showSignature = false

[rerere]
	enabled = true

[merge]
	conflictstyle = diff3

[color]
	ui = auto

[filesystem "Oracle Corporation|11.0.5|/dev/mapper/volgroup-home"]
	timestampResolution = 7000 nanoseconds
	minRacyThreshold = 17718 microseconds

[url "git@github.com:github"]

	insteadOf = "https://github.com/github"
	insteadOf = "github:github"
	insteadOf = "git://github.com/github"

[url "git@github.com:"]

	pushInsteadOf = "https://github.com/"
	pushInsteadOf = "github:"
	pushInsteadOf = "git://github.com/"

[url "git://github.com/"]

	insteadOf = "github:"

[url "git@gist.github.com:"]

	insteadOf = "gst:"
	pushInsteadOf = "gist:"
	pushInsteadOf = "git://gist.github.com/"

[url "git://gist.github.com/"]

	insteadOf = "gist:"
```

### GitHub SSH Connection

From your main dev machine, transfer your GitHub private key to the Pi using `scp`.

```bash
$ scp ~/.ssh/id_rsa user@10.0.0.20:~/.ssh/
```

### Automatically start ssh-agent

SSH into your Pi.

You can use `ssh-agent` to manage our SSH keys. However, in order for that to work,
`ssh-agent` first needs to be started. To automatically start `ssh-agent` on login, append
the following contents to the `~/.bashrc`.

```bash
if [[ -z "$SSH_AUTH_SOCK" ]]; then
  eval "$(ssh-agent -s)"
fi
```

Then add the following settings to the `~/.ssh/config` file.

```conf
Host *
    Protocol 2
    # Ensure KnownHosts are unreadable if leaked.
    HashKnownHosts yes
    PasswordAuthentication no
    PubkeyAuthentication yes
    StrictHostKeyChecking ask
    ControlMaster auto
    ControlPath ~/.ssh/controlmaster-%r@%h:%p
    ControlPersist 2h
```

Whenever you want to work on a GitHub project from the Pi, just add the SSH private key to
`ssh-agent and enter your passphrase, like so:

```bash
$ ssh-add ~/.ssh/id_rsa_github
Enter passphrase for /home/user/.ssh/id_rsa_github: **********
Identity added: /home/user/.ssh/id_rsa_github (user@gmail.com)
```

### Can you authenticate to GitHub?

Run the following command to see if you can authenticate with GitHub using your SSH key.

```bash
$ ssh -T git@github.com
The authenticity of host 'github.com (140.82.113.4)' can't be established.
RSA key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,140.82.113.4' (RSA) to the list of known hosts.
Hi user! You've successfully authenticated, but GitHub does not provide shell access.
```

## Clean Up

You've installed alot of stuff. Space on the Pi is precious. Uninstall all of the packages
that are no longer needed.

```bash
$ sudo apt-get autoremove -y
```
